# Kubernetes Ingress Controller 선택과 트래픽 라우팅

## 개요

Kubernetes를 운영 환경에서 사용하다 보면, 클러스터 외부의 HTTP/HTTPS 트래픽을 내부 서비스로 적절히 라우팅하는 문제를 필연적으로 마주하게 됩니다. 이 역할을 담당하는 것이 바로 **Ingress Controller**입니다.

Kubernetes 자체는 Ingress 리소스의 명세(spec)만 정의할 뿐, 실제 구현체를 번들로 제공하지 않습니다. 즉, `nginx`, `traefik`, `HAProxy`, `AWS ALB`, `Istio Gateway` 등 다양한 선택지 중 하나를 직접 선택해서 운영해야 합니다. 그리고 이 선택은 단순한 기술 취향의 문제가 아니라, **성능, 비용, 운영 복잡도, 기능 요구사항**과 직결됩니다.

이 글에서는 주요 Ingress Controller의 특징을 비교하고, 실무에서 자주 쓰이는 트래픽 라우팅 패턴을 예제와 함께 살펴봅니다.

---

## 핵심 개념

### Ingress vs Ingress Controller

먼저 용어를 명확히 정리하겠습니다.

- **Ingress 리소스**: Kubernetes API 오브젝트로, "어떤 호스트/경로로 들어오는 요청을 어떤 서비스로 보낼지"를 선언적으로 정의합니다.
- **Ingress Controller**: 위 선언을 실제로 처리하는 구현체입니다. 클러스터 내에서 Pod 형태로 실행되며, Kubernetes API를 watch하여 Ingress 리소스 변경을 감지하고, 내부 로드밸런서 설정을 동적으로 갱신합니다.

```
[외부 클라이언트]
      ↓
[LoadBalancer Service or NodePort]
      ↓
[Ingress Controller Pod]  ← Ingress 리소스 감지 및 반영
      ↓
[내부 ClusterIP Service]
      ↓
[Application Pod]
```

### 주요 Ingress Controller 비교

| 항목 | NGINX Ingress | Traefik | AWS ALB Ingress | Istio Gateway |
|---|---|---|---|---|
| 성숙도 | 매우 높음 | 높음 | AWS 종속 | 높음 |
| 설정 방식 | Annotation 중심 | CRD/Label | Annotation | CRD (VirtualService) |
| 동적 설정 반영 | reload 필요 | 무중단 | AWS API | Envoy 동적 |
| 서비스 메시 연동 | 가능 (별도 구성) | 가능 | 제한적 | 기본 제공 |
| 학습 곡선 | 낮음 | 낮음~중간 | 중간 | 높음 |
| 비용 | 낮음 | 낮음 | ALB 비용 발생 | 리소스 오버헤드 |

> **실무 조언**: 단순 HTTP 라우팅이 필요한 소규모~중규모 서비스라면 NGINX Ingress가 가장 무난합니다. mTLS, 서킷브레이커, 카나리 배포 등 고급 기능이 필요하다면 Istio, 혹은 클라우드 종속성을 감수하더라도 운영 편의성을 원한다면 ALB를 선택하는 것이 현실적입니다.

---

## 실전 예제

### 1. 기본 Path 기반 라우팅 (NGINX Ingress)

가장 흔한 패턴입니다. 단일 도메인에 여러 서비스를 경로로 분기합니다.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  namespace: production
  annotations:
    kubernetes.io/ingress.class: "nginx"
    nginx.ingress.kubernetes.io/rewrite-target: /$2
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
spec:
  tls:
    - hosts:
        - api.example.com
      secretName: api-tls-secret
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /users(/|$)(.*)
            pathType: Prefix
            backend:
              service:
                name: user-service
                port:
                  number: 8080
          - path: /orders(/|$)(.*)
            pathType: Prefix
            backend:
              service:
                name: order-service
                port:
                  number: 8080
          - path: /
            pathType: Prefix
            backend:
              service:
                name: gateway-service
                port:
                  number: 8080
```

> `rewrite-target`의 `$2` 캡처 그룹과 경로 패턴은 세트로 사용해야 합니다. 이를 누락하면 `/users/profile`이 upstream에 `/users/profile` 그대로 전달되어 서비스 내부 라우팅이 깨질 수 있습니다.

### 2. 카나리 배포 (Canary Deployment)

NGINX Ingress의 annotation을 활용한 가중치 기반 트래픽 분산입니다.

```yaml
# 메인 Ingress (기존 버전)
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress-stable
  namespace: production
  annotations:
    kubernetes.io/ingress.class: "nginx"
spec:
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app-service-v1
                port:
                  number: 8080
---
# 카나리 Ingress (신규 버전 - 20% 트래픽)
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress-canary
  namespace: production
  annotations:
    kubernetes.io/ingress.class: "nginx"
    nginx.ingress.kubernetes.io/canary: "true"
    nginx.ingress.kubernetes.io/canary-weight: "20"
    # 특정 헤더로도 카나리 강제 지정 가능
    nginx.ingress.kubernetes.io/canary-by-header: "X-Canary"
    nginx.ingress.kubernetes.io/canary-by-header-value: "true"
spec:
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app-service-v2
                port:
                  number: 8080
```

이 구성에서는 전체 트래픽의 20%가 v2로, 80%는 v1으로 흐릅니다. 또한 `X-Canary: true` 헤더를 명시적으로 보내면 항상 v2로 라우팅되므로, QA 팀이 프로덕션 환경에서 신버전을 선택적으로 검증할 수 있습니다.

### 3. Rate Limiting 설정

외부 API의 과도한 요청을 차단하는 것은 보안과 안정성 측면에서 필수입니다.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: public-api-ingress
  namespace: production
  annotations:
    kubernetes.io/ingress.class: "nginx"
    # IP 기준 초당 10개 요청 제한
    nginx.ingress.kubernetes.io/limit-rps: "10"
    # 연결 수 제한
    nginx.ingress.kubernetes.io/limit-connections: "5"
    # 화이트리스트 (내부 IP 제외)
    nginx.ingress.kubernetes.io/limit-whitelist: "10.0.0.0/8,192.168.0.0/16"
    # 429 응답 시 커스텀 에러 처리
    nginx.ingress.kubernetes.io/configuration-snippet: |
      limit_req_status 429;
spec:
  rules:
    - host: public-api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: public-api-service
                port:
                  number: 8080
```

### 4. Traefik IngressRoute (CRD 방식)

Traefik v2 이후의 CRD 기반 라우팅은 Annotation 방식보다 훨씬 명시적이고 타입 안전합니다.

```yaml
apiVersion: traefik.containo.us/v1alpha1
kind: IngressRoute
metadata:
  name: api-ingressroute
  namespace: production
spec:
  entryPoints:
    - websecure
  routes:
    - match: Host(`api.example.com`) && PathPrefix(`/v1/users`)
      kind: Rule
      services:
        - name: user-service
          port: 8080
      middlewares:
        - name: rate-limit-middleware
        - name: auth-middleware
    - match: Host(`api.example.com`) && PathPrefix(`/v1/orders`)
      kind: Rule
      services:
        - name: order-service
          port: 8080
  tls:
    certResolver: letsencrypt
---
apiVersion: traefik.containo.us/v1alpha1
kind: Middleware
metadata:
  name: rate-limit-middleware
  namespace: production
spec:
  rateLimit:
    average: 100
    burst: 50
---
apiVersion: traefik.containo.us/v1alpha1
kind: Middleware
metadata:
  name: auth-middleware
  namespace: production
spec:
  forwardAuth:
    address: http://auth-service:8080/validate
    authResponseHeaders:
      - X-User-ID
      - X-User-Role
```

Traefik의 `forwardAuth` 미들웨어를 활용하면 별도 인증 서비스를 통한 토큰 검증을 Ingress 레벨에서 처리할 수 있습니다. 각 애플리케이션이 인증 로직을 반복 구현할 필요가 없어집니다.

---

## 주의사항 및 트레이드오프

### NGINX Ingress의 Config Reload 문제

NGINX는 설정이 변경될 때마다 worker process를 reload합니다. 소규모 클러스터에서는 무시할 수 있지만, Ingress 리소스가 수백 개이고 빈번하게 변경되는 환경이라면 reload 폭풍(reload storm)이 발생해 순간적인 연결 지연을 유발할 수 있습니다.

**대응 방안:**
- `--sync-period` 값을 늘려 불필요한 sync를 줄입니다.
- annotation 변경을 최소화하고, ConfigMap 기반 전역 설정을 최대한 활용합니다.
- `lua-resty-*` 기반의 동적 업스트림 업데이트가 지원되는 버전을 사용합니다 (최신 버전에서 개선됨).

### 멀티 Ingress Controller 운영

하나의 클러스터에서 여러 Ingress Controller를 동시에 운영하는 경우 `IngressClass` 리소스로 명확히 구분해야 합니다.

```yaml
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: nginx-internal
  annotations:
    ingressclass.kubernetes.io/is-default-class: "false"
spec:
  controller: k8s.io/ingress-nginx
---
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: alb-external
spec:
  controller: ingress.k8s.aws/alb
  parameters:
    apiGroup: elbv2.k8s.aws
    kind: IngressClassParams
    name: alb-params
```

`ingressClassName`을 명시하지 않으면 default class가 모든 Ingress를 처리하려 하므로, 멀티 컨트롤러 환경에서는 반드시 각 Ingress 리소스에 `spec.ingressClassName`을 명시하세요.

### 보안 고려사항

- **TLS Termination**: Ingress에서 TLS를 종료한 후 내부 통신은 HTTP로 처리하는 경우, 클러스터 내부 네트워크 보안에 의존하게 됩니다. 엄격한 보안 요구사항이 있다면 end-to-end TLS(passthrough 또는 re-encrypt)를 고려하세요.
- **Annotation Injection**: 사용자가 Ingress 리소스를 직접 생성할 수 있는 환경(멀티 테넌트)이라면, 악의적인 annotation을 통한 nginx 설정 주입 공격에 주의해야 합니다. `allow-snippet-annotations` 옵션을 신중히 사용하세요.
- **Header 노출**: upstream 서버 버전 정보를 노출하는 `Server` 헤더는 반드시 제거하거나 변조합니다.

```yaml
# nginx ConfigMap에서 전역 설정
data:
  hide-headers: "Server,X-Powered-By"
  server-tokens: "false"
```

### Ingress Controller vs Gateway API

Kubernetes 1.24부터 **Gateway API**가 GA에 가까워지면서, 기존 Ingress 리소스의 한계(기능 빈약, Annotation 남용)를 해소하는 차세대 표준으로 자리잡고 있습니다. `HTTPRoute`, `GRPCRoute`, `TCPRoute` 등 역할별 리소스 분리와 네임스페이스 간 위임 기능이 특히 강력합니다.

현재 신규 프로젝트를 시작한다면 Gateway API의 성숙도와 사용하는 컨트롤러의 지원 여부를 함께 검토하는 것을 권장합니다.

---

## 정리

Ingress Controller 선택은 "어떤 것이 가장 좋은가"의 문제가 아니라 **워크로드 특성, 팀의 운영 역량, 클라우드 환경, 보안 요구사항**에 따른 트레이드오프의 문제입니다.

| 상황 | 추천 선택 |
|---|---|
| 빠른 구성, 단순 HTTP 라우팅 | NGINX Ingress Controller |
| 동적 설정 반영, 미들웨어 체이닝 | Traefik |
| AWS 환경, WAF/ACM 연동 필요 | AWS ALB Ingress Controller |
| 서비스 메시, mTLS, 고급 트래픽 제어 | Istio Gateway (+ VirtualService) |
| 멀티 테넌트, 역할 분리 | Kubernetes Gateway API |

중요한 것은 선택 이후의 운영 전략입니다. Ingress 리소스 변경이 프로덕션 트래픽에 즉시 영향을 미치므로, **GitOps 기반의 Ingress 관리**, **스테이징 환경에서의 사전 검증**, **트래픽 모니터링(Prometheus + Grafana 연동)** 을 함께 갖추는 것이 안정적인 운영의 핵심입니다.

Ingress는 클러스터의 "현관문"입니다. 현관문 설계가 흔들리면 그 뒤의 모든 서비스가 흔들립니다. 초기에 충분한 시간을 투자해 올바른 선택과 설정을 해두는 것이 장기적으로 훨씬 이득입니다.
