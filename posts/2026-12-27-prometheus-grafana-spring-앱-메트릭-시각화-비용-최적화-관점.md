# Prometheus + Grafana Spring 앱 메트릭 시각화 — 비용 최적화 관점

## 개요

Prometheus + Grafana 스택은 Spring 애플리케이션 모니터링의 사실상 표준으로 자리 잡았다. 기본 설치부터 Micrometer 연동, 대시보드 구성까지는 이미 수많은 가이드가 존재한다. 그런데 운영 환경에서 이 스택을 실제로 돌려보면 예상치 못한 비용 문제와 마주치게 된다.

메트릭 수집 자체는 무료처럼 보이지만, **저장 공간, 네트워크 트래픽, 쿼리 연산 비용**은 서비스 규모가 커질수록 무시할 수 없는 수준이 된다. 특히 클라우드 환경에서 Prometheus를 운영하거나 Grafana Cloud를 활용할 경우, 메트릭 카디널리티 설계 하나가 월 수십만 원의 비용 차이를 만들어낼 수 있다.

이 글에서는 기본 셋업은 이미 되어 있다는 전제 하에, **메트릭 카디널리티 관리, 스크래핑 주기 최적화, 원격 스토리지 비용 절감, 불필요한 메트릭 필터링** 등 실전에서 바로 적용할 수 있는 비용 최적화 전략을 다룬다.

---

## 핵심 개념: 비용의 근원을 이해하라

### 1. 카디널리티가 곧 비용이다

Prometheus의 비용 구조를 이해하는 핵심은 **시계열(time series) 개수**다. 시계열은 메트릭 이름과 레이블 조합의 고유한 집합이다.

```
http_server_requests_seconds_count{method="GET", uri="/api/users", status="200", instance="pod-1"}
```

위 메트릭에서 `uri` 레이블에 `/api/users/12345`, `/api/users/67890` 처럼 사용자 ID가 포함되는 순간, 카디널리티는 사용자 수만큼 폭발적으로 증가한다. Prometheus는 모든 고유 시계열을 메모리에 유지하므로, 카디널리티가 높아지면 메모리 사용량과 저장 비용이 선형 이상으로 증가한다.

Grafana Cloud 기준으로 Active Series 과금이 시작되는 임계치는 플랜마다 다르지만, 카디널리티 1만 이하와 100만 이상은 월 비용이 수십 배 차이날 수 있다.

### 2. 스크래핑 주기와 보존 기간의 트레이드오프

| 스크래핑 주기 | 하루 샘플 수 (메트릭 1개 기준) | 디스크 사용량 (약) |
|:---:|:---:|:---:|
| 15초 | 5,760 | ~1.5KB/day |
| 30초 | 2,880 | ~0.75KB/day |
| 60초 | 1,440 | ~0.4KB/day |

단일 메트릭 기준으론 미미하지만, 시계열이 10만 개를 넘어서면 15초 주기와 60초 주기의 차이는 하루 수백 MB에 달한다. 보존 기간 90일을 적용하면 그 차이가 수십 GB로 벌어진다.

---

## 실전 예제

### 예제 1: Spring Boot에서 고카디널리티 레이블 제거

Micrometer의 `WebMvcTagsContributor`를 커스터마이징해서 URI 레이블에 동적 경로 변수가 포함되지 않도록 필터링한다.

```java
@Configuration
public class MetricsConfig {

    @Bean
    public WebMvcTagsContributor customTagsContributor() {
        return (request, response, handlerObject, exception) -> {
            // 동적 경로 변수를 패턴으로 정규화
            String uri = (String) request.getAttribute(HandlerMapping.BEST_MATCHING_PATTERN_ATTRIBUTE);
            if (uri == null) {
                uri = "unknown";
            }
            // /api/users/12345 -> /api/users/{id} 로 정규화됨
            return Tags.of("normalized_uri", uri);
        };
    }
}
```

Spring MVC는 `HandlerMapping.BEST_MATCHING_PATTERN_ATTRIBUTE`에 이미 패턴을 저장하므로, 이를 활용하면 별도 파싱 없이 `/api/users/{id}` 형태로 정규화된 URI를 얻을 수 있다.

또한 불필요한 Actuator 메트릭 자체를 비활성화하는 것도 중요하다:

```yaml
management:
  metrics:
    enable:
      jvm: true
      process: true
      system: false          # 시스템 메트릭 비활성화 (별도 노드 익스포터가 담당)
      tomcat: false          # Tomcat 내부 메트릭 비활성화
      hikaricp: true
      spring.data: false     # Spring Data Repository 메트릭 비활성화
    distribution:
      percentiles-histogram:
        http.server.requests: false   # 히스토그램 비활성화 (카디널리티 급증 주의)
      percentiles:
        http.server.requests: 0.5, 0.95, 0.99
```

`percentiles-histogram`을 활성화하면 버킷 수만큼 시계열이 추가 생성된다. 대부분의 경우 `percentiles`만으로 충분하다.

---

### 예제 2: Prometheus scrape_interval 및 recording rule 최적화

`prometheus.yml`에서 글로벌 주기와 대상별 주기를 분리하여 비용을 절감할 수 있다.

```yaml
global:
  scrape_interval: 60s       # 기본값을 60초로 올림
  evaluation_interval: 60s

scrape_configs:
  - job_name: 'spring-app-prod'
    scrape_interval: 15s     # 프로덕션 핵심 앱만 15초 유지
    static_configs:
      - targets: ['app-prod:8080']

  - job_name: 'spring-app-staging'
    scrape_interval: 60s     # 스테이징은 60초로 완화
    static_configs:
      - targets: ['app-staging:8080']

  - job_name: 'spring-app-batch'
    scrape_interval: 120s    # 배치 앱은 2분 주기
    static_configs:
      - targets: ['app-batch:8080']
```

**Recording Rule**을 사용하면 대시보드에서 반복적으로 계산하는 무거운 쿼리를 사전 집계해 쿼리 비용을 줄일 수 있다:

```yaml
# recording_rules.yml
groups:
  - name: spring_app_aggregations
    interval: 60s
    rules:
      # 고비용 rate 계산을 미리 집계
      - record: job:http_server_requests:rate5m
        expr: |
          sum by (job, uri, status) (
            rate(http_server_requests_seconds_count[5m])
          )
      
      # p99 응답 시간 사전 계산
      - record: job:http_server_requests_p99:5m
        expr: |
          histogram_quantile(0.99,
            sum by (job, le) (
              rate(http_server_requests_seconds_bucket[5m])
            )
          )
```

Grafana에서 여러 패널이 동일한 `rate(http_server_requests_seconds_count[5m])` 쿼리를 반복 실행하면 Thanos/Cortex 등 원격 스토리지 과금이 쿼리 횟수 기준으로 누적된다. Recording Rule로 미리 집계하면 대시보드 로드 시 발생하는 쿼리 비용을 대폭 줄일 수 있다.

---

### 예제 3: metric_relabel_configs로 Prometheus 수집 단계 필터링

스크래핑 후 저장 전에 불필요한 메트릭을 드롭하는 것이 가장 효율적인 비용 절감 방법이다.

```yaml
scrape_configs:
  - job_name: 'spring-app'
    static_configs:
      - targets: ['app:8080']
    metric_relabel_configs:
      # 불필요한 JVM GC 상세 메트릭 제거
      - source_labels: [__name__]
        regex: 'jvm_gc_live_data_size_bytes|jvm_gc_max_data_size_bytes'
        action: drop
      
      # 고카디널리티 Tomcat 스레드 상세 메트릭 제거
      - source_labels: [__name__]
        regex: 'tomcat_.*'
        action: drop
      
      # 특정 레이블 값 정규화 (카디널리티 감소)
      - source_labels: [exception]
        regex: 'org\.springframework\..*'
        target_label: exception
        replacement: 'SpringException'
      
      # 불필요한 고카디널리티 레이블 제거
      - regex: 'pod_template_hash|controller_revision_hash'
        action: labeldrop
```

`metric_relabel_configs`는 Prometheus 서버에서 처리하므로 애플리케이션 코드 수정 없이 인프라 레벨에서 비용을 제어할 수 있다. 특히 `exception` 레이블은 스택 트레이스 클래스명이 그대로 붙는 경우가 있어 카디널리티를 폭발시키는 주범이 된다.

---

## 주의사항 및 트레이드오프

### 모니터링 정밀도 vs 비용의 균형

스크래핑 주기를 60초로 늘리면 비용은 절감되지만, **짧은 스파이크 감지가 불가능**해진다. 초당 수천 건의 에러가 발생했다가 30초 만에 복구된 사건은 60초 주기 스크래핑에서 완전히 묻힐 수 있다.

**권장 전략**: 프로덕션 핵심 SLI(Service Level Indicator) 메트릭은 15~30초를 유지하고, 그 외 디버깅용 세부 메트릭은 60초 이상으로 완화한다. 모든 메트릭을 동일한 정밀도로 수집하는 것은 비효율적이다.

### Recording Rule의 함정

Recording Rule은 집계 과정에서 **원본 레이블 조합의 세부 정보를 잃는다**. 예를 들어 `sum by (job)` 으로 집계한 경우 이후에 특정 `instance`별 드릴다운이 불가능해진다. 운영 중에 Recording Rule의 집계 기준을 변경하면 Grafana 대시보드의 과거 데이터와 불일치가 발생할 수 있으므로, 처음부터 적절한 집계 단위를 설계해야 한다.

### 원격 스토리지(Thanos, Cortex) 도입 시 고려 사항

장기 보존이 필요한 경우 Thanos Compactor의 다운샘플링 기능을 활용하면 오래된 데이터일수록 해상도를 낮춰 저장 비용을 크게 줄일 수 있다:

| 보존 기간 | 해상도 | 디스크 절감 효과 |
|:---:|:---:|:---:|
| 0~2시간 | Raw (원본) | 기준 |
| 2시간~10일 | 5분 집계 | ~50~70% 절감 |
| 10일 이상 | 1시간 집계 | ~90% 절감 |

단, 1시간 집계 데이터에서는 짧은 이상 패턴을 소급해서 분석하는 것이 불가능해진다. 인시던트 사후 분석(postmortem)을 위해 얼마나 긴 기간의 Raw 데이터가 필요한지 팀 내에서 명확히 정의하고 보존 정책을 수립해야 한다.

### Grafana Cloud 과금 모델 이해

Grafana Cloud는 주로 **Active Series 수**와 **로그 볼륨**으로 과금한다. 대시보드 패널 수나 사용자 수보다 Prometheus에서 보내는 시계열 수가 직접적인 비용 드라이버다. 따라서 Grafana Cloud로 `remote_write`를 구성할 때는 반드시 `write_relabel_configs`를 사용해 불필요한 시계열을 필터링한 후 전송해야 한다:

```yaml
remote_write:
  - url: "https://prometheus-prod-xx.grafana.net/api/prom/push"
    write_relabel_configs:
      - source_labels: [__name__]
        regex: 'go_.*|promhttp_.*'   # Go 런타임/Prometheus 자체 메트릭 제외
        action: drop
```

---

## 정리

Prometheus + Grafana 스택의 비용 최적화는 "덜 수집하고 더 잘 보는" 방향으로 수렴한다. 핵심 원칙을 정리하면 다음과 같다:

1. **카디널리티를 설계 단계에서 통제하라**: 동적 값(ID, 경로 변수, 스택 트레이스)이 레이블에 포함되지 않도록 Micrometer 커스터마이징과 `metric_relabel_configs`를 함께 적용한다.

2. **스크래핑 주기를 차별화하라**: 모든 대상을 동일한 주기로 수집하지 말고, 중요도와 변동성에 따라 15초/30초/60초를 분리 적용한다.

3. **Recording Rule로 쿼리 비용을 사전 차단하라**: 대시보드에서 반복되는 무거운 계산은 사전 집계해 실시간 쿼리 부하와 원격 스토리지 과금을 줄인다.

4. **불필요한 메트릭은 수집 전에 버려라**: 수집 후 삭제보다 수집 자체를 막는 것이 메모리와 비용 모두에서 효율적이다.

5. **장기 보존은 다운샘플링으로 해결하라**: Thanos Compactor를 활용해 오래된 데이터는 해상도를 낮춰 저장하고, Raw 데이터 보존 기간은 팀의 실제 요구에 맞게 최소화한다.

모니터링 비용 최적화는 가시성을 희생하는 것이 아니라, **실제로 필요한 것을 정확히 수집하는 것**이다. 처음부터 메트릭 설계에 비용 관점을 반영하는 것이 사후 최적화보다 훨씬 효과적이다.
