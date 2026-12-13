# Spring Cache 추상화와 캐시 무효화 전략

## 개요

캐시는 성능 최적화의 가장 강력한 도구 중 하나지만, 잘못 다루면 데이터 정합성 문제를 일으키는 양날의 검이기도 하다. Phil Karlton의 유명한 말처럼 "컴퓨터 과학에서 어려운 두 가지는 캐시 무효화와 이름 짓기"라는 말은 여전히 유효하다.

Spring은 `spring-cache` 추상화 레이어를 통해 Redis, Caffeine, EhCache 등 다양한 캐시 구현체를 일관된 인터페이스로 다룰 수 있게 해준다. 그러나 추상화가 주는 편리함 뒤에는 무효화 타이밍, 분산 환경의 일관성, 조건부 캐싱 등 실무에서 꼭 짚고 넘어가야 할 복잡한 문제들이 숨어 있다.

이 글에서는 Spring Cache 추상화의 핵심 개념을 살펴보고, 실무에서 자주 맞닥뜨리는 캐시 무효화 패턴과 그 트레이드오프를 코드와 함께 정리한다.

---

## 핵심 개념

### Spring Cache 추상화 구조

Spring Cache 추상화는 `CacheManager`와 `Cache` 인터페이스를 중심으로 동작한다.

- **`CacheManager`**: 캐시 저장소(Redis, Caffeine 등)에 대한 팩토리 역할
- **`Cache`**: 실제 캐시 데이터의 CRUD를 담당하는 인터페이스
- **AOP 기반 어노테이션**: `@Cacheable`, `@CachePut`, `@CacheEvict`, `@Caching`

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public CacheManager cacheManager(RedisConnectionFactory connectionFactory) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(10))
            .serializeKeysWith(
                RedisSerializationContext.SerializationPair.fromSerializer(new StringRedisSerializer()))
            .serializeValuesWith(
                RedisSerializationContext.SerializationPair.fromSerializer(
                    new GenericJackson2JsonRedisSerializer()));

        return RedisCacheManager.builder(connectionFactory)
            .cacheDefaults(config)
            .withCacheConfiguration("product", 
                config.entryTtl(Duration.ofMinutes(30)))
            .withCacheConfiguration("user-session", 
                config.entryTtl(Duration.ofHours(1)))
            .build();
    }
}
```

캐시별로 TTL을 다르게 설정하는 것은 실무에서 매우 중요하다. 변경 빈도가 낮은 상품 목록과 세션 정보를 같은 TTL로 관리하면 불필요한 캐시 미스 혹은 stale 데이터 문제가 발생한다.

### 주요 어노테이션 동작 원리

| 어노테이션 | 동작 | 주의점 |
|-----------|------|--------|
| `@Cacheable` | 캐시 히트 시 메서드 실행 생략 | 같은 클래스 내부 호출 시 AOP 적용 안 됨 |
| `@CachePut` | 항상 메서드 실행 후 결과를 캐시에 저장 | 쓰기 직후 캐시 갱신용으로 사용 |
| `@CacheEvict` | 캐시 항목 제거 | `allEntries = true` 사용 시 주의 필요 |
| `@Caching` | 여러 캐시 어노테이션 조합 | 복잡한 무효화 로직 처리 시 활용 |

---

## 실전 예제

### 기본 캐싱 패턴

```java
@Service
@RequiredArgsConstructor
public class ProductService {

    private final ProductRepository productRepository;

    // 캐시 키: "product::1", "product::2" 형태로 저장
    @Cacheable(value = "product", key = "#productId")
    public ProductResponse getProduct(Long productId) {
        return productRepository.findById(productId)
            .map(ProductResponse::from)
            .orElseThrow(() -> new ProductNotFoundException(productId));
    }

    // 조건부 캐싱: 활성화된 상품만 캐시
    @Cacheable(value = "product", key = "#productId", condition = "#result != null && #result.isActive()")
    public ProductResponse getActiveProduct(Long productId) {
        return productRepository.findActiveById(productId)
            .map(ProductResponse::from)
            .orElse(null);
    }

    // 업데이트 후 캐시도 함께 갱신
    @CachePut(value = "product", key = "#result.id")
    @Transactional
    public ProductResponse updateProduct(Long productId, ProductUpdateRequest request) {
        Product product = productRepository.findById(productId)
            .orElseThrow(() -> new ProductNotFoundException(productId));
        product.update(request);
        return ProductResponse.from(product);
    }

    // 단건 삭제
    @CacheEvict(value = "product", key = "#productId")
    @Transactional
    public void deleteProduct(Long productId) {
        productRepository.deleteById(productId);
    }
}
```

### 복합 캐시 무효화 전략 (`@Caching`)

상품이 특정 카테고리에 속해 있고, 상품 수정 시 상품 단건 캐시와 카테고리별 목록 캐시를 모두 무효화해야 하는 경우다.

```java
@Service
@RequiredArgsConstructor
public class ProductService {

    @Caching(evict = {
        @CacheEvict(value = "product", key = "#productId"),
        @CacheEvict(value = "category-products", key = "#categoryId"),
        @CacheEvict(value = "product-list", allEntries = true)
    })
    @Transactional
    public ProductResponse updateProductWithCategory(
            Long productId, Long categoryId, ProductUpdateRequest request) {
        // ...
    }
}
```

### 프로그래매틱 캐시 제어

어노테이션만으로는 처리하기 어려운 복잡한 무효화 로직은 `CacheManager`를 직접 주입해서 처리한다.

```java
@Service
@RequiredArgsConstructor
public class CacheManagementService {

    private final CacheManager cacheManager;

    // 특정 패턴의 키 무효화 (Redis 기반)
    public void evictProductsByCategory(Long categoryId) {
        Cache cache = cacheManager.getCache("product");
        if (cache instanceof RedisCache redisCache) {
            // RedisTemplate을 통한 패턴 기반 삭제
            RedisConnectionFactory factory = redisCache.getNativeCache()
                .getConnectionFactory();
            try (RedisConnection connection = factory.getConnection()) {
                Set<byte[]> keys = connection.keys(
                    ("product::category:" + categoryId + "*").getBytes());
                if (keys != null && !keys.isEmpty()) {
                    connection.del(keys.toArray(new byte[0][]));
                }
            }
        }
    }

    // 전체 캐시 초기화 (배포 직후 등)
    public void clearAllCaches() {
        cacheManager.getCacheNames()
            .forEach(cacheName -> {
                Cache cache = cacheManager.getCache(cacheName);
                if (cache != null) {
                    cache.clear();
                }
            });
    }
}
```

> ⚠️ `KEYS` 명령어는 Redis 운영 환경에서 블로킹을 유발할 수 있다. 패턴 기반 삭제가 필요하다면 `SCAN` 명령어를 사용하거나, 캐시 키 설계 단계에서 Set 자료구조를 활용해 관련 키를 추적하는 방식을 고려하라.

### 캐시 Stampede 방어: 분산 환경에서의 @Cacheable

동시에 다수의 요청이 캐시 미스를 경험하면 모든 요청이 DB로 쏠리는 Cache Stampede(또는 Thundering Herd) 문제가 발생한다. Spring 자체 어노테이션으로는 이를 완벽히 막기 어렵지만, 간단한 분산 락 패턴으로 완화할 수 있다.

```java
@Service
@RequiredArgsConstructor
public class ProductService {

    private final ProductRepository productRepository;
    private final RedisTemplate<String, String> redisTemplate;
    private final CacheManager cacheManager;

    private static final String LOCK_PREFIX = "lock:product:";
    private static final long LOCK_TIMEOUT_MS = 3000;

    public ProductResponse getProductWithLock(Long productId) {
        String cacheKey = "product::" + productId;
        Cache cache = cacheManager.getCache("product");

        // 1차: 캐시 조회
        Cache.ValueWrapper cached = cache.get(productId);
        if (cached != null) {
            return (ProductResponse) cached.get();
        }

        // 2차: 분산 락으로 단일 DB 조회 보장
        String lockKey = LOCK_PREFIX + productId;
        Boolean acquired = redisTemplate.opsForValue()
            .setIfAbsent(lockKey, "1", Duration.ofMillis(LOCK_TIMEOUT_MS));

        if (Boolean.TRUE.equals(acquired)) {
            try {
                ProductResponse response = productRepository.findById(productId)
                    .map(ProductResponse::from)
                    .orElseThrow();
                cache.put(productId, response);
                return response;
            } finally {
                redisTemplate.delete(lockKey);
            }
        } else {
            // 락 획득 실패 시 짧게 대기 후 재조회
            try { Thread.sleep(100); } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
            return getProductWithLock(productId);
        }
    }
}
```

---

## 주의사항 및 트레이드오프

### 1. 같은 클래스 내부 호출 문제 (Self-invocation)

Spring Cache는 AOP 프록시 기반으로 동작하기 때문에, 같은 빈 내부에서 `@Cacheable` 메서드를 직접 호출하면 캐시가 적용되지 않는다.

```java
// ❌ 잘못된 패턴
@Service
public class ProductService {
    public void processAll() {
        getProduct(1L); // AOP 프록시를 거치지 않아 캐시 적용 안 됨
    }

    @Cacheable("product")
    public ProductResponse getProduct(Long id) { ... }
}

// ✅ 올바른 패턴: 별도 빈 분리 또는 ApplicationContext 활용
@Service
@RequiredArgsConstructor
public class ProductService {
    private final ProductCacheService productCacheService;

    public void processAll() {
        productCacheService.getProduct(1L); // 프록시를 통해 캐시 적용
    }
}
```

### 2. `allEntries = true`의 위험성

`@CacheEvict(allEntries = true)`는 해당 캐시 영역의 모든 항목을 삭제한다. 트래픽이 높은 서비스에서 무분별하게 사용하면 대규모 캐시 미스와 DB 부하 급증으로 이어진다. 가능한 한 명시적인 키 기반 무효화를 우선하고, `allEntries`는 배포 직후 초기화나 관리 목적으로만 제한적으로 사용해야 한다.

### 3. 직렬화 호환성 문제

캐시 값을 JSON으로 직렬화할 때 DTO 클래스가 변경되면 역직렬화 오류가 발생할 수 있다.

```java
// 배포 전략에 반드시 포함할 것
// 1. 클래스 변경 전 해당 캐시 영역 플러시
// 2. @JsonIgnoreProperties(ignoreUnknown = true)로 하위 호환성 확보
@JsonIgnoreProperties(ignoreUnknown = true)
public record ProductResponse(Long id, String name, int price, boolean isActive) {}
```

### 4. 캐시 무효화 전략별 트레이드오프

| 전략 | 장점 | 단점 | 적합한 상황 |
|------|------|------|------------|
| TTL 기반 만료 | 구현 단순, 자동 처리 | Stale 데이터 허용 구간 존재 | 갱신 빈도 낮고 약간의 지연 허용 가능 |
| 명시적 Evict | 즉각적인 일관성 | 무효화 누락 시 정합성 깨짐 | 금융, 재고 등 정합성 중요 도메인 |
| Write-Through | 쓰기 직후 항상 최신 | 쓰기 비용 증가 | 읽기 빈도 압도적으로 높은 경우 |
| Cache-Aside | 유연한 제어 가능 | 애플리케이션 로직 복잡해짐 | 캐시와 DB 분리 운영 필요 시 |

### 5. 분산 환경에서의 이벤트 기반 무효화

MSA 환경에서는 서비스 간 이벤트(Kafka, Redis Pub/Sub 등)를 통해 캐시 무효화를 전파하는 패턴이 유용하다.

```java
@Component
@RequiredArgsConstructor
public class ProductCacheEventListener {

    private final CacheManager cacheManager;

    @KafkaListener(topics = "product-updated", groupId = "cache-invalidator")
    public void handleProductUpdated(ProductUpdatedEvent event) {
        Cache cache = cacheManager.getCache("product");
        if (cache != null) {
            cache.evict(event.productId());
        }
        log.info("Cache evicted for product: {}", event.productId());
    }
}
```

다만 이벤트 기반 무효화는 메시지 유실 시 Stale 데이터가 남을 수 있으므로, 반드시 TTL과 병행해서 사용해야 한다.

---

## 정리

Spring Cache 추상화는 구현체 교체 없이 일관된 방식으로 캐싱 로직을 작성할 수 있게 해주는 강력한 도구다. 그러나 편리한 어노테이션 뒤에는 AOP 프록시의 제약, 직렬화 호환성, 분산 환경의 일관성 문제가 항상 도사리고 있다.

실무에서 캐시를 도입할 때는 다음 세 가지를 먼저 정의하라.

1. **무엇을 캐시할 것인가**: 변경 빈도와 조회 빈도를 기준으로 대상을 선별한다.
2. **언제 무효화할 것인가**: 도메인의 정합성 요구 수준에 맞는 전략을 선택한다.
3. **실패하면 어떻게 할 것인가**: Redis 장애 시 폴백 로직과 서킷 브레이커 적용을 고려한다.

캐시는 성능 문제를 해결하는 수단이지만, 그 자체로 새로운 운영 복잡성을 만들어낸다. 캐시를 추가하기 전에 먼저 쿼리 최적화와 인덱스 튜닝을 완료했는지 확인하고, 캐시 도입 후에는 반드시 히트율과 메모리 사용량 등을 모니터링 체계에 포함시켜야 한다.
