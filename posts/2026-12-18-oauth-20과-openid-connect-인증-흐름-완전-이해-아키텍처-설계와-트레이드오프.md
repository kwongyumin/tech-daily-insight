# OAuth 2.0과 OpenID Connect 인증 흐름 완전 이해 — 아키텍처 설계와 트레이드오프

## 개요

OAuth 2.0과 OpenID Connect(OIDC)의 기본 흐름은 이미 수많은 글에서 설명되어 있다. Authorization Code Grant, PKCE, ID Token의 구조... 이런 내용은 공식 문서나 입문 자료로도 충분하다.

이 글에서는 **실제 서비스를 설계할 때 마주치는 아키텍처 수준의 결정들**에 집중한다. "어떤 흐름을 선택할 것인가"가 아니라, "왜 그 선택이 특정 시스템에서 비용과 복잡도의 트레이드오프를 만들어내는가"를 다룬다.

구체적으로는 다음 질문들을 풀어낸다.

- Authorization Server를 직접 구축할 것인가, 위임할 것인가?
- 토큰 저장 전략에서 무엇을 희생해야 하는가?
- 마이크로서비스 환경에서 인증 흐름은 어떻게 달라져야 하는가?
- Refresh Token 전략이 세션 길이와 보안 사이의 긴장을 어떻게 만드는가?

---

## 핵심 개념: 아키텍처 관점에서 다시 보는 토큰 모델

### Opaque Token vs. JWT — 단순한 포맷 선택이 아니다

대부분의 팀이 JWT를 선택한다. 자가 검증(self-contained)이 가능하고, 네트워크 왕복 없이 클레임을 읽을 수 있다는 이유다. 그러나 이 선택에는 **즉각적인 토큰 무효화 불가능**이라는 구조적 한계가 따른다.

| 기준 | Opaque Token | JWT |
|---|---|---|
| 검증 방식 | Introspection 엔드포인트 호출 | 서명 검증 (로컬) |
| 무효화 속도 | 즉각 | 만료까지 유효 |
| 인프라 의존성 | Authorization Server 가용성 필요 | 독립적 |
| 토큰 크기 | 작음 (~30 bytes) | 큼 (~500 bytes+) |
| 적합한 시나리오 | 보안 민감, 중앙집중식 | 고성능, 분산 |

JWT를 선택한다면 **단기 Access Token + Refresh Token 순환**이 사실상 필수다. Access Token의 만료 시간을 짧게 가져가는 것(5~15분)이 무효화 불가능성을 완화하는 유일한 현실적 방법이기 때문이다. 반면 Opaque Token은 모든 API 요청마다 Introspection 엔드포인트를 호출해야 하므로, Authorization Server가 단일 장애점이 된다.

---

## Authorization Server 아키텍처 선택

### 직접 구축 vs. 위임(SaaS)

이 결정은 단순히 "빌 것인가, 살 것인가"의 문제가 아니다. **데이터 주권, 커스터마이징 범위, 운영 부담**의 세 축에서 판단해야 한다.

**직접 구축 (Keycloak, Spring Authorization Server 등)**
- 사용자 데이터가 외부로 나가지 않는다
- MFA, 소셜 로그인, 커스텀 클레임 주입 등을 완전 제어할 수 있다
- 하지만 고가용성, 보안 패치, 토큰 저장소 관리를 모두 직접 책임진다

**위임 (Auth0, Okta, AWS Cognito 등)**
- 운영 부담이 극적으로 줄어든다
- 그러나 클레임 커스터마이징, 토큰 발급 로직 변경에 한계가 있다
- 월 활성 사용자(MAU) 기반 과금이 트래픽 증가와 함께 비용을 예측하기 어렵게 만든다

> **실전 판단 기준**: 초기 단계에서는 위임이 합리적이다. 그러나 사용자 수가 수십만을 넘거나, 엔터프라이즈 고객에게 싱글 테넌시(single-tenancy)를 요구받는 시점이 오면 직접 구축으로의 마이그레이션 비용이 급격히 올라간다. 이 전환점을 미리 설계에 반영해야 한다.

---

## 실전 예제: 마이크로서비스 환경의 토큰 전파 전략

마이크로서비스 환경에서 가장 흔히 발생하는 설계 실수는 **각 서비스가 독립적으로 토큰을 검증하려다 생기는 불일치**다.

### 패턴 1: API Gateway 중앙 검증

```
Client → [API Gateway: 토큰 검증] → Service A
                                   → Service B
                                   → Service C
```

Gateway에서 JWT 서명을 검증하고, 하위 서비스에는 검증된 클레임을 헤더로 전달한다. 하위 서비스는 토큰을 다시 검증하지 않는다.

```java
// Spring Cloud Gateway 필터 예시
@Component
public class JwtAuthenticationFilter implements GlobalFilter {

    private final JwtDecoder jwtDecoder;

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String token = extractBearerToken(exchange.getRequest());
        if (token == null) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }

        try {
            Jwt jwt = jwtDecoder.decode(token);
            // 하위 서비스에 클레임 전달 (내부 네트워크에서만 신뢰)
            ServerHttpRequest mutatedRequest = exchange.getRequest().mutate()
                .header("X-User-Id", jwt.getSubject())
                .header("X-User-Roles", String.join(",", jwt.getClaimAsStringList("roles")))
                .header("X-Tenant-Id", jwt.getClaimAsString("tenant_id"))
                .build();

            return chain.filter(exchange.mutate().request(mutatedRequest).build());
        } catch (JwtException e) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }
    }
}
```

**트레이드오프**: Gateway가 단일 장애점이 된다. 하지만 토큰 검증 로직의 일관성이 보장되고, 하위 서비스의 복잡도가 줄어든다. 내부 헤더 위변조를 막으려면 반드시 서비스 간 mTLS나 네트워크 정책을 함께 적용해야 한다.

### 패턴 2: 서비스 간 토큰 위임 (Token Exchange)

서비스 A가 서비스 B를 호출할 때, 사용자의 원본 토큰을 그대로 전달하는 방식은 위험하다. **서비스 B가 필요 이상의 권한을 가진 토큰을 받는다는 문제**가 있다. OAuth 2.0 Token Exchange(RFC 8693)는 이를 해결한다.

```java
// Token Exchange를 이용한 다운스코프 토큰 획득
public String exchangeTokenForService(String subjectToken, String targetAudience) {
    MultiValueMap<String, String> params = new LinkedMultiValueMap<>();
    params.add("grant_type", "urn:ietf:params:oauth:grant-type:token-exchange");
    params.add("subject_token", subjectToken);
    params.add("subject_token_type", "urn:ietf:params:oauth:token-type:access_token");
    params.add("audience", targetAudience);
    params.add("scope", "service:read"); // 최소 권한 원칙

    return webClient.post()
        .uri(tokenEndpoint)
        .contentType(MediaType.APPLICATION_FORM_URLENCODED)
        .body(BodyInserters.fromFormData(params))
        .retrieve()
        .bodyToMono(TokenResponse.class)
        .map(TokenResponse::getAccessToken)
        .block();
}
```

이 패턴은 복잡도를 올리지만, **각 서비스가 필요한 범위의 권한만 갖는 토큰을 사용**하게 되어 침해 사고 시 lateral movement를 차단하는 효과가 있다.

---

## Refresh Token 전략과 세션 아키텍처

Refresh Token 설계는 **보안과 사용자 경험 사이의 긴장**을 가장 직접적으로 보여주는 영역이다.

### Refresh Token Rotation

매번 Refresh Token을 사용할 때마다 새 토큰으로 교체하는 방식이다. 탈취된 토큰이 사용되면 기존 사용자의 토큰이 무효화되어 세션이 끊기고, 이를 통해 침해를 감지할 수 있다.

```
1회 사용: RT_v1 → AT_new + RT_v2 (RT_v1 무효화)
탈취 시도: RT_v1 재사용 → 오류 감지 → 전체 세션 무효화 (보안 알림)
```

**문제**: 모바일 환경에서 네트워크 불안정으로 인해 토큰 갱신 응답을 받지 못한 경우, 클라이언트는 구 토큰을 재사용한다. 이때 서버는 이를 탈취 시도로 판단하고 세션을 강제 종료한다. 이를 완화하기 위해 **Reuse Detection Grace Period**를 짧게 설정하거나, 클라이언트 측 멱등성 처리를 구현해야 한다.

### Family 기반 토큰 관리

```java
// Refresh Token 패밀리 개념 구현
@Service
public class RefreshTokenService {

    public TokenPair rotateRefreshToken(String incomingRefreshToken) {
        RefreshToken stored = repository.findByToken(incomingRefreshToken)
            .orElseThrow(() -> new InvalidTokenException("Token not found"));

        // 이미 사용된 토큰으로 재시도: 패밀리 전체 무효화
        if (stored.isUsed()) {
            repository.invalidateFamily(stored.getFamilyId());
            securityEventPublisher.publish(new TokenReuseDetectedEvent(stored.getUserId()));
            throw new SecurityException("Refresh token reuse detected - all sessions invalidated");
        }

        stored.markAsUsed();
        repository.save(stored);

        RefreshToken newToken = RefreshToken.builder()
            .token(generateSecureToken())
            .familyId(stored.getFamilyId()) // 같은 패밀리 유지
            .userId(stored.getUserId())
            .expiresAt(Instant.now().plus(Duration.ofDays(30)))
            .build();

        repository.save(newToken);
        return new TokenPair(generateAccessToken(stored.getUserId()), newToken.getToken());
    }
}
```

---

## 주의사항 및 트레이드오프

### 1. OIDC Discovery와 JWKS 캐싱

OIDC Provider의 `/.well-known/openid-configuration`과 JWKS 엔드포인트를 매 요청마다 호출하는 실수가 종종 발생한다. 이는 Authorization Server에 불필요한 부하를 주고 레이턴시를 증가시킨다.

**권장**: JWKS는 키 ID(`kid`)가 변경될 때만 재조회하도록 로컬 캐시를 사용하되, TTL을 너무 길게 잡으면 키 로테이션 대응이 늦어진다. 24시간 TTL + 미지의 `kid` 감지 시 즉시 갱신이 현실적인 균형점이다.

### 2. 클레임 팽창(Claim Inflation) 문제

JWT에 너무 많은 클레임을 넣으면 토큰 크기가 커지고, 모든 요청 헤더에 포함되는 비용이 증가한다. 더 중요한 것은 **클레임이 많을수록 토큰 발급 시점의 상태를 반영하므로, 만료 전까지 클레임 변경이 적용되지 않는다**는 점이다.

권한 모델이 복잡한 경우에는 JWT에 최소한의 클레임만 포함하고, 세밀한 권한 정보는 요청 시점에 권한 서비스에서 별도 조회하는 하이브리드 모델이 적합하다.

### 3. PKCE는 선택이 아닌 필수

Public Client(SPA, 모바일 앱)에서 PKCE 없이 Authorization Code를 사용하는 것은 2024년 기준으로 사실상 취약점으로 간주된다. `code_challenge_method=S256`을 강제하고, Authorization Server에서 PKCE 없는 요청을 거부하도록 설정해야 한다.

---

## 정리

OAuth 2.0과 OIDC는 스펙 자체보다 **운영 환경에서의 아키텍처 결정**이 훨씬 어렵다. 핵심 트레이드오프를 요약하면:

| 결정 | 보안 우선 | 성능/UX 우선 |
|---|---|---|
| 토큰 타입 | Opaque + Introspection | JWT + 단기 만료 |
| Authorization Server | 자체 구축 | 관리형 서비스 |
| 토큰 검증 위치 | 각 서비스 독립 | Gateway 중앙화 |
| Refresh Token | Rotation + Family | Long-lived 단순 |
| 서비스 간 전파 | Token Exchange | 원본 토큰 전달 |

어떤 선택도 "절대적으로 옳은" 답이 없다. 중요한 것은 **선택의 이유와 그 비용을 팀이 명확히 이해하고 있는가**다. 보안 사고는 대부분 기술적 무지보다 "이 정도는 괜찮겠지"라는 묵시적 가정에서 발생한다. 인증 아키텍처 설계 단계에서 이 트레이드오프를 명시적으로 문서화하는 것이 가장 중요한 첫 걸음이다.
