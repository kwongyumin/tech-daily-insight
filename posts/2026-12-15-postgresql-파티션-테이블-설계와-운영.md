# PostgreSQL 파티션 테이블 설계와 운영

## 개요

테이블이 수억 건을 넘어서면 단순한 인덱스 튜닝이나 쿼리 최적화만으로는 한계에 부딪힌다. 풀 테이블 스캔은 말할 것도 없고, VACUUM과 ANALYZE조차 부담스러워지며, 오래된 데이터를 삭제하는 `DELETE` 하나가 수 분씩 걸리는 상황이 발생한다. 이런 문제를 근본적으로 해결하는 방법이 **테이블 파티셔닝(Table Partitioning)**이다.

PostgreSQL은 10버전부터 선언적 파티셔닝(Declarative Partitioning)을 공식 지원하면서 운영 편의성이 크게 향상되었다. 이 글에서는 파티션 테이블의 핵심 개념부터 실전 설계, 운영 시 주의해야 할 트레이드오프까지 실무 관점에서 다룬다.

---

## 핵심 개념

### 파티셔닝이 필요한 시점

모든 테이블에 파티셔닝이 필요한 것은 아니다. 일반적으로 아래 조건 중 하나 이상에 해당할 때 고려한다.

- **단일 테이블 크기가 수억 건 이상**이거나 수백 GB를 초과할 때
- **범위 기반 삭제(Retention Policy)**가 주기적으로 필요할 때 (`DELETE`보다 `DROP PARTITION`이 압도적으로 빠름)
- **쿼리의 대부분이 특정 범위(날짜, 지역 코드 등)로 한정**될 때 (Partition Pruning 효과)
- **I/O 부하를 여러 디스크나 테이블스페이스로 분산**하고 싶을 때

### 파티셔닝 전략 세 가지

PostgreSQL은 세 가지 파티션 방식을 지원한다.

| 방식 | 설명 | 주요 사용 케이스 |
|---|---|---|
| **RANGE** | 연속된 범위로 분할 | 날짜, 타임스탬프, 순번 |
| **LIST** | 명시적인 값 목록으로 분할 | 지역 코드, 상태 값, 카테고리 |
| **HASH** | 해시 함수로 균등 분할 | 균일한 부하 분산, 키 기반 샤딩 유사 구조 |

실무에서는 **RANGE + 날짜** 조합이 가장 많이 쓰이며, 로그성 데이터나 이벤트 데이터에 특히 적합하다.

### Partition Pruning

파티셔닝의 핵심 성능 이점은 **Partition Pruning**이다. 쿼리의 `WHERE` 조건이 파티션 키와 일치하면 옵티마이저가 관련 파티션만 스캔한다.

```sql
-- 아래 쿼리는 2024년 1월 파티션만 스캔
SELECT * FROM orders WHERE created_at >= '2024-01-01' AND created_at < '2024-02-01';
```

단, 파티션 키에 함수를 적용하거나 타입 캐스팅이 묵시적으로 발생하면 Pruning이 비활성화될 수 있으므로 주의해야 한다.

---

## 실전 예제

### 1. RANGE 파티션 테이블 생성 (월별 주문 데이터)

```sql
-- 부모 테이블 생성
CREATE TABLE orders (
    id          BIGSERIAL,
    user_id     BIGINT       NOT NULL,
    status      VARCHAR(20)  NOT NULL,
    total_price NUMERIC(12,2),
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    PRIMARY KEY (id, created_at)  -- 파티션 키를 PK에 포함해야 함
) PARTITION BY RANGE (created_at);

-- 인덱스는 부모 테이블에 정의하면 각 파티션에 자동 생성
CREATE INDEX idx_orders_user_id ON orders (user_id);
CREATE INDEX idx_orders_status  ON orders (status, created_at);
```

```sql
-- 월별 파티션 생성
CREATE TABLE orders_2024_01 PARTITION OF orders
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE orders_2024_02 PARTITION OF orders
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');

CREATE TABLE orders_2024_03 PARTITION OF orders
    FOR VALUES FROM ('2024-03-01') TO ('2024-04-01');

-- DEFAULT 파티션: 범위 밖 데이터를 받아내는 안전망
CREATE TABLE orders_default PARTITION OF orders DEFAULT;
```

> **주의**: 파티션 키가 복합 PK에 포함되어야 한다는 제약이 있다. `id`만으로 PK를 구성하면 `ERROR: unique constraint on partitioned table must include all partitioning columns` 오류가 발생한다.

### 2. 파티션 자동 생성 함수 (월별)

매달 수동으로 파티션을 만드는 것은 운영 실수를 유발한다. `pg_cron`과 함께 아래 함수를 활용하면 자동화할 수 있다.

```sql
CREATE OR REPLACE FUNCTION create_monthly_partition(
    p_table_name TEXT,
    p_year       INT,
    p_month      INT
) RETURNS VOID AS $$
DECLARE
    v_partition_name TEXT;
    v_start_date     DATE;
    v_end_date       DATE;
    v_sql            TEXT;
BEGIN
    v_partition_name := format('%s_%s_%s',
        p_table_name,
        p_year,
        LPAD(p_month::TEXT, 2, '0')
    );
    v_start_date := make_date(p_year, p_month, 1);
    v_end_date   := v_start_date + INTERVAL '1 month';

    -- 이미 존재하면 스킵
    IF EXISTS (
        SELECT 1 FROM pg_class WHERE relname = v_partition_name
    ) THEN
        RAISE NOTICE 'Partition % already exists', v_partition_name;
        RETURN;
    END IF;

    v_sql := format(
        'CREATE TABLE %I PARTITION OF %I FOR VALUES FROM (%L) TO (%L)',
        v_partition_name,
        p_table_name,
        v_start_date,
        v_end_date
    );
    EXECUTE v_sql;
    RAISE NOTICE 'Created partition: %', v_partition_name;
END;
$$ LANGUAGE plpgsql;
```

```sql
-- pg_cron 등록: 매월 25일 다음 달 파티션 미리 생성
SELECT cron.schedule(
    'create-next-month-partition',
    '0 0 25 * *',
    $$
    SELECT create_monthly_partition(
        'orders',
        EXTRACT(YEAR  FROM NOW() + INTERVAL '1 month')::INT,
        EXTRACT(MONTH FROM NOW() + INTERVAL '1 month')::INT
    );
    $$
);
```

### 3. 오래된 파티션 아카이빙 및 삭제

```sql
-- 방법 1: 파티션 분리 후 보관 (데이터 보존)
ALTER TABLE orders DETACH PARTITION orders_2023_01;
-- detach 후 해당 테이블은 독립 테이블로 존재, 콜드 스토리지로 이동 가능

-- 방법 2: 즉시 삭제 (Retention Policy)
DROP TABLE orders_2023_01;
-- DELETE 수백만 건 대신 파일 시스템 레벨 삭제 → 수 밀리초 완료
```

```sql
-- 보존 기간 기반 자동 삭제 함수 (12개월 보관 정책 예시)
CREATE OR REPLACE FUNCTION drop_old_partitions(
    p_table_name    TEXT,
    p_retain_months INT DEFAULT 12
) RETURNS VOID AS $$
DECLARE
    r RECORD;
BEGIN
    FOR r IN
        SELECT
            child.relname AS partition_name,
            pg_get_expr(child.relpartbound, child.oid) AS partition_expr
        FROM pg_inherits
        JOIN pg_class parent ON pg_inherits.inhparent = parent.oid
        JOIN pg_class child  ON pg_inherits.inhrelid  = child.oid
        WHERE parent.relname = p_table_name
          AND child.relname  != p_table_name || '_default'
    LOOP
        -- 파티션 이름에서 연월 추출 후 보존 기간 비교
        -- 실제 운영에서는 partition bound를 파싱하거나 별도 메타 테이블 관리 권장
        IF r.partition_name < format('%s_%s',
            p_table_name,
            TO_CHAR(NOW() - (p_retain_months || ' months')::INTERVAL, 'YYYY_MM')
        ) THEN
            RAISE NOTICE 'Dropping partition: %', r.partition_name;
            EXECUTE format('DROP TABLE %I', r.partition_name);
        END IF;
    END LOOP;
END;
$$ LANGUAGE plpgsql;
```

### 4. 파티션 현황 모니터링 쿼리

```sql
-- 파티션별 행 수 및 크기 확인
SELECT
    child.relname                                   AS partition_name,
    pg_size_pretty(pg_relation_size(child.oid))     AS size,
    pg_size_pretty(pg_total_relation_size(child.oid)) AS total_size,
    s.n_live_tup                                    AS live_rows,
    s.n_dead_tup                                    AS dead_rows,
    s.last_autovacuum,
    s.last_autoanalyze
FROM pg_inherits
JOIN pg_class parent ON pg_inherits.inhparent = parent.oid
JOIN pg_class child  ON pg_inherits.inhrelid  = child.oid
LEFT JOIN pg_stat_user_tables s ON s.relname = child.relname
WHERE parent.relname = 'orders'
ORDER BY child.relname;
```

---

## 주의사항 및 트레이드오프

### 파티션 키 선택의 중요성

파티션 키 선택이 잘못되면 오히려 성능이 나빠진다.

- **카디널리티가 너무 낮은 컬럼**(예: boolean, 2~3개 상태값)을 RANGE/LIST로 쓰면 파티션당 데이터가 고르지 않다.
- **쿼리 패턴과 무관한 컬럼**을 파티션 키로 쓰면 Partition Pruning이 발생하지 않아 오히려 오버헤드만 늘어난다.
- **UPDATE로 파티션 키 값이 바뀌는 경우**, PostgreSQL은 내부적으로 DELETE + INSERT를 수행하므로 빈번한 파티션 키 갱신은 피해야 한다.

### 글로벌 고유 인덱스 불가

파티션 테이블에서 **파티션 키를 포함하지 않는 고유 인덱스(UNIQUE INDEX)**는 생성할 수 없다. 예를 들어 `orders` 테이블에서 `user_id + order_no` 조합의 유니크 제약은 파티션 키(`created_at`)를 포함하지 않으면 불가능하다.

이를 해결하려면:
1. 파티션 키를 유니크 제약에 포함하거나
2. 애플리케이션 레벨에서 중복 체크를 구현하거나
3. 별도의 중복 방지 테이블을 운영하는 방법을 택해야 한다.

### DEFAULT 파티션과 새 파티션 추가 충돌

DEFAULT 파티션이 있는 상태에서 새 파티션을 추가하면 DEFAULT 파티션에 해당 범위의 데이터가 이미 존재할 경우 오류가 발생한다.

```sql
-- DEFAULT 파티션에 2024-04 데이터가 있으면 아래 명령이 실패
CREATE TABLE orders_2024_04 PARTITION OF orders
    FOR VALUES FROM ('2024-04-01') TO ('2024-05-01');
-- ERROR: updated partition constraint for default partition "orders_default" would be violated by some row
```

**대응 방법**: 새 파티션 생성 전에 DEFAULT 파티션의 데이터를 확인하고, 필요하다면 사전에 데이터를 이동시켜야 한다.

### 파티션 수와 플래닝 오버헤드

파티션 수가 수백~수천 개로 늘어나면 **쿼리 플래닝 시간이 증가**한다. PostgreSQL은 쿼리 계획 시 파티션 목록을 모두 평가하기 때문이다.

- PostgreSQL 12부터 `enable_partition_pruning = on` (기본값)으로 플래닝 단계에서도 Pruning이 적용된다.
- 파티션이 1,000개를 초과하는 케이스에서는 `plan_cache_mode`와 플래닝 비용을 모니터링해야 한다.
- 월별 파티션 기준으로 10년치라도 120개 수준이므로 일반적인 운영에서는 큰 문제가 되지 않는다.

### VACUUM과 Autovacuum

파티셔닝의 큰 장점 중 하나는 **각 파티션이 독립적으로 VACUUM 처리**된다는 점이다. 단일 대형 테이블 대비 VACUUM 시간이 분산되고, 오래된 파티션은 거의 갱신이 없으므로 autovacuum 부담도 줄어든다.

다만, 파티션 수가 많아지면 autovacuum 워커가 각 파티션을 순환하는 데 시간이 걸릴 수 있으므로 `autovacuum_max_workers` 설정도 함께 검토해야 한다.

---

## 정리

PostgreSQL 파티셔닝은 단순히 "테이블을 쪼개는 것"이 아니라, **데이터 생명주기 관리, 쿼리 성능 최적화, 운영 부담 분산**을 함께 달성하는 아키텍처 결정이다.

핵심 원칙을 정리하면 다음과 같다.

1. **파티션 키는 쿼리 패턴을 기반으로 선택**하라. Pruning이 작동하지 않으면 파티셔닝의 이점이 반감된다.
2. **파티션 생성과 삭제를 자동화**하라. 수동 관리는 반드시 운영 사고로 이어진다.
3. **DEFAULT 파티션은 안전망이지 쓰레기통이 아니다.** 주기적으로 모니터링하고 비워야 한다.
4. **글로벌 유니크 제약의 한계를 미리 설계에 반영**하라. 나중에 변경하는 비용이 훨씬 크다.
5. **파티션 수를 무한정 늘리지 말라.** 플래닝 오버헤드와의 균형을 고려해 적절한 단위를 선택하라.

대용량 데이터를 다루는 서비스라면 파티셔닝은 선택이 아닌 필수에 가깝다. 초기 설계 단계에서 도입하는 것이 가장 비용이 낮으며, 이미 운영 중인 테이블에 도입할 때는 `pg_partman`과 같은 도구를 활용하거나 무중단 마이그레이션 전략을 별도로 수립해야 한다.
