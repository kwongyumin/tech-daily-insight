# Spring WebClient 논블로킹 HTTP 클라이언트 실전

## 개요

MSA(Microservices Architecture)가 보편화되면서 서비스 간 HTTP 통신은 백엔드 개발의 일상이 됐다. 과거에는 `RestTemplate`이 사실상의 표준이었지만, Spring 5부터 공식적으로 `WebClient`가 그 자리를 대체하기 시작했다. Spring 6에서는 `RestTemplate`이 완전히 유지보수 모드로 전환되었고, 고성능 HTTP 클라이언트가 필요한 상황에서 `WebClient`는 선택이 아닌 필수가 되었다.

`WebClient`의 핵심 가치는 **논블로킹(Non-blocking) I/O**다. 스레드가 응답을 기다리며 블로킹되지 않기 때문에, 동일한 스레드 풀로 훨씬 많은 동시 요청을 처리할 수 있다. 이 글에서는 `WebClient`의 핵심 개념부터 실무에서 마주치는 패턴들, 그리고 흔히 놓치는 함정들까지 실용적으로 다룬다.

---

## 핵심 개념

### 블로킹 vs 논블로킹

전통적인 `RestTemplate`은 블로킹 방식이다. 외부 API 응답을 기다리는 동안 해당 스레드는 아무 일도 하지 못한다. 동시 요청이 100개라면 100개의 스레드가 각각 묶인다.

`WebClient`는 Reactor의 `Mono`/`Flux`를 기반으로 동작한다. 요청을 보낸 후 스레드는 다른 작업을 처리하고, 응답이 도착하면 콜백 형태로 결과를 처리한다. 이 모델에서는 소수의 스레드로 수백~수천 개의 동시 요청을 처리할 수 있다.

```
RestTemplate: Thread → [요청] → [대기...대기...대기] → [응답 처리]
WebClient:    Thread → [요청] → [다른 작업] → (응답 도착) → [응답 처리]
```

### Reactor 기본 타입

`WebClient`를 제대로 쓰려면 Project Reactor의 두 타입을 이해해야 한다.

- **`Mono<T>`**: 0 또는 1개의 결과를 비동기로 발행
- **`Flux<T>`**: 0개 이상의 결과를 비동기 스트림으로 발행

---

## 실전 예제

### 1. WebClient 빈 설정

실무에서는 `WebClient`를 직접 생성하기보다 `WebClient.Builder`를 빈으로 등록해 사용한다. 타임아웃, 코덱 설정, 기본 헤더 등을 중앙에서 관리할 수 있기 때문이다.

```java
@Configuration
public class WebClientConfig {

    @Bean
    public WebClient webClient(WebClient.Builder builder) {
        HttpClient httpClient = HttpClient.create()
            .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 3000)
            .responseTimeout(Duration.ofSeconds(5))
            .doOnConnected(conn ->
                conn.addHandlerLast(new ReadTimeoutHandler(5, TimeUnit.SECONDS))
                    .addHandlerLast(new WriteTimeoutHandler(5, TimeUnit.SECONDS))
            );

        return builder
            .baseUrl("https://api.external-service.com")
            .clientConnector(new ReactorClientHttpConnector(httpClient))
            .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
            .defaultHeader(HttpHeaders.ACCEPT, MediaType.APPLICATION_JSON_VALUE)
            .codecs(configurer ->
                configurer.defaultCodecs().maxInMemorySize(2 * 1024 * 1024) // 2MB
            )
            .build();
    }
}
```

**포인트**: `responseTimeout`은 Reactor Netty 레벨, `ReadTimeoutHandler`는 Netty 채널 레벨 타임아웃이다. 두 가지를 함께 설정해야 커넥션 연결 후 무한 대기를 방지할 수 있다.

---

### 2. 기본 GET/POST 요청

```java
@Service
@RequiredArgsConstructor
public class ProductApiClient {

    private final WebClient webClient;

    // GET 요청 - 단일 리소스 조회
    public Mono<ProductResponse> getProduct(Long productId) {
        return webClient.get()
            .uri("/products/{id}", productId)
            .retrieve()
            .onStatus(HttpStatusCode::is4xxClientError, response ->
                response.bodyToMono(ErrorResponse.class)
                    .flatMap(error -> Mono.error(
                        new ProductNotFoundException("Product not found: " + productId)
                    ))
            )
            .onStatus(HttpStatusCode::is5xxServerError, response ->
                Mono.error(new ExternalServiceException("External service error"))
            )
            .bodyToMono(ProductResponse.class);
    }

    // POST 요청 - 리소스 생성
    public Mono<OrderResponse> createOrder(OrderRequest request) {
        return webClient.post()
            .uri("/orders")
            .bodyValue(request)
            .retrieve()
            .bodyToMono(OrderResponse.class);
    }

    // GET 요청 - 목록 조회 (Flux)
    public Flux<ProductResponse> getProductsByCategory(String category) {
        return webClient.get()
            .uri(uriBuilder -> uriBuilder
                .path("/products")
                .queryParam("category", category)
                .queryParam("size", 100)
                .build()
            )
            .retrieve()
            .bodyToFlux(ProductResponse.class);
    }
}
```

---

### 3. 병렬 요청 처리

`WebClient`의 진가는 여러 외부 API를 동시에 호출할 때 드러난다. `Mono.zip`을 사용하면 여러 요청을 병렬로 실행하고 결과를 조합할 수 있다.

```java
@Service
@RequiredArgsConstructor
public class ProductDetailService {

    private final ProductApiClient productApiClient;
    private final ReviewApiClient reviewApiClient;
    private final InventoryApiClient inventoryApiClient;

    // 세 API를 병렬로 호출하고 결과를 하나로 합침
    public Mono<ProductDetailResponse> getProductDetail(Long productId) {
        Mono<ProductResponse> productMono = productApiClient
            .getProduct(productId)
            .timeout(Duration.ofSeconds(3))
            .onErrorReturn(ProductResponse.empty());

        Mono<List<ReviewResponse>> reviewsMono = reviewApiClient
            .getReviews(productId)
            .collectList()
            .timeout(Duration.ofSeconds(3))
            .onErrorReturn(Collections.emptyList());

        Mono<InventoryResponse> inventoryMono = inventoryApiClient
            .getInventory(productId)
            .timeout(Duration.ofSeconds(3))
            .onErrorReturn(InventoryResponse.unavailable());

        return Mono.zip(productMono, reviewsMono, inventoryMono)
            .map(tuple -> ProductDetailResponse.of(
                tuple.getT1(),
                tuple.getT2(),
                tuple.getT3()
            ));
    }
}
```

**순차 실행과의 차이**: 각 API 응답 시간이 1초라고 가정하면, 순차 호출 시 3초가 걸리지만 `Mono.zip`을 사용하면 약 1초로 단축된다.

---

### 4. 재시도 로직 구현

외부 API 호출에서 일시적인 오류는 불가피하다. `Retry` 유틸리티로 세밀한 재시도 전략을 구성할 수 있다.

```java
public Mono<ProductResponse> getProductWithRetry(Long productId) {
    return webClient.get()
        .uri("/products/{id}", productId)
        .retrieve()
        .bodyToMono(ProductResponse.class)
        .retryWhen(Retry.backoff(3, Duration.ofMillis(500))
            .maxBackoff(Duration.ofSeconds(2))
            .jitter(0.5)  // 동시 재시도 집중 방지
            .filter(throwable -> throwable instanceof ExternalServiceException)
            .onRetryExhaustedThrow((retryBackoffSpec, retrySignal) ->
                new MaxRetryExceededException("Retry exhausted for product: " + productId)
            )
        );
}
```

**jitter 설정의 중요성**: 여러 인스턴스가 동시에 재시도할 때 Thundering Herd 문제를 방지하기 위해 `jitter`를 반드시 설정하자.

---

### 5. ExchangeFilter로 공통 처리

로깅, 인증 토큰 주입, 메트릭 수집 등의 공통 로직은 `ExchangeFilterFunction`으로 분리한다.

```java
@Configuration
public class WebClientConfig {

    private ExchangeFilterFunction requestLoggingFilter() {
        return ExchangeFilterFunction.ofRequestProcessor(clientRequest -> {
            log.info("[WebClient] Request: {} {}", 
                clientRequest.method(), clientRequest.url());
            return Mono.just(clientRequest);
        });
    }

    private ExchangeFilterFunction responseLoggingFilter() {
        return ExchangeFilterFunction.ofResponseProcessor(clientResponse -> {
            log.info("[WebClient] Response status: {}", clientResponse.statusCode());
            return Mono.just(clientResponse);
        });
    }

    private ExchangeFilterFunction authHeaderFilter(String apiKey) {
        return ExchangeFilterFunction.ofRequestProcessor(clientRequest -> {
            ClientRequest filteredRequest = ClientRequest.from(clientRequest)
                .header("X-API-Key", apiKey)
                .build();
            return Mono.just(filteredRequest);
        });
    }

    @Bean
    public WebClient webClient(WebClient.Builder builder,
                               @Value("${external.api.key}") String apiKey) {
        return builder
            .baseUrl("https://api.external-service.com")
            .filter(authHeaderFilter(apiKey))
            .filter(requestLoggingFilter())
            .filter(responseLoggingFilter())
            .build();
    }
}
```

---

### 6. Spring MVC 환경에서 블로킹 처리

`WebClient`는 WebFlux 환경뿐 아니라 Spring MVC(서블릿 기반)에서도 사용 가능하다. 이때는 `.block()`으로 결과를 동기적으로 추출한다.

```java
@Service
public class LegacyProductService {

    public ProductResponse getProductBlocking(Long productId) {
        return productApiClient.getProduct(productId)
            .block(Duration.ofSeconds(5)); // 타임아웃 반드시 명시
    }

    // 여러 요청을 병렬로 보내고 한 번만 블로킹
    public List<ProductResponse> getProductsParallel(List<Long> productIds) {
        return Flux.fromIterable(productIds)
            .flatMap(id -> productApiClient.getProduct(id)
                .onErrorResume(e -> Mono.empty())
            )
            .collectList()
            .block(Duration.ofSeconds(10));
    }
}
```

**주의**: `.block()`을 Reactor 스케줄러 스레드 내에서 호출하면 `BlockingOperationError`가 발생한다. MVC 컨트롤러나 별도 스레드에서만 사용해야 한다.

---

## 주의사항 및 트레이드오프

### 1. 커넥션 풀 관리

Reactor Netty는 기본적으로 커넥션 풀을 사용한다. 기본값이 항상 최선은 아니므로, 외부 서비스 특성에 맞게 튜닝이 필요하다.

```java
ConnectionProvider provider = ConnectionProvider.builder("custom-pool")
    .maxConnections(200)
    .pendingAcquireMaxCount(500)
    .pendingAcquireTimeout(Duration.ofSeconds(10))
    .maxIdleTime(Duration.ofSeconds(20))
    .maxLifeTime(Duration.ofMinutes(5))
    .evictInBackground(Duration.ofSeconds(30))
    .build();

HttpClient httpClient = HttpClient.create(provider);
```

### 2. 에러 처리 계층 설계

`onStatus`, `onErrorResume`, `onErrorReturn`, `onErrorMap`을 적절히 조합해야 한다. 에러를 무조건 삼키는 `onErrorReturn`은 디버깅을 어렵게 만든다. 로깅 후 기본값 반환하는 패턴을 권장한다.

```java
.onErrorResume(throwable -> {
    log.warn("Failed to fetch product {}: {}", productId, throwable.getMessage());
    return Mono.just(ProductResponse.empty());
})
```

### 3. 메모리 버퍼 크기

기본 버퍼 크기는 256KB다. 큰 응답을 처리하다 `DataBufferLimitException`이 발생하면 `maxInMemorySize`를 늘려야 하지만, 무조건 큰 값을 설정하면 메모리 압박이 생긴다. 큰 페이로드는 `Flux<DataBuffer>`로 스트리밍 처리하는 방식을 고려해야 한다.

### 4. 테스트 전략

```java
@ExtendWith(MockitoExtension.class)
class ProductApiClientTest {

    private MockWebServer mockWebServer;
    private ProductApiClient client;

    @BeforeEach
    void setUp() throws IOException {
        mockWebServer = new MockWebServer();
        mockWebServer.start();

        WebClient webClient = WebClient.builder()
            .baseUrl(mockWebServer.url("/").toString())
            .build();

        client = new ProductApiClient(webClient);
    }

    @Test
    void getProduct_success() {
        mockWebServer.enqueue(new MockResponse()
            .setResponseCode(200)
            .setHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
            .setBody("""
                {"id": 1, "name": "테스트 상품", "price": 10000}
            """)
        );

        StepVerifier.create(client.getProduct(1L))
            .assertNext(response -> {
                assertThat(response.getId()).isEqualTo(1L);
                assertThat(response.getName()).isEqualTo("테스트 상품");
            })
            .verifyComplete();
    }
}
```

`MockWebServer`(OkHttp)와 `StepVerifier`(Reactor Test)를 조합하면 실제 HTTP 통신 흐름을 검증하는 견고한 테스트가 가능하다.

### 5. WebFlux vs MVC 선택

`WebClient`는 MVC 환경에서도 작동하지만, 완전한 논블로킹의 이점을 누리려면 WebFlux 기반 애플리케이션이 필요하다. MVC에서 `.block()`을 남발하면 스레드가 결국 블로킹되어 `RestTemplate`과 차이가 없어진다. 팀의 Reactor 숙련도와 기존 코드베이스를 고려해 도입 범위를 결정해야 한다.

---

## 정리

`WebClient`는 단순히 `RestTemplate`의 대체제가 아니라, 반응형 프로그래밍 패러다임 위에서 외부 HTTP 통신을 다루는 방식 자체를 바꾼다.

| 항목 | RestTemplate | WebClient |
|------|-------------|-----------|
| I/O 모델 | 블로킹 | 논블로킹 |
| 병렬 처리 | 복잡 (별도 스레드 필요) | `zip`, `flatMap` 으로 간결 |
| 에러 처리 | try-catch | 선언적 연산자 |
| 유지보수 상태 | 유지보수 모드 | 활발히 개발 중 |

핵심 체크리스트:
- **타임아웃**은 커넥션/읽기/응답 세 가지를 모두 설정한다.
- **커넥션 풀**을 서비스 특성에 맞게 튜닝한다.
- **재시도**에는 지수 백오프 + jitter를 적용한다.
- **공통 로직**은 `ExchangeFilterFunction`으로 분리한다.
- **테스트**는 `MockWebServer` + `StepVerifier`로 실 HTTP 흐름을 검증한다.

Reactor에 익숙하지 않다면 초반 학습 곡선이 있지만, 익히고 나면 외부 API 의존성이 많은 MSA 환경에서 `WebClient`는 강력한 무기가 된다.
