# 서비스 메시 Istio와 Spring Boot 연동 가이드 — 실전 마이그레이션 사례

## 개요: "설치는 했는데, 그다음이 문제였다"

Istio 기본 설치와 Spring Boot 사이드카 주입까지는 공식 문서만 따라가도 어렵지 않다. 진짜 어려움은 그 이후에 시작된다. 기존에 운영 중인 Spring Boot 기반 마이크로서비스를 Istio 메시 안으로 옮기는 과정에서 팀들이 실제로 맞닥뜨리는 문제들 — 헬스체크 실패, mTLS 충돌, 타임아웃 정책 중복, 트레이싱 컨텍스트 유실 — 은 튜토리얼에서는 잘 다루지 않는다.

이 글은 Istio를 이미 알고 있는 독자를 대상으로, **기존 Spring Boot 서비스를 Istio 메시로 마이그레이션하는 실전 과정**에서 발생하는 구체적인 문제와 해결 패턴에 집중한다.

---

## 핵심 개념: 마이그레이션 전에 반드시 재정립해야 할 것들

### 1. 레질리언스 책임의 이전

기존 Spring Boot 서비스는 대부분 `spring-cloud-loadbalancer`, `Resilience4j`, `Feign`의 타임아웃/재시도 설정으로 레질리언스를 구현했다. Istio를 도입하면 이 책임이 **사이드카(Envoy 프록시) 레이어로 이전**된다.

문제는 두 레이어가 동시에 동작할 때다. 예를 들어 Resilience4j가 3회 재시도하고, Envoy도 3회 재시도하면 최악의 경우 **9번의 요청**이 upstream 서비스로 전달된다. 멱등하지 않은 API에서 이는 데이터 정합성 문제로 직결된다.

마이그레이션 전에 팀 내에서 반드시 결정해야 할 질문:

- 재시도/타임아웃 정책을 Istio에서 단일화할 것인가, 애플리케이션 레이어와 분리해서 운용할 것인가?
- Circuit Breaker는 Envoy의 `outlierDetection`으로 대체할 것인가, Resilience4j를 유지할 것인가?

### 2. mTLS 전환 모드 선택

Istio의 mTLS는 `PERMISSIVE`와 `STRICT` 두 모드가 있다. 마이그레이션 중에는 반드시 단계적으로 접근해야 한다.

| 단계 | PeerAuthentication 모드 | 설명 |
|------|------------------------|------|
| 1단계 | PERMISSIVE | 평문 + mTLS 혼용 허용, 기존 서비스 영향 없음 |
| 2단계 | 서비스별 STRICT 적용 | 메시 내부 서비스부터 점진적 전환 |
| 3단계 | 네임스페이스 전체 STRICT | 완전 전환 완료 후 적용 |

---

## 실전 예제: 마이그레이션 과정의 핵심 패턴

### 패턴 1: 애플리케이션 레이어 레질리언스 정리

기존 Feign + Resilience4j 구성에서 Istio로 재시도를 위임할 때, 애플리케이션 단의 재시도는 **제거하거나 1회로 고정**해야 한다.

```java
// Before: Resilience4j 재시도 활성화
@FeignClient(name = "order-service")
@Retry(name = "orderRetry") // 제거 대상
public interface OrderClient {
    @GetMapping("/orders/{id}")
    OrderResponse getOrder(@PathVariable Long id);
}

// After: 재시도 비활성화, 타임아웃만 Feign 레벨에서 유지 (Envoy 타임아웃의 110% 여유)
@FeignClient(
    name = "order-service",
    configuration = NoRetryFeignConfig.class
)
public interface OrderClient {
    @GetMapping("/orders/{id}")
    OrderResponse getOrder(@PathVariable Long id);
}
```

```java
@Configuration
public class NoRetryFeignConfig {

    @Bean
    public Retryer retryer() {
        return Retryer.NEVER_RETRY; // Istio VirtualService가 재시도 담당
    }

    @Bean
    public Request.Options options() {
        // Envoy 타임아웃이 3s라면 Feign은 3.3s로 살짝 길게 설정
        // Envoy가 먼저 끊도록 보장
        return new Request.Options(1000, TimeUnit.MILLISECONDS, 3300, TimeUnit.MILLISECONDS, true);
    }
}
```

Istio 쪽 VirtualService 재시도 설정:

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: order-service
spec:
  hosts:
    - order-service
  http:
    - timeout: 3s
      retries:
        attempts: 2
        perTryTimeout: 1s
        retryOn: gateway-error,connect-failure,retriable-4xx
      route:
        - destination:
            host: order-service
```

> **주의**: `retriable-4xx`는 HTTP 409(Conflict) 같은 응답도 재시도 대상이 될 수 있다. 비즈니스 로직상 재시도하면 안 되는 상태 코드는 명시적으로 제외해야 한다.

---

### 패턴 2: Spring Boot Actuator 헬스체크와 Envoy 충돌 해결

Istio 사이드카 주입 후 가장 먼저 나타나는 현상 중 하나는 **Pod 기동 초기에 readinessProbe가 실패**하는 것이다. Envoy 프록시가 완전히 초기화되기 전에 kubelet이 헬스체크를 시도하기 때문이다.

Kubernetes 1.28+ 환경에서는 `startupProbe`와 `holdApplicationUntilProxyStarts` 옵션을 함께 사용하는 것이 권장된다.

```yaml
# MeshConfig 또는 ProxyConfig 설정
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  meshConfig:
    defaultConfig:
      holdApplicationUntilProxyStarts: true  # Envoy 준비 완료 후 앱 시작
```

```yaml
# Deployment 설정
spec:
  template:
    spec:
      containers:
        - name: order-service
          startupProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            failureThreshold: 30
            periodSeconds: 5
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 0
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 15
```

Spring Boot 3.x에서는 `/actuator/health/readiness`와 `/actuator/health/liveness`가 기본으로 분리되어 있어 Istio 환경에 더 잘 맞는다. 2.x를 사용 중이라면 반드시 명시적으로 활성화해야 한다.

```yaml
# application.yml
management:
  health:
    probes:
      enabled: true
  endpoint:
    health:
      probes:
        add-additional-paths: true
```

---

### 패턴 3: 분산 트레이싱 컨텍스트 전파

Istio는 Envoy 레벨에서 트레이싱 헤더를 생성하지만, **서비스 간 헤더 전파는 애플리케이션이 직접 수행**해야 한다. 이를 모르면 Jaeger/Zipkin에서 트레이스 체인이 끊겨서 보인다.

Spring Boot에서 Micrometer Tracing을 사용하는 경우, B3 헤더 전파가 자동으로 처리된다. 하지만 Feign이나 RestTemplate 외부에서 `WebClient`나 `HttpClient`를 직접 사용한다면 명시적으로 설정해야 한다.

```java
@Configuration
public class TracingWebClientConfig {

    @Bean
    public WebClient tracingWebClient(ObservationRegistry observationRegistry) {
        return WebClient.builder()
            .observationRegistry(observationRegistry)
            // Micrometer가 자동으로 B3/W3C TraceContext 헤더를 주입
            .build();
    }
}
```

Istio가 기대하는 헤더 목록을 application.yml에서 명시적으로 관리:

```yaml
# Istio가 샘플링에 사용하는 헤더들
# x-request-id, x-b3-traceid, x-b3-spanid, x-b3-parentspanid,
# x-b3-sampled, x-b3-flags, x-ot-span-context
management:
  tracing:
    sampling:
      probability: 0.1  # 운영 환경: 10% 샘플링
    propagation:
      type: b3  # Istio 기본값과 일치시킴
```

---

### 패턴 4: Namespace 단위 점진적 mTLS 전환

전체 클러스터를 한 번에 STRICT로 전환하면 메시 외부 레거시 서비스와의 통신이 즉시 차단된다. 아래와 같이 네임스페이스 단위로 단계적으로 전환한다.

```yaml
# 1단계: 대상 네임스페이스만 PERMISSIVE로 시작
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: payments  # 타겟 네임스페이스
spec:
  mtls:
    mode: PERMISSIVE
```

```yaml
# 2단계: 트래픽 모니터링 후 STRICT 전환
# 전환 전 아래 메트릭으로 평문 트래픽 존재 여부 확인
# istio_requests_total{connection_security_policy="none", destination_namespace="payments"}
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: payments
spec:
  mtls:
    mode: STRICT
```

Prometheus 쿼리로 평문 트래픽 여부를 사전에 확인하는 것이 핵심이다.

```promql
# STRICT 전환 전 반드시 확인: 0이어야 안전
sum(
  rate(istio_requests_total{
    connection_security_policy="none",
    destination_namespace="payments"
  }[5m])
) by (source_workload, destination_workload)
```

---

## 주의사항 및 트레이드오프

### 1. 사이드카 오버헤드는 실측이 필수

Envoy 사이드카는 서비스당 추가적인 CPU/메모리를 소비한다. 일반적으로 사이드카당 최소 50~100m CPU, 128~256Mi 메모리를 예약 자원으로 고려해야 한다. 서비스 수가 수십 개를 넘어가면 클러스터 전체 리소스 계획을 다시 수립해야 한다.

특히 짧은 주기의 배치성 Job이나 초단위로 뜨고 내려가는 Pod에 사이드카를 주입하면 시작 지연이 체감될 수 있다. 이런 경우에는 `sidecar.istio.io/inject: "false"` 어노테이션으로 선택적 제외를 고려한다.

### 2. Istio 버전 업그레이드 복잡성

Istio는 Control Plane과 Data Plane(사이드카) 버전을 함께 관리해야 한다. 메이저 버전 업그레이드 시 Canary Upgrade 방식을 사용하면 무중단이 가능하지만, Spring Boot 서비스의 재배포 타이밍과 맞물려 복잡도가 올라간다. 버전 호환 매트릭스를 팀 내 문서로 관리하는 것을 강권한다.

### 3. 디버깅 복잡도 증가

네트워크 문제 발생 시 Envoy 로그와 애플리케이션 로그를 모두 확인해야 한다. `istioctl proxy-config` 커맨드와 Kiali 대시보드를 팀 전체가 사용할 수 있도록 사전에 교육하지 않으면, 장애 대응 시간이 오히려 늘어날 수 있다.

```bash
# 특정 Pod의 Envoy 라우팅 설정 확인
istioctl proxy-config routes order-service-7d8f9b-xxx -n payments

# 클러스터 연결 상태 진단
istioctl analyze -n payments
```

### 4. Gateway vs Ingress Controller 중복

기존에 NGINX Ingress Controller를 사용 중이라면, Istio Gateway와의 역할 분리를 명확히 해야 한다. 두 레이어가 TLS 종료를 중복으로 처리하면 인증서 관리 포인트가 늘어나고 트러블슈팅이 어려워진다. 일반적으로 Istio Gateway로 단일화하거나, 외부 트래픽은 기존 Ingress가 받고 내부 메시 정책만 Istio가 담당하도록 역할을 명확히 분리하는 두 가지 선택지 중 팀 상황에 맞게 결정한다.

---

## 정리

Istio 마이그레이션은 단순한 인프라 작업이 아니라, **애플리케이션 레벨의 레질리언스 전략을 재설계하는 과정**이다.

핵심 체크리스트로 정리하면:

1. **재시도/타임아웃 이중 적용 제거** — Feign/Resilience4j와 VirtualService 중 하나가 담당
2. **헬스체크 타이밍 보정** — `holdApplicationUntilProxyStarts` + `startupProbe` 조합
3. **트레이싱 헤더 전파 보장** — Micrometer Tracing B3 설정 확인
4. **mTLS 단계적 전환** — PERMISSIVE → 메트릭 확인 → STRICT
5. **리소스 오버헤드 사전 계획** — 사이드카 추가 비용 클러스터 단위 반영

기술적 복잡도는 분명히 올라가지만, 올바르게 마이그레이션된 Istio 환경은 가시성·보안·트래픽 제어 측면에서 운영 효율을 크게 높여준다. 중요한 것은 한 번에 완성하려 하지 않고, 네임스페이스 단위로 점진적으로 이전하면서 각 단계에서 검증하는 접근이다.
