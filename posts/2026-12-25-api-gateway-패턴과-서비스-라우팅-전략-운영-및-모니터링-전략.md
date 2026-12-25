# API Gateway 패턴과 서비스 라우팅 전략 — 운영 및 모니터링 전략

## 개요

API Gateway를 구축하고 기본 라우팅 설정을 마쳤다면, 이제 진짜 도전이 시작된다. 운영 환경에서 Gateway는 단순한 역방향 프록시가 아니라 **전체 트래픽의 단일 진입점**이 된다. 이 위치는 강력한 가시성을 제공하는 동시에 치명적인 단일 장애 지점(SPOF)이 될 수 있다.

기본 설정 이후 많은 팀이 겪는 공통된 문제는 "게이트웨이가 살아있는지는 아는데, 게이트웨이를 통해 무슨 일이 일어나고 있는지 모른다"는 것이다. 이 글은 API Gateway를 운영 관점에서 어떻게 관측하고, 이상 징후를 조기에 감지하며, 라우팅 전략이 실제로 의도대로 동작하는지 검증하는 방법에 집중한다.

---

## 핵심 개념: Gateway 운영의 세 축

### 1. 관측 가능성(Observability) — 메트릭, 로그, 트레이스의 분리

운영 환경에서 Gateway 모니터링은 세 계층을 명확히 분리해야 한다.

| 계층 | 도구 | 목적 |
|------|------|------|
| 메트릭 | Prometheus + Grafana | 시계열 집계, 알림 |
| 로그 | ELK / Loki | 개별 요청 디버깅 |
| 분산 트레이스 | Jaeger / Zipkin / Tempo | 서비스 간 지연 추적 |

많은 팀이 세 가지를 혼용하다 메트릭으로 해결해야 할 문제를 로그 grep으로 해결하려는 안티패턴에 빠진다. **메트릭은 "무엇이 잘못됐는지" 알려주고, 트레이스는 "어디서 잘못됐는지" 추적한다.**

### 2. 골든 시그널(Golden Signal) 중심 설계

Google SRE 가이드에서 정의한 네 가지 골든 시그널은 Gateway 모니터링에 그대로 적용된다.

- **Latency**: 성공 요청과 실패 요청의 지연을 반드시 분리해서 측정한다. 에러 응답이 빠르게 반환되면 평균 지연이 낮아 보이는 착시가 생긴다.
- **Traffic**: RPS(Requests Per Second) 단위 추적, 엔드포인트별·업스트림 서비스별 세분화
- **Errors**: 4xx와 5xx를 반드시 분리. 4xx는 클라이언트 문제, 5xx는 Gateway 또는 업스트림 서비스 문제
- **Saturation**: 커넥션 풀 사용률, 스레드 큐 깊이, 메모리 압박 지표

### 3. 라우팅 전략별 운영 복잡도

라우팅 전략은 선택 시점의 편의성보다 **운영 중 변경 빈도와 위험도**로 평가해야 한다.

| 전략 | 운영 중 변경 위험도 | 모니터링 복잡도 |
|------|-------------------|----------------|
| Path-based Routing | 낮음 | 낮음 |
| Header-based (Canary) | 중간 | 중간 |
| Weight-based (Traffic Split) | 높음 | 높음 |
| Circuit Breaker 연동 라우팅 | 매우 높음 | 매우 높음 |

---

## 실전 예제

### 예제 1: Spring Cloud Gateway — 커스텀 필터로 골든 시그널 수집

Spring Cloud Gateway를 사용한다면 `GlobalFilter`로 모든 요청에 대한 메트릭을 수집할 수 있다.

```java
@Component
@RequiredArgsConstructor
public class MetricsGlobalFilter implements GlobalFilter, Ordered {

    private final MeterRegistry meterRegistry;

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        long startTime = System.currentTimeMillis();
        String routeId = getRouteId(exchange);

        return chain.filter(exchange)
            .doFinally(signalType -> {
                long duration = System.currentTimeMillis() - startTime;
                int statusCode = exchange.getResponse().getStatusCode() != null
                    ? exchange.getResponse().getStatusCode().value()
                    : 0;

                String statusClass = statusCode / 100 + "xx";

                // Latency 히스토그램
                meterRegistry.timer("gateway.request.duration",
                        "route", routeId,
                        "status", statusClass,
                        "method", exchange.getRequest().getMethod().name())
                    .record(duration, TimeUnit.MILLISECONDS);

                // Error 카운터 (5xx만 별도 집계)
                if (statusCode >= 500) {
                    meterRegistry.counter("gateway.upstream.errors",
                            "route", routeId,
                            "status", String.valueOf(statusCode))
                        .increment();
                }

                // Saturation: 활성 요청 수 (gauge는 외부에서 AtomicLong으로 관리)
            });
    }

    private String getRouteId(ServerWebExchange exchange) {
        return Optional.ofNullable(exchange.getAttribute(ServerWebExchangeUtils.GATEWAY_ROUTE_ATTR))
            .map(route -> ((Route) route).getId())
            .orElse("unknown");
    }

    @Override
    public int getOrder() {
        return Ordered.HIGHEST_PRECEDENCE;
    }
}
```

**핵심 포인트**: `routeId` 태그를 반드시 붙여야 한다. 없으면 어떤 업스트림에서 지연이 발생했는지 메트릭만으로는 추적 불가능하다.

---

### 예제 2: Prometheus Alert Rule — 운영 알림 설계

단순히 메트릭을 수집하는 것보다 **어떤 조건에서 알림을 보낼지**가 더 중요하다. 아래는 실전에서 자주 사용되는 알림 규칙이다.

```yaml
# prometheus/rules/gateway.yml
groups:
  - name: api_gateway
    rules:
      # 업스트림 에러율 5% 초과 (5분 평균)
      - alert: GatewayUpstreamErrorRateHigh
        expr: |
          (
            sum(rate(gateway.request.duration_count{status="5xx"}[5m])) by (route)
            /
            sum(rate(gateway.request.duration_count[5m])) by (route)
          ) > 0.05
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Route {{ $labels.route }} 에러율 {{ $value | humanizePercentage }}"
          description: "5분 평균 5xx 에러율이 5%를 초과했습니다. 업스트림 서비스 상태를 확인하세요."

      # P99 지연이 2초 초과
      - alert: GatewayLatencyP99High
        expr: |
          histogram_quantile(0.99,
            sum(rate(gateway.request.duration_bucket[5m])) by (le, route)
          ) > 2000
        for: 3m
        labels:
          severity: warning
        annotations:
          summary: "Route {{ $labels.route }} P99 지연 {{ $value }}ms"

      # 특정 라우트 트래픽 급감 (서킷브레이커 오작동 감지)
      - alert: GatewayRouteTrafficDrop
        expr: |
          (
            sum(rate(gateway.request.duration_count[5m])) by (route)
            /
            sum(rate(gateway.request.duration_count[5m] offset 10m)) by (route)
          ) < 0.3
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "Route {{ $labels.route }} 트래픽 70% 이상 감소"
```

**트래픽 급감 알림**은 간과되기 쉽지만, Circuit Breaker가 잘못된 임계값으로 열려버리거나 라우팅 설정 변경이 의도치 않게 적용됐을 때 빠르게 감지할 수 있는 중요한 시그널이다.

---

### 예제 3: Canary 라우팅 — 가중치 분배 검증 쿼리

Weight-based 라우팅을 사용할 때 실제 트래픽 분배가 설정값과 일치하는지 주기적으로 검증해야 한다.

```promql
# Canary 버전(v2)의 실제 트래픽 비율 계산
(
  sum(rate(gateway.request.duration_count{route="product-service-v2"}[10m]))
  /
  (
    sum(rate(gateway.request.duration_count{route="product-service-v1"}[10m]))
    +
    sum(rate(gateway.request.duration_count{route="product-service-v2"}[10m]))
  )
) * 100
```

Grafana에서 이 쿼리를 패널로 만들어두면 "10% Canary 배포"를 했을 때 실제로 10±2% 범위에서 트래픽이 흐르고 있는지 실시간 확인이 가능하다. **설정과 실제 동작의 괴리는 생각보다 자주 발생한다.**

---

## 주의사항 및 트레이드오프

### 1. 로깅 수준과 성능 비용의 균형

Gateway에서 모든 요청을 상세히 로깅하면 고트래픽 환경에서 Gateway 자체가 병목이 된다. 실전에서 사용하는 접근법은 **샘플링 기반 상세 로깅**이다.

- 정상 요청: 1~5% 샘플링
- 4xx 요청: 100% 로깅 (클라이언트 디버깅 필요)
- 5xx 요청: 100% 로깅 + 트레이스 연동
- 지연 P99 초과 요청: 100% 로깅

RPS가 10,000을 넘어가는 환경에서 모든 요청을 로깅하면 로그 스토리지 비용이 선형적으로 증가하고, I/O 경합이 Gateway 응답 지연에 직접 영향을 준 사례를 흔히 볼 수 있다.

### 2. Circuit Breaker 상태 변이의 가시성

Circuit Breaker가 OPEN → HALF-OPEN → CLOSED로 전이될 때, **이 상태 변화 이벤트 자체를 별도 로그 스트림으로 기록**해야 한다. 메트릭으로는 에러율 변화만 보이고, 실제로 Circuit Breaker가 개입했는지 알 수 없다.

```java
// Resilience4j 이벤트 리스너 예시
circuitBreaker.getEventPublisher()
    .onStateTransition(event -> 
        log.warn("[CircuitBreaker] route={} {} -> {}",
            routeId,
            event.getStateTransition().getFromState(),
            event.getStateTransition().getToState())
    )
    .onCallNotPermitted(event ->
        meterRegistry.counter("gateway.circuit_breaker.rejected",
            "route", routeId).increment()
    );
```

### 3. Health Check와 Passive Health Check의 차이

많은 팀이 Active Health Check(주기적 ping)만 설정하고 운영한다. 그러나 업스트림이 헬스 엔드포인트는 응답하면서 실제 트래픽은 처리 못 하는 상황(DB 커넥션 고갈 등)에서 Active Health Check는 무력하다.

**Passive Health Check**(실제 요청의 에러율 기반 자동 비활성화)를 함께 구성하고, 두 방식의 판단이 충돌할 경우의 우선순위를 명확히 정의해야 한다.

### 4. 메트릭 카디널리티 폭발

라우팅 태그에 사용자 ID, 세션 ID처럼 고유값이 높은 레이블을 포함하면 Prometheus의 시계열 수가 폭발적으로 증가한다. Gateway 필터에서 메트릭 태그를 설계할 때 **반드시 낮은 카디널리티 값만 사용**해야 한다. 일반적으로 `route`, `method`, `status_class` 조합이면 충분하다.

---

## 정리

API Gateway 운영 모니터링의 성숙도는 다음 순서로 발전한다.

1. **기초**: 가동 여부 확인 (ping, 헬스 엔드포인트)
2. **중급**: 골든 시그널 메트릭 수집 + 임계값 기반 알림
3. **고급**: 분산 트레이스 연동, 라우팅 전략별 메트릭 세분화
4. **심화**: 이상 탐지(anomaly detection), 트래픽 패턴 기반 자동 스케일링 연동

대부분의 팀은 2단계에서 멈추는데, **3단계로 넘어가는 임계점은 "에러가 발생했는데 어떤 서비스 때문인지 로그 없이 추론해야 하는 순간"**이다. 그 순간이 왔을 때 이미 분산 트레이스가 붙어있어야 한다.

Gateway는 모든 트래픽이 지나는 만큼 잘 설계된 운영 계측 코드 한 줄이 열 개의 개별 서비스에 계측 코드를 추가하는 것보다 높은 ROI를 가진다. 초기 운영 설계에 시간을 투자할 가치가 충분히 있다.
