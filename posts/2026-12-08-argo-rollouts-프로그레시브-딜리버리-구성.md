# Argo Rollouts 프로그레시브 딜리버리 구성

## 개요

Kubernetes 환경에서 애플리케이션을 안전하게 배포하는 일은 단순히 `kubectl apply`를 실행하는 것 이상의 전략이 필요하다. 특히 트래픽이 많은 프로덕션 환경에서는 새 버전이 가진 잠재적 버그가 전체 사용자에게 즉시 노출되는 위험을 감수해야 하는 상황이 발생한다.

**Argo Rollouts**는 이러한 문제를 해결하기 위해 등장한 Kubernetes 컨트롤러로, **프로그레시브 딜리버리(Progressive Delivery)** 패턴을 네이티브하게 지원한다. 카나리(Canary), 블루/그린(Blue/Green) 배포를 선언적으로 정의하고, 메트릭 기반의 자동 프로모션 혹은 롤백까지 연동할 수 있다.

이 글에서는 Argo Rollouts의 핵심 개념부터 실전에서 바로 활용할 수 있는 카나리 배포 구성 예제, 그리고 도입 시 반드시 고려해야 할 트레이드오프까지 단계적으로 살펴본다.

---

## 핵심 개념

### Rollout 리소스

Argo Rollouts는 Kubernetes의 기본 `Deployment` 리소스를 대체하는 `Rollout` CRD(Custom Resource Definition)를 제공한다. 기존 `Deployment`와 스펙이 거의 동일하지만, `.spec.strategy` 필드에서 `canary` 또는 `blueGreen` 전략을 지정할 수 있다는 점이 핵심 차이다.

### 프로그레시브 딜리버리란?

프로그레시브 딜리버리는 새 버전을 소수의 사용자에게 먼저 노출하고, 메트릭·에러율·레이턴시 등의 지표를 관찰한 후 단계적으로 트래픽을 확대하는 배포 방식이다. 이를 통해:

- **블ast 레이디어스(Blast Radius)** 를 최소화할 수 있다.
- 자동화된 메트릭 분석으로 사람의 개입 없이 롤백을 트리거할 수 있다.
- 배포와 릴리스를 분리(Deploy != Release)하여 더 유연한 운영이 가능해진다.

### 주요 컴포넌트

| 컴포넌트 | 역할 |
|---|---|
| `Rollout` | 배포 전략을 정의하는 CRD |
| `AnalysisTemplate` | 메트릭 기반 분석 로직 정의 |
| `AnalysisRun` | 분석 실행 인스턴스 |
| `Experiment` | 여러 버전을 동시에 실험하는 기능 |

---

## 실전 예제

### 1. 환경 준비

Argo Rollouts는 Helm 또는 매니페스트로 설치할 수 있다.

```bash
# Namespace 생성 및 Argo Rollouts 설치
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml

# kubectl 플러그인 설치 (macOS 기준)
brew install argoproj/tap/kubectl-argo-rollouts
```

### 2. 카나리 배포 Rollout 정의

아래는 Istio를 트래픽 관리 도구로 사용하는 카나리 배포 예제다. `steps`를 통해 트래픽 가중치를 단계적으로 올리고, `pause`로 수동 프로모션 또는 대기 시간을 설정한다.

```yaml
# rollout-canary.yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: my-app
  namespace: production
spec:
  replicas: 10
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: my-app
          image: my-registry/my-app:v1.0.0
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
  strategy:
    canary:
      # Istio VirtualService와 연동
      trafficRouting:
        istio:
          virtualService:
            name: my-app-vsvc
            routes:
              - primary
          destinationRule:
            name: my-app-destrule
            canarySubsetName: canary
            stableSubsetName: stable
      steps:
        - setWeight: 5        # 1단계: 5% 트래픽
        - pause: {duration: 5m}
        - analysis:           # 메트릭 분석 시작
            templates:
              - templateName: success-rate
            args:
              - name: service-name
                value: my-app
        - setWeight: 20       # 2단계: 20% 트래픽
        - pause: {duration: 10m}
        - setWeight: 50       # 3단계: 50% 트래픽
        - pause: {}           # 무기한 대기 (수동 프로모션 필요)
        - setWeight: 100      # 최종: 전체 트래픽
      canaryMetadata:
        labels:
          version: canary
      stableMetadata:
        labels:
          version: stable
```

### 3. Istio VirtualService 및 DestinationRule

Argo Rollouts가 트래픽 가중치를 조절하려면 서비스 메시와의 연동이 필요하다. Istio를 사용하는 경우 아래와 같이 초기 VirtualService와 DestinationRule을 정의한다.

```yaml
# virtual-service.yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: my-app-vsvc
  namespace: production
spec:
  hosts:
    - my-app
  http:
    - name: primary
      route:
        - destination:
            host: my-app
            subset: stable
          weight: 100
        - destination:
            host: my-app
            subset: canary
          weight: 0
---
# destination-rule.yaml
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: my-app-destrule
  namespace: production
spec:
  host: my-app
  subsets:
    - name: stable
      labels:
        version: stable
    - name: canary
      labels:
        version: canary
```

### 4. AnalysisTemplate으로 메트릭 자동 분석

Prometheus를 활용하여 성공률(success rate)을 기반으로 배포를 자동 평가하는 `AnalysisTemplate`을 정의한다.

```yaml
# analysis-template.yaml
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
  namespace: production
spec:
  args:
    - name: service-name
  metrics:
    - name: success-rate
      interval: 1m
      # 연속 3회 실패 시 배포 중단
      consecutiveErrorLimit: 3
      successCondition: result[0] >= 0.95
      failureLimit: 3
      provider:
        prometheus:
          address: http://prometheus.monitoring.svc.cluster.local:9090
          query: |
            sum(
              rate(
                http_requests_total{
                  service="{{args.service-name}}",
                  status!~"5.."
                }[5m]
              )
            ) /
            sum(
              rate(
                http_requests_total{
                  service="{{args.service-name}}"
                }[5m]
              )
            )
    - name: avg-latency
      interval: 1m
      successCondition: result[0] < 0.5
      failureLimit: 2
      provider:
        prometheus:
          address: http://prometheus.monitoring.svc.cluster.local:9090
          query: |
            histogram_quantile(
              0.95,
              sum(
                rate(
                  http_request_duration_seconds_bucket{
                    service="{{args.service-name}}"
                  }[5m]
                )
              ) by (le)
            )
```

### 5. 배포 실행 및 모니터링

```bash
# 새 버전으로 이미지 업데이트 (배포 트리거)
kubectl argo rollouts set image my-app \
  my-app=my-registry/my-app:v2.0.0 \
  -n production

# 실시간 상태 확인
kubectl argo rollouts get rollout my-app -n production --watch

# 수동 프로모션 (pause 단계에서 다음 단계로 진행)
kubectl argo rollouts promote my-app -n production

# 문제 발생 시 즉시 롤백
kubectl argo rollouts abort my-app -n production
kubectl argo rollouts undo my-app -n production
```

### 6. Argo Rollouts 대시보드

kubectl 플러그인으로 로컬 대시보드를 실행하면 배포 상태를 시각적으로 확인할 수 있다.

```bash
kubectl argo rollouts dashboard
# 브라우저에서 http://localhost:3100 접근
```

---

## 주의사항 및 트레이드오프

### 1. 서비스 메시 의존성

트래픽 가중치 기반의 세밀한 카나리 배포를 구현하려면 Istio, Linkerd, AWS ALB, NGINX Ingress 등 외부 트래픽 관리 도구가 필요하다. 이러한 인프라가 없다면 Rollout은 레플리카 수 비율로만 트래픽을 조절하는 **Pod 비율 기반 카나리**로 동작하게 되며, 정밀도가 떨어진다. 도입 전 조직의 현재 인프라 상태를 반드시 점검해야 한다.

### 2. 기존 Deployment와의 공존 문제

`Rollout`은 `Deployment`를 완전히 대체하므로, 기존에 `Deployment`로 관리하던 워크로드를 마이그레이션할 때 주의가 필요하다. Helm 차트로 관리하는 경우 `kind: Deployment`를 `kind: Rollout`으로 변경하는 과정에서 일시적인 서비스 중단이 발생할 수 있다. 블루/그린 패턴으로 마이그레이션 자체를 수행하는 것을 권장한다.

### 3. AnalysisTemplate 설계의 복잡성

메트릭 기반 자동 분석은 강력하지만, **잘못된 임계값 설정은 불필요한 롤백을 야기**하거나 반대로 문제가 있는 버전을 프로모션시키는 결과를 낳는다. 임계값은 과거 데이터를 기반으로 충분한 베이스라인을 측정한 후 설정해야 하며, 처음에는 메트릭 분석 결과를 모니터링용으로만 사용하다가 점진적으로 자동 롤백을 활성화하는 접근법이 안전하다.

### 4. 스테이트풀 서비스에 대한 적용 한계

데이터베이스 스키마 변경이나 메시지 큐 프로토콜 변경이 동반된 배포는 카나리 패턴 적용이 까다롭다. v1과 v2가 동시에 운영될 때 하위 호환성을 보장하는 **Expand-Contract 패턴**을 함께 적용해야 하며, 이는 별도의 마이그레이션 전략이 필요하다.

### 5. 헤더/쿠키 기반 카나리 (트래픽 셰이딩)

특정 사용자 그룹만 새 버전에 노출시키고 싶다면 단순 가중치 기반이 아닌 **헤더 또는 쿠키 기반 라우팅**이 필요하다. 이 경우 Argo Rollouts의 `headerRouting` 기능이나 Istio의 `match` 조건을 조합해야 하며, 구성이 더 복잡해진다.

---

## 정리

Argo Rollouts는 Kubernetes 환경에서 프로그레시브 딜리버리를 구현하는 데 있어 매우 성숙하고 실용적인 도구다. 주요 가치를 요약하면 다음과 같다.

- **선언적 배포 전략**: `Rollout` 스펙으로 전략의 모든 단계를 코드로 관리할 수 있다.
- **자동화된 품질 게이트**: `AnalysisTemplate`으로 Prometheus·Datadog 등 외부 메트릭 시스템과 연동하여 배포를 자동 평가한다.
- **다양한 트래픽 관리 도구 지원**: Istio, Linkerd, NGINX, AWS ALB 등과의 통합을 공식 지원한다.
- **GitOps 친화적**: Argo CD와 함께 사용하면 Git 리포지토리 기반의 완전한 CI/CD 파이프라인을 구성할 수 있다.

도입 시에는 처음부터 완전 자동화를 목표로 하기보다, **수동 프로모션 → 메트릭 모니터링 → 자동 분석 활성화** 순서로 단계적으로 적용하는 것이 현실적이다. 조직의 인프라 성숙도와 모니터링 체계가 갖춰진 상태에서 Argo Rollouts를 올려야 그 진가를 발휘할 수 있다.
