# Spring Boot 예외 처리 전략과 ControllerAdvice 설계

## 개요

예외 처리는 단순히 오류를 감추는 작업이 아니다. 잘 설계된 예외 처리 전략은 클라이언트에게 명확한 피드백을 주고, 운영팀이 문제를 빠르게 진단할 수 있도록 도우며, 서비스 전체의 일관성을 유지하는 핵심 인프라 역할을 한다.

Spring Boot 프로젝트가 성장하면서 흔히 마주치는 문제가 있다. 각 컨트롤러마다 `try-catch`가 난무하고, 에러 응답 형식이 제각각이며, 비즈니스 예외와 시스템 예외가 뒤섞여 디버깅이 어려워지는 상황이다. 이 글에서는 `@ControllerAdvice`를 중심으로 체계적인 예외 처리 아키텍처를 설계하는 방법을 실전 코드와 함께 소개한다.

---

## 핵심 개념

### Spring의 예외 처리 흐름

Spring MVC의 예외 처리는 크게 세 단계로 이루어진다.

1. **컨트롤러 레벨**: `@ExceptionHandler`를 해당 컨트롤러 내부에 정의
2. **전역 레벨**: `@ControllerAdvice` 또는 `@RestControllerAdvice`로 애플리케이션 전역 처리
3. **서블릿 레벨**: `ErrorController` 구현으로 Spring MVC 레이어 밖의 예외 처리

대부분의 실무 케이스는 전역 레벨에서 처리하는 것이 유지보수에 유리하다.

### @ControllerAdvice vs @RestControllerAdvice

`@RestControllerAdvice`는 `@ControllerAdvice` + `@ResponseBody`의 조합이다. REST API 서버라면 `@RestControllerAdvice`를 사용하면 된다. MVC와 REST를 혼용하는 경우에는 `@ControllerAdvice`를 사용하고 필요한 메서드에만 `@ResponseBody`를 붙이는 방식도 가능하다.

### 예외 계층 설계 원칙

예외를 무작정 처리하기 전에 예외의 성격을 분류해야 한다.

| 분류 | 예시 | HTTP 상태 코드 |
|---|---|---|
| 비즈니스 예외 | 잔액 부족, 권한 없음 | 4xx |
| 입력값 검증 실패 | @Valid 위반 | 400 |
| 리소스 없음 | 존재하지 않는 ID 조회 | 404 |
| 외부 시스템 오류 | DB 타임아웃, 외부 API 오류 | 503 |
| 예상치 못한 오류 | NullPointerException 등 | 500 |

---

## 실전 예제

### 1. 공통 에러 응답 형식 정의

먼저 클라이언트에게 반환할 에러 응답 형식을 통일한다. 형식이 일관되어야 클라이언트 개발자가 예측 가능한 처리를 할 수 있다.

```java
@Getter
@Builder
public class ErrorResponse {
    private final String code;
    private final String message;
    private final int status;
    private final LocalDateTime timestamp;
    private final List<FieldError> errors;

    @Getter
    @Builder
    public static class FieldError {
        private final String field;
        private final String value;
        private final String reason;
    }

    public static ErrorResponse of(ErrorCode errorCode) {
        return ErrorResponse.builder()
                .code(errorCode.getCode())
                .message(errorCode.getMessage())
                .status(errorCode.getStatus())
                .timestamp(LocalDateTime.now())
                .errors(Collections.emptyList())
                .build();
    }

    public static ErrorResponse of(ErrorCode errorCode, List<FieldError> errors) {
        return ErrorResponse.builder()
                .code(errorCode.getCode())
                .message(errorCode.getMessage())
                .status(errorCode.getStatus())
                .timestamp(LocalDateTime.now())
                .errors(errors)
                .build();
    }
}
```

### 2. ErrorCode Enum으로 비즈니스 예외 관리

에러 코드를 Enum으로 중앙 관리하면 코드 중복을 줄이고 일관성을 유지할 수 있다.

```java
@Getter
@RequiredArgsConstructor
public enum ErrorCode {

    // Common
    INVALID_INPUT_VALUE(400, "C001", "Invalid Input Value"),
    RESOURCE_NOT_FOUND(404, "C002", "Resource Not Found"),
    INTERNAL_SERVER_ERROR(500, "C003", "Internal Server Error"),

    // Member
    MEMBER_NOT_FOUND(404, "M001", "Member Not Found"),
    EMAIL_DUPLICATION(409, "M002", "Email is Duplicated"),

    // Order
    ORDER_NOT_FOUND(404, "O001", "Order Not Found"),
    INSUFFICIENT_BALANCE(400, "O002", "Insufficient Balance"),
    ORDER_ALREADY_CANCELLED(400, "O003", "Order Already Cancelled");

    private final int status;
    private final String code;
    private final String message;
}
```

### 3. 비즈니스 예외 기반 클래스 설계

```java
@Getter
public class BusinessException extends RuntimeException {

    private final ErrorCode errorCode;

    public BusinessException(ErrorCode errorCode) {
        super(errorCode.getMessage());
        this.errorCode = errorCode;
    }

    public BusinessException(ErrorCode errorCode, String message) {
        super(message);
        this.errorCode = errorCode;
    }
}

// 구체적인 예외 클래스들
public class EntityNotFoundException extends BusinessException {
    public EntityNotFoundException(ErrorCode errorCode) {
        super(errorCode);
    }
}

public class MemberNotFoundException extends EntityNotFoundException {
    public MemberNotFoundException() {
        super(ErrorCode.MEMBER_NOT_FOUND);
    }
}

public class InsufficientBalanceException extends BusinessException {
    public InsufficientBalanceException() {
        super(ErrorCode.INSUFFICIENT_BALANCE);
    }
}
```

### 4. GlobalExceptionHandler 구현

```java
@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    /**
     * 비즈니스 예외 처리
     */
    @ExceptionHandler(BusinessException.class)
    protected ResponseEntity<ErrorResponse> handleBusinessException(BusinessException e) {
        log.warn("BusinessException: {}", e.getMessage());
        final ErrorCode errorCode = e.getErrorCode();
        return ResponseEntity
                .status(errorCode.getStatus())
                .body(ErrorResponse.of(errorCode));
    }

    /**
     * @Valid, @Validated 검증 실패 처리
     */
    @ExceptionHandler(MethodArgumentNotValidException.class)
    protected ResponseEntity<ErrorResponse> handleMethodArgumentNotValidException(
            MethodArgumentNotValidException e) {
        log.warn("MethodArgumentNotValidException: {}", e.getMessage());

        List<ErrorResponse.FieldError> fieldErrors = e.getBindingResult()
                .getFieldErrors()
                .stream()
                .map(fe -> ErrorResponse.FieldError.builder()
                        .field(fe.getField())
                        .value(String.valueOf(fe.getRejectedValue()))
                        .reason(fe.getDefaultMessage())
                        .build())
                .collect(Collectors.toList());

        return ResponseEntity
                .status(HttpStatus.BAD_REQUEST)
                .body(ErrorResponse.of(ErrorCode.INVALID_INPUT_VALUE, fieldErrors));
    }

    /**
     * @RequestParam, @PathVariable 타입 불일치 처리
     */
    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    protected ResponseEntity<ErrorResponse> handleMethodArgumentTypeMismatchException(
            MethodArgumentTypeMismatchException e) {
        log.warn("MethodArgumentTypeMismatchException: {}", e.getMessage());
        return ResponseEntity
                .status(HttpStatus.BAD_REQUEST)
                .body(ErrorResponse.of(ErrorCode.INVALID_INPUT_VALUE));
    }

    /**
     * 지원하지 않는 HTTP Method 요청
     */
    @ExceptionHandler(HttpRequestMethodNotSupportedException.class)
    protected ResponseEntity<ErrorResponse> handleHttpRequestMethodNotSupportedException(
            HttpRequestMethodNotSupportedException e) {
        log.warn("HttpRequestMethodNotSupportedException: {}", e.getMessage());
        return ResponseEntity
                .status(HttpStatus.METHOD_NOT_ALLOWED)
                .body(ErrorResponse.of(ErrorCode.INTERNAL_SERVER_ERROR));
    }

    /**
     * 예상치 못한 모든 예외 처리 (최후 방어선)
     */
    @ExceptionHandler(Exception.class)
    protected ResponseEntity<ErrorResponse> handleException(Exception e) {
        log.error("Unexpected Exception: ", e);
        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ErrorResponse.of(ErrorCode.INTERNAL_SERVER_ERROR));
    }
}
```

### 5. 서비스 레이어에서의 사용 예시

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class OrderService {

    private final OrderRepository orderRepository;
    private final MemberRepository memberRepository;

    @Transactional
    public OrderResponse createOrder(Long memberId, OrderCreateRequest request) {
        Member member = memberRepository.findById(memberId)
                .orElseThrow(MemberNotFoundException::new);

        if (member.getBalance() < request.getAmount()) {
            throw new InsufficientBalanceException();
        }

        Order order = Order.create(member, request);
        return OrderResponse.from(orderRepository.save(order));
    }

    public OrderResponse getOrder(Long orderId) {
        return orderRepository.findById(orderId)
                .map(OrderResponse::from)
                .orElseThrow(() -> new EntityNotFoundException(ErrorCode.ORDER_NOT_FOUND));
    }
}
```

---

## 주의사항 및 트레이드오프

### 예외를 너무 세분화하지 않기

예외 클래스를 과도하게 세분화하면 유지보수가 오히려 복잡해진다. `MemberNotFoundException`, `OrderNotFoundException`처럼 도메인별로 분리하는 것은 합리적이지만, `MemberFindByEmailNotFoundException`처럼 쿼리 단위로 쪼개기 시작하면 관리 비용이 급증한다. 적절한 추상화 레벨을 유지하는 것이 중요하다.

### 예외 로깅 수준을 구분하기

모든 예외를 `log.error()`로 처리하면 실제 심각한 오류가 로그에 묻힌다. 비즈니스 예외(4xx)는 `log.warn()`, 예상치 못한 시스템 예외(5xx)는 `log.error()`로 구분하자. 모니터링 도구와 연동할 때 알림 임계값 설정에도 영향을 미친다.

### 보안 정보 노출 주의

에러 메시지에 스택 트레이스, DB 쿼리, 내부 경로 등 민감한 정보가 포함되지 않도록 주의해야 한다. 클라이언트에게는 `ErrorCode`에 정의된 추상화된 메시지만 전달하고, 상세 정보는 서버 로그에만 남기는 것이 원칙이다.

### @ControllerAdvice 범위 제한

`@RestControllerAdvice(basePackages = "com.example.api")`처럼 범위를 명시적으로 지정하면, 의도하지 않은 컴포넌트까지 영향을 미치는 것을 방지할 수 있다. 특히 Admin API와 Public API의 에러 형식이 다를 경우 별도 Advice 클래스를 두고 범위를 분리하는 것도 고려해볼 만하다.

### 트랜잭션과 예외 처리의 관계

`@Transactional`이 적용된 서비스 메서드에서 예외를 던질 때 주의가 필요하다. Spring의 기본 설정에서는 `RuntimeException`과 `Error`에서만 트랜잭션이 롤백된다. `CheckedException`을 던지거나, 내부에서 잡아 다시 던지는 경우 의도한 대로 롤백이 되지 않는 버그가 생길 수 있다. `@Transactional(rollbackFor = Exception.class)` 설정을 명시적으로 고려하자.

### 필터/인터셉터 레이어 예외

`@ControllerAdvice`는 DispatcherServlet 이후의 예외만 처리한다. JWT 인증 필터처럼 서블릿 필터 레이어에서 발생하는 예외는 `@ControllerAdvice`가 잡지 못한다. 이 경우 `AuthenticationEntryPoint`, `AccessDeniedHandler` 구현이나 `HandlerExceptionResolver`를 직접 호출하는 방식으로 별도 처리가 필요하다.

```java
// Spring Security 예외를 @ControllerAdvice로 위임하는 예시
@Component
@RequiredArgsConstructor
public class CustomAuthenticationEntryPoint implements AuthenticationEntryPoint {

    private final HandlerExceptionResolver handlerExceptionResolver;

    @Override
    public void commence(HttpServletRequest request, HttpServletResponse response,
                         AuthenticationException authException) {
        handlerExceptionResolver.resolveException(request, response, null, authException);
    }
}
```

---

## 정리

체계적인 예외 처리 전략은 코드 품질과 운영 효율성 모두에 직결된다. 핵심을 정리하면 다음과 같다.

- **공통 에러 응답 형식**을 먼저 정의하고, 모든 예외가 이 형식을 따르도록 강제한다.
- **ErrorCode Enum**으로 비즈니스 에러를 중앙에서 관리하여 중복을 제거한다.
- **예외 계층 구조**를 도메인 단위로 적절히 설계하고, 과도한 세분화는 피한다.
- **로깅 수준**을 예외 성격에 맞게 구분하여 운영 가시성을 확보한다.
- **보안**, **트랜잭션 롤백**, **필터 레이어** 같은 예외 처리의 경계 조건을 반드시 검토한다.

예외 처리는 한 번 설계하면 프로젝트 전체에 영향을 미치는 아키텍처 결정이다. 초기에 시간을 투자해 견고한 기반을 만들어두면, 이후 기능 개발 속도와 운영 안정성 모두에서 복리로 돌아온다.
