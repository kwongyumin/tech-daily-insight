# DynamoDB 설계 원칙과 Single-Table Design — 실전 마이그레이션 사례

## 개요

DynamoDB의 Single-Table Design(STD)은 개념만 보면 단순해 보인다. 모든 엔티티를 하나의 테이블에 넣고, PK/SK 조합으로 접근 패턴을 제어한다. 그런데 막상 실제 RDB 기반 서비스를 STD로 마이그레이션하다 보면 "어디서부터 잘못된 걸까?"라는 생각이 드는 순간이 반드시 온다.

이 글은 DynamoDB의 기본 개념을 이미 알고 있는 개발자를 대상으로, **RDB(MySQL/PostgreSQL) 기반 서비스를 DynamoDB Single-Table Design으로 전환하는 과정**에서 실제로 직면하는 문제들과 의사결정 기준을 다룬다. 개념 소개는 최소화하고, 마이그레이션 과정에서 나타나는 구조적 충돌과 해결 패턴에 집중한다.

---

## 핵심 개념: 왜 마이그레이션이 어려운가

RDB 설계자는 데이터를 **정규화 중심**으로 모델링한다. 엔티티를 분리하고 JOIN으로 조합하는 방식에 익숙하다. 반면 DynamoDB는 **접근 패턴 중심** 설계다. 먼저 "어떤 쿼리를 어떤 순서로 실행할 것인가"를 정의한 뒤, 거기에 맞춰 데이터 구조를 결정한다.

이 패러다임의 충돌이 마이그레이션의 핵심 난점이다.

| 관점 | RDB | DynamoDB STD |
|---|---|---|
| 설계 출발점 | 엔티티 정규화 | 접근 패턴 정의 |
| 관계 표현 | FK + JOIN | PK/SK 패턴 중복 저장 |
| 쿼리 유연성 | 높음 (임의 쿼리) | 낮음 (사전 정의된 패턴만) |
| 운영 비용 모델 | 인스턴스 기반 | 요청 기반 (RCU/WCU) |
| 스키마 변경 | DDL | 무스키마이지만 애플리케이션 레벨 관리 |

마이그레이션에서 가장 많이 실패하는 지점은 **"일단 DynamoDB로 옮기고 나서 쿼리 패턴을 맞추겠다"** 는 접근이다. STD는 반드시 쿼리 패턴이 먼저다.

---

## 실전 예제: 커머스 도메인 마이그레이션

### 기존 RDB 구조

전형적인 커머스 서비스의 주문 도메인을 예로 들어보자.

```sql
-- RDB 테이블 구조 (MySQL)
CREATE TABLE users (
    user_id     VARCHAR(36) PRIMARY KEY,
    email       VARCHAR(255),
    created_at  DATETIME
);

CREATE TABLE orders (
    order_id    VARCHAR(36) PRIMARY KEY,
    user_id     VARCHAR(36),
    status      VARCHAR(50),
    total_amount DECIMAL(10,2),
    ordered_at  DATETIME,
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);

CREATE TABLE order_items (
    item_id     VARCHAR(36) PRIMARY KEY,
    order_id    VARCHAR(36),
    product_id  VARCHAR(36),
    quantity    INT,
    price       DECIMAL(10,2),
    FOREIGN KEY (order_id) REFERENCES orders(order_id)
);
```

여기서 자주 실행되는 접근 패턴을 먼저 목록화해야 한다.

```
AP1: 특정 사용자의 최근 주문 목록 조회 (페이지네이션)
AP2: 주문 상세 + 주문 아이템 한 번에 조회
AP3: 특정 상태(PENDING, SHIPPED 등)인 주문 전체 조회
AP4: 사용자의 특정 기간 내 주문 합계 계산
```

### Single-Table 키 설계

접근 패턴을 기반으로 PK/SK 패턴을 설계한다.

```
PK           SK                  Entity Type
USER#u001    META                User
USER#u001    ORDER#2024-01-15#o001  Order (AP1: 사용자별 최신 주문)
ORDER#o001   META                Order 상세
ORDER#o001   ITEM#i001           OrderItem (AP2: 주문+아이템 한번에)
STATUS#PENDING  ORDER#2024-01-15#o001  (AP3: 상태별 주문)
```

> **포인트**: `ordered_at`을 SK에 ISO 8601 형식으로 넣으면 `begins_with` 또는 `between`으로 날짜 범위 쿼리가 가능하다. DynamoDB SK는 문자열 사전순 정렬을 활용하는 것이 핵심이다.

### Java/Spring 구현 예제

```java
// DynamoDB SDK v2 + Spring Boot
@Service
public class OrderRepository {

    private final DynamoDbTable<Map<String, AttributeValue>> table;
    private static final String TABLE_NAME = "MainTable";

    // AP1: 사용자별 최근 주문 목록 (최신순 20개)
    public List<OrderSummary> findRecentOrdersByUser(String userId, int limit) {
        QueryRequest request = QueryRequest.builder()
            .tableName(TABLE_NAME)
            .keyConditionExpression("PK = :pk AND begins_with(SK, :skPrefix)")
            .expressionAttributeValues(Map.of(
                ":pk", AttributeValue.fromS("USER#" + userId),
                ":skPrefix", AttributeValue.fromS("ORDER#")
            ))
            .scanIndexForward(false) // 최신순 (내림차순)
            .limit(limit)
            .build();

        return dynamoDbClient.query(request)
            .items()
            .stream()
            .map(this::toOrderSummary)
            .collect(Collectors.toList());
    }

    // AP2: 주문 상세 + 아이템 일괄 조회 (Query 1번으로 해결)
    public OrderDetail findOrderWithItems(String orderId) {
        QueryRequest request = QueryRequest.builder()
            .tableName(TABLE_NAME)
            .keyConditionExpression("PK = :pk")
            .expressionAttributeValues(Map.of(
                ":pk", AttributeValue.fromS("ORDER#" + orderId)
            ))
            .build();

        List<Map<String, AttributeValue>> items = dynamoDbClient.query(request).items();
        
        // SK가 "META"인 것은 Order, "ITEM#"으로 시작하는 것은 OrderItem
        Map<String, AttributeValue> orderMeta = items.stream()
            .filter(i -> "META".equals(i.get("SK").s()))
            .findFirst()
            .orElseThrow(() -> new OrderNotFoundException(orderId));

        List<Map<String, AttributeValue>> orderItems = items.stream()
            .filter(i -> i.get("SK").s().startsWith("ITEM#"))
            .collect(Collectors.toList());

        return OrderDetail.of(toOrder(orderMeta), toOrderItems(orderItems));
    }
}
```

### GSI 설계: AP3 상태별 주문 조회

AP3처럼 특정 속성을 기준으로 전체 조회가 필요한 패턴은 GSI(Global Secondary Index)로 처리한다.

```java
// GSI: GSI1PK = STATUS#PENDING, GSI1SK = ORDER#2024-01-15#o001
// 메인 테이블에 GSI 키 속성을 함께 저장

private Map<String, AttributeValue> buildOrderItem(Order order) {
    Map<String, AttributeValue> item = new HashMap<>();
    
    // 메인 키
    item.put("PK", AttributeValue.fromS("ORDER#" + order.getOrderId()));
    item.put("SK", AttributeValue.fromS("META"));
    
    // GSI1 키 (상태별 조회용)
    item.put("GSI1PK", AttributeValue.fromS("STATUS#" + order.getStatus()));
    item.put("GSI1SK", AttributeValue.fromS(
        "ORDER#" + order.getOrderedAt().format(DateTimeFormatter.ISO_DATE) 
        + "#" + order.getOrderId()
    ));
    
    // 데이터 속성
    item.put("totalAmount", AttributeValue.fromN(order.getTotalAmount().toString()));
    item.put("userId", AttributeValue.fromS(order.getUserId()));
    item.put("entityType", AttributeValue.fromS("ORDER"));
    
    return item;
}
```

---

## 마이그레이션 전략: 듀얼-라이트 패턴

기존 서비스를 한 번에 전환하는 것은 매우 위험하다. 현실적인 전환 전략은 **듀얼-라이트(Dual-Write)**다.

```
Phase 1: RDB Primary + DynamoDB Shadow Write
         → 쓰기는 RDB + DynamoDB 동시 수행, 읽기는 RDB만

Phase 2: RDB Primary + DynamoDB Validation
         → 읽기를 RDB와 DynamoDB 양쪽에서 하고 결과 비교 (카나리)

Phase 3: DynamoDB Primary + RDB Fallback
         → 읽기는 DynamoDB, 실패 시 RDB 폴백

Phase 4: DynamoDB Only
         → RDB 제거
```

```java
// Phase 2: 카나리 검증 예시
@Service
public class OrderServiceCanary {

    public OrderDetail getOrderDetail(String orderId) {
        OrderDetail rdbResult = rdbOrderRepository.findOrderWithItems(orderId);
        
        // 10%의 트래픽에서만 DynamoDB 결과와 비교
        if (shouldValidate()) {
            try {
                OrderDetail dynamoResult = dynamoOrderRepository.findOrderWithItems(orderId);
                if (!rdbResult.equals(dynamoResult)) {
                    log.warn("Data mismatch for orderId={}, rdb={}, dynamo={}",
                        orderId, rdbResult, dynamoResult);
                    mismatchCounter.increment(); // Micrometer 메트릭
                }
            } catch (Exception e) {
                log.error("DynamoDB validation failed for orderId={}", orderId, e);
            }
        }
        
        return rdbResult; // Phase 2에서는 항상 RDB 결과 반환
    }
    
    private boolean shouldValidate() {
        return ThreadLocalRandom.current().nextInt(100) < 10;
    }
}
```

---

## 주의사항 및 트레이드오프

### 1. 핫 파티션 문제

STD로 전환 후 가장 먼저 만나는 운영 이슈다. 단일 PK에 트래픽이 집중되면 해당 파티션이 WCU/RCU 한도에 걸린다.

**증상**: `ProvisionedThroughputExceededException` 또는 On-Demand에서 급격한 비용 증가

**대응 패턴**: Write Sharding

```java
// 핫 파티션 방지를 위한 샤딩
private String buildShardedPK(String status, int shardCount) {
    int shard = ThreadLocalRandom.current().nextInt(shardCount);
    return "STATUS#" + status + "#SHARD#" + shard;
    // 읽기 시에는 모든 샤드에 fan-out query 필요
}
```

단, Write Sharding을 쓰면 읽기 시 여러 파티션에 쿼리를 분산해야 하므로 읽기 비용과 복잡도가 증가한다. **쓰기 성능 vs 읽기 복잡도**의 트레이드오프를 명확히 인식해야 한다.

### 2. 트랜잭션 한계

DynamoDB의 `TransactWriteItems`는 최대 100개 아이템, 단일 리전으로 제한된다. RDB의 복잡한 트랜잭션 로직을 그대로 옮기는 것은 불가능한 경우가 많다.

**실용적 접근**: 애플리케이션 레벨 보상 트랜잭션(Saga 패턴)으로 대체하거나, 트랜잭션이 반드시 필요한 도메인은 RDB를 유지하고 DynamoDB와 혼용하는 **Polyglot Persistence** 전략을 택한다.

### 3. 접근 패턴 변경 비용

STD의 가장 큰 단점은 **나중에 접근 패턴이 바뀌면 데이터 재설계와 마이그레이션이 필요하다**는 점이다. 비즈니스 요구사항이 빠르게 변하는 초기 단계 서비스에서는 STD가 오히려 발목을 잡을 수 있다.

**의사결정 기준**:
- 접근 패턴이 안정화된 도메인 → STD 적합
- 아직 탐색 중인 도메인, 복잡한 임시 쿼리가 필요한 도메인 → RDB 유지 또는 Aurora Serverless 고려

### 4. GSI 과다 설계 경고

"접근 패턴마다 GSI"라는 사고방식은 비용 폭탄으로 이어진다. GSI는 메인 테이블의 WCU/RCU를 그대로 복제해서 소비한다. GSI 5개면 쓰기 비용이 사실상 6배다.

**실용 원칙**: GSI는 최대 3~4개를 목표로 하고, 하나의 GSI가 여러 접근 패턴을 커버하도록 오버로딩(Overloading) 기법을 적극 활용한다.

---

## 정리

DynamoDB STD 마이그레이션의 성패는 기술보다 **설계 프로세스의 순서**에 달려 있다.

1. **접근 패턴 목록화 먼저** — 쿼리가 정해지지 않은 상태에서 테이블 설계를 시작하지 말 것
2. **듀얼-라이트로 점진적 전환** — 데이터 정합성 검증 없이 한 번에 전환하면 반드시 사고가 난다
3. **트레이드오프를 명시화** — 핫 파티션, 트랜잭션 한계, GSI 비용은 사전에 팀과 공유해야 한다
4. **모든 도메인에 STD를 적용하려 하지 말 것** — Polyglot Persistence가 현실적으로 더 나은 선택인 경우가 많다

RDB에서 DynamoDB로의 전환은 단순한 기술 교체가 아니라 **데이터 모델링 패러다임의 전환**이다. 그 차이를 팀 전체가 내재화하는 것이 마이그레이션 성공의 전제 조건이다.
