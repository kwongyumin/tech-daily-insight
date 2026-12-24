# TLS/SSL 인증서 원리와 HTTPS 설정 가이드 — 비용 최적화 관점

## 개요

TLS/SSL 인증서의 기본 개념과 HTTPS 설정 방법은 이미 많이 다뤘다. 인증서가 무엇인지, Let's Encrypt로 어떻게 발급하는지, Nginx에서 어떻게 설정하는지는 이제 구글 검색 한 번으로 해결되는 수준의 지식이다.

이번 글은 다른 각도로 접근한다. **"우리 팀은 TLS 인프라에 얼마를 쓰고 있는가, 그리고 그게 최적인가?"**

인증서 관련 비용은 단순히 인증서 구매 비용만이 아니다. 운영 오버헤드, 갱신 자동화 실패로 인한 장애 대응 비용, 과도한 TLS 오프로딩 구성으로 인한 인프라 비용, 와일드카드 vs 멀티도메인 선택의 비용 차이까지 복합적으로 얽혀 있다. 이 글에서는 그 각각의 요소를 분해해서 실질적인 최적화 포인트를 짚는다.

---

## 핵심 개념: TLS 비용의 구성 요소 분해

### 1. 인증서 비용 그 자체 — 생각보다 작은 비중

많은 팀이 인증서 종류 선택에 집착하지만, 실제 비용 구조에서 인증서 구매 비용의 비중은 작다. 더 큰 비용은 **운영 비용**이다.

| 인증서 유형 | 연간 비용(예시) | 적합한 상황 |
|------------|--------------|------------|
| DV (도메인 검증) | 무료~$100 | 대부분의 서비스 |
| OV (조직 검증) | $100~$400 | B2B, 금융 |
| EV (확장 검증) | $200~$800 | 레거시 규제 대응 |
| 와일드카드 DV | $80~$300 | 서브도메인 다수 |
| SAN (멀티도메인) | 도메인당 과금 | 도메인 종류가 적을 때 |

**실질적인 조언**: 대부분의 B2C 서비스에서 EV 인증서는 비용 대비 효과가 없다. 브라우저들이 EV 인증서의 초록색 주소창을 제거한 이후, UX 차별점이 사라졌다. EV 인증서에 연간 수십만 원을 쓰고 있다면 재검토 시점이다.

### 2. 갱신 자동화 — 운영 비용의 핵심

장애 비용 관점에서 가장 큰 리스크는 **인증서 만료로 인한 서비스 다운**이다. 인증서 만료는 예고된 장애인데도 반복적으로 발생한다. 그 이유는 대부분 자동화 부재 또는 자동화 모니터링 부재다.

```bash
# 인증서 만료일 확인 스크립트 (cron으로 주기적 실행)
#!/bin/bash

DOMAIN="example.com"
ALERT_DAYS=30
CERT_EXPIRY=$(echo | openssl s_client -servername $DOMAIN \
  -connect $DOMAIN:443 2>/dev/null | \
  openssl x509 -noout -enddate | cut -d= -f2)

EXPIRY_EPOCH=$(date -d "$CERT_EXPIRY" +%s)
NOW_EPOCH=$(date +%s)
DAYS_LEFT=$(( ($EXPIRY_EPOCH - $NOW_EPOCH) / 86400 ))

if [ $DAYS_LEFT -lt $ALERT_DAYS ]; then
  echo "WARNING: $DOMAIN 인증서 만료까지 ${DAYS_LEFT}일 남음" | \
    curl -X POST -H 'Content-type: application/json' \
    --data "{\"text\":\"인증서 경고: $DOMAIN - ${DAYS_LEFT}일 후 만료\"}" \
    $SLACK_WEBHOOK_URL
fi
```

이 스크립트를 cron에 등록하고 모니터링과 연동하는 것만으로 장애 대응 비용을 거의 제거할 수 있다.

### 3. 와일드카드 vs SAN vs 개별 인증서 — 도메인 수에 따른 분기점

```
도메인 수 < 5개     → 개별 DV (Let's Encrypt 무료)
도메인 수 5~20개   → SAN 인증서 or Let's Encrypt SAN
서브도메인 패턴    → 와일드카드 (*.example.com)
멀티 레벨 서브도메인 → 와일드카드 2개 or 개별 발급
```

**주의**: 와일드카드는 `*.example.com`만 커버하고 `*.api.example.com`은 별도다. 멀티레벨 서브도메인 구조를 많이 쓰는 멀티테넌트 서비스라면 와일드카드 비용이 예상보다 빠르게 올라간다.

---

## 실전 예제: 비용 최적화 패턴

### 패턴 1: Let's Encrypt + cert-manager (Kubernetes 환경)

Kubernetes 환경에서 cert-manager는 사실상 표준이다. 하지만 많은 팀이 ClusterIssuer를 도메인마다 중복 설정하거나, 불필요하게 많은 인증서 오브젝트를 생성해서 Let's Encrypt rate limit에 걸리는 실수를 한다.

```yaml
# 비효율적인 패턴: 서비스마다 개별 Certificate
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: api-cert
spec:
  secretName: api-tls
  dnsNames:
    - api.example.com
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: admin-cert
spec:
  secretName: admin-tls
  dnsNames:
    - admin.example.com
```

```yaml
# 최적화 패턴: SAN으로 통합
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: example-com-cert
  namespace: ingress-nginx
spec:
  secretName: example-com-tls
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  dnsNames:
    - example.com
    - api.example.com
    - admin.example.com
    - www.example.com
  renewBefore: 720h  # 30일 전 갱신 (기본 2/3 지점보다 여유있게)
```

이렇게 하면 인증서 오브젝트 수를 줄이고, Let's Encrypt의 도메인당 주간 50개 rate limit 내에서 안정적으로 운영할 수 있다.

### 패턴 2: TLS 오프로딩 위치 최적화

TLS 오프로딩을 어디서 하느냐에 따라 EC2/컴퓨팅 비용이 달라진다.

```
[클라이언트] → [ALB: TLS 종료] → [내부 HTTP] → [앱 서버]
                (ALB에서 오프로딩)

vs

[클라이언트] → [ALB: 패스스루] → [앱 서버: TLS 종료]
                               (앱 서버에서 오프로딩)
```

**ALB TLS 오프로딩의 비용 구조**:
- ALB는 LCU(Load Balancer Capacity Unit) 기반 과금
- TLS 연결 수가 많을수록 LCU 비용 증가
- 하지만 앱 서버 CPU 절감 효과로 EC2 비용 감소

트래픽이 충분히 크다면 (초당 수천 TLS handshake 이상) ALB 오프로딩이 비용 효율적이다. 트래픽이 작은 서비스에서는 Nginx에서 직접 오프로딩하고 ALB를 TCP 패스스루로 구성하면 LCU 비용을 아낄 수 있다.

### 패턴 3: TLS Session Resumption으로 핸드셰이크 비용 절감

TLS handshake는 CPU 집약적 연산이다. Session Resumption을 활성화하면 반복 접속 클라이언트의 핸드셰이크 비용을 크게 줄일 수 있다.

```nginx
# Nginx TLS 세션 최적화 설정
http {
    # 세션 캐시: 10MB = 약 40,000 세션
    ssl_session_cache   shared:SSL:10m;
    ssl_session_timeout 1d;
    
    # TLS 1.3 Session Ticket (Stateless resumption)
    ssl_session_tickets on;
    
    # TLS 1.3 우선 사용 (핸드셰이크 1-RTT, 0-RTT 지원)
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;
    
    # OCSP Stapling: 클라이언트가 별도로 OCSP 요청하는 비용 제거
    ssl_stapling on;
    ssl_stapling_verify on;
    resolver 8.8.8.8 8.8.4.4 valid=300s;
    resolver_timeout 5s;
}
```

OCSP Stapling은 흔히 간과되는 최적화다. 이를 활성화하지 않으면 클라이언트가 각각 CA의 OCSP 서버에 별도 요청을 보내는데, 이는 페이지 로드 지연(수십~수백ms)으로 직결되고 서버 측에서도 외부 의존성이 생긴다.

### 패턴 4: CDN을 통한 TLS 비용 위임

트래픽이 많은 서비스라면 CDN에 TLS 종료를 위임하는 것이 경제적일 수 있다.

```
Cloudflare Free/Pro 플랜:
- TLS 인증서: 무료 (Cloudflare가 발급 및 갱신)
- OCSP, Stapling: 자동 처리
- TLS 1.3, HTTP/3: 기본 활성화

비용 절감 포인트:
- 원본 서버의 TLS 처리 부하 제거
- 인증서 갱신 운영 오버헤드 제거
- DDoS 레이어에서의 TLS 조기 종료로 백엔드 보호
```

다만 CDN을 쓰면 원본 서버와 CDN 간 구간에서 mTLS(Mutual TLS)를 구성해야 보안이 완성된다는 점을 놓치지 않아야 한다.

---

## 주의사항 및 트레이드오프

### 트레이드오프 1: 인증서 통합 vs 격리

인증서를 하나의 SAN으로 통합하면 관리 비용은 줄지만, **하나의 인증서 만료나 침해가 모든 도메인에 영향**을 미친다. 보안 등급이 다른 도메인(예: 외부 서비스 도메인 vs 내부 관리자 도메인)은 인증서를 분리하는 것이 원칙이다.

### 트레이드오프 2: 무료 인증서(Let's Encrypt)의 숨겨진 비용

Let's Encrypt는 금전 비용은 없지만 운영 비용이 있다.

- **90일 유효기간**: 갱신 자동화가 반드시 필요 (실패 시 장애)
- **Rate Limit**: 도메인당 주 50개 제한. CI/CD에서 무분별하게 발급하면 금방 한도 도달
- **Wildcard는 DNS-01 challenge만 가능**: DNS API 연동 필요, 설정 복잡도 증가

```bash
# Let's Encrypt rate limit 확인 (crt.sh 활용)
curl -s "https://crt.sh/?q=%.example.com&output=json" | \
  jq '[.[] | select(.not_before > (now - 604800 | todate))] | length'
# 최근 7일간 발급된 인증서 수 확인
```

### 트레이드오프 3: 0-RTT의 보안 비용

TLS 1.3의 0-RTT(Early Data)는 초기 연결 지연을 줄이지만 **Replay Attack 위험**이 있다. GET 요청처럼 멱등성이 보장되는 요청에만 선택적으로 허용해야 한다.

```nginx
# Nginx에서 0-RTT 제어
ssl_early_data on;

# 0-RTT로 들어온 요청은 헤더로 구분
location / {
    # Early-Data 헤더가 있으면 멱등 요청만 허용
    if ($ssl_early_data) {
        # POST, DELETE 등 비멱등 메서드는 429로 거부
        limit_except GET HEAD { return 425; }
    }
}
```

### 트레이드오프 4: 인증서 Pinning의 운영 비용

모바일 앱에서 Certificate Pinning을 적용하면 보안이 강화되지만, 인증서 갱신 시마다 앱 배포가 필요하거나 Backup Pin 관리가 필요하다. 운영 비용 관점에서 Pinning의 유지 비용을 과소평가하는 경우가 많다.

```
Certificate Pinning 비용 계산:
- 인증서 갱신 주기: 1~2년
- 앱 강제 업데이트 배포 비용
- 갱신 실패 시 앱 전체 TLS 오류 발생 리스크
- SPKI Pin 방식으로 완화 가능하지만 설정 복잡도 증가
```

---

## 정리

TLS/SSL 인증서의 비용 최적화는 "더 싼 인증서를 고르는 것"이 아니라 **전체 운영 사이클에서 발생하는 비용을 구조적으로 줄이는 것**이다.

| 최적화 항목 | 절감 효과 | 복잡도 |
|------------|---------|--------|
| EV → DV 전환 | 인증서 비용 절감 | 낮음 |
| Let's Encrypt + 자동갱신 | 인증서 비용 제거 | 중간 |
| SAN으로 인증서 통합 | 관리 비용 절감 | 낮음 |
| OCSP Stapling 활성화 | 연결 지연 개선 | 낮음 |
| TLS Session Cache 최적화 | CPU 비용 절감 | 낮음 |
| CDN TLS 오프로딩 | 운영 비용 위임 | 중간 |
| 갱신 모니터링 자동화 | 장애 비용 제거 | 낮음 |

가장 ROI가 높은 작업부터 순서대로 접근하면 된다. 인증서 만료 모니터링 자동화와 OCSP Stapling 활성화는 하루 안에 적용 가능하고, 효과는 즉각적이다. 그 다음에 인증서 통합 전략과 TLS 오프로딩 위치를 재검토하는 것이 현실적인 순서다.

TLS 인프라는 "한 번 설정하면 끝"이 아니라 **지속적으로 비용 구조를 검토해야 하는 운영 대상**이라는 인식 전환이 출발점이다.
