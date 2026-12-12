# 인덱스 자료구조 B-Tree와 LSM-Tree 비교

## 개요

데이터베이스 성능의 핵심은 인덱스 자료구조에 있다. 쿼리가 느리다면 실행 계획을 보고, 실행 계획이 나쁘다면 인덱스를 의심한다. 그런데 "어떤 인덱스 자료구조를 쓰는 데이터베이스를 선택할 것인가"라는 질문은 생각보다 훨씬 중요한 아키텍처 결정이다.

MySQL InnoDB, PostgreSQL은 B-Tree 계열 인덱스를 사용한다. 반면 RocksDB, Cassandra, LevelDB, ClickHouse의 MergeTree 등은 LSM-Tree(Log-Structured Merge-Tree) 계열을 채택한다. 두 자료구조는 근본적인 설계 철학부터 다르며, 워크로드 특성에 따라 성능 차이가 극명하게 갈린다.

이 글에서는 B-Tree와 LSM-Tree의 내부 동작 원리를 비교하고, 실무에서 어떤 상황에 어떤 선택이 적합한지를 살펴본다.

---

## 핵심 개념

### B-Tree: 균형을 유지하는 전통의 강자

B-Tree는 1972년 Rudolf Bayer가 고안한 자료구조로, 오늘날에도 대부분의 RDBMS가 이를 기반으로 한다. 실제로는 B+Tree 변형이 많이 사용되며, 모든 실제 데이터는 리프 노드에 저장되고 내부 노드는 키만 가진다.

**동작 원리:**

1. 트리는 항상 균형 상태를 유지한다 (모든 리프 노드가 같은 깊이)
2. 쓰기 시, 적절한 위치를 찾아 해당 페이지(블록)를 직접 수정한다
3. 페이지가 꽉 차면 분할(split)이 발생한다
4. 읽기는 루트에서 리프까지 O(log N)으로 처리된다

```
B+Tree 구조 예시:

         [30 | 70]
        /    |    \
   [10|20] [40|60] [80|90]
   /  |  \   ...    ...
 Leaf Nodes (실제 데이터 포인터)
```

**핵심 특징:**
- **In-place update**: 기존 위치에 데이터를 덮어씀
- **랜덤 I/O**: 쓰기 시 디스크의 특정 위치를 직접 수정
- **읽기 최적화**: 특정 키나 범위 조회에 매우 빠름
- **Write Amplification**: 작은 데이터 하나를 쓰기 위해 전체 페이지(보통 4KB~16KB)를 읽고 씀

### LSM-Tree: 쓰기를 위해 설계된 현대적 구조

LSM-Tree는 1996년 Patrick O'Neil이 발표한 자료구조로, "디스크 순차 쓰기가 랜덤 쓰기보다 압도적으로 빠르다"는 사실을 최대한 활용하도록 설계되었다.

**동작 원리:**

1. **MemTable**: 쓰기는 먼저 메모리 내 정렬된 구조(보통 Red-Black Tree나 SkipList)에 저장됨
2. **WAL(Write-Ahead Log)**: 내구성을 위해 디스크의 순차 로그에도 기록
3. **SSTable Flush**: MemTable이 임계치에 도달하면 디스크에 SSTable(Sorted String Table)로 플러시
4. **Compaction**: 여러 SSTable을 주기적으로 병합하고 오래된 버전을 정리

```
LSM-Tree 쓰기 흐름:

Write → WAL (순차 쓰기) → MemTable (메모리)
                                    ↓ (임계치 초과)
                              L0 SSTable
                                    ↓ (Compaction)
                              L1 SSTable
                                    ↓
                              L2 SSTable ...
```

**핵심 특징:**
- **Append-only**: 기존 데이터를 수정하지 않고, 새로운 버전을 추가
- **순차 I/O**: 항상 디스크에 순차적으로 씀
- **쓰기 최적화**: 초당 수십만 건의 쓰기도 감당 가능
- **Read Amplification**: 읽기 시 여러 레벨을 확인해야 할 수 있음
- **Space Amplification**: 같은 키의 여러 버전이 Compaction 전까지 공존

---

## 실전 예제

### B-Tree 기반: MySQL InnoDB 인덱스 튜닝

```sql
-- 주문 테이블에 복합 인덱스 생성
CREATE TABLE orders (
    id          BIGINT PRIMARY KEY,
    user_id     BIGINT NOT NULL,
    status      VARCHAR(20) NOT NULL,
    created_at  DATETIME NOT NULL,
    amount      DECIMAL(10,2)
);

-- B-Tree 복합 인덱스: 선두 컬럼 조건을 반드시 포함해야 효율적
CREATE INDEX idx_user_status_created 
    ON orders (user_id, status, created_at);

-- 효율적인 쿼리: 인덱스를 왼쪽부터 사용
EXPLAIN SELECT * FROM orders
WHERE user_id = 1001
  AND status = 'PAID'
  AND created_at >= '2024-01-01';

-- 비효율적인 쿼리: 선두 컬럼 없이 중간 컬럼만 사용
-- B-Tree는 이 경우 풀스캔 발생
EXPLAIN SELECT * FROM orders
WHERE status = 'PAID'
  AND created_at >= '2024-01-01';
```

```sql
-- InnoDB 페이지 크기 및 인덱스 통계 확인
SHOW VARIABLES LIKE 'innodb_page_size';

SELECT 
    index_name,
    stat_name,
    stat_value
FROM mysql.innodb_index_stats
WHERE table_name = 'orders'
  AND database_name = 'mydb';
```

### LSM-Tree 기반: RocksDB 설정 최적화 (Java)

```java
import org.rocksdb.*;

public class RocksDBConfig {

    public static RocksDB openOptimizedDB(String dbPath) throws RocksDBException {
        RocksDB.loadLibrary();

        try (Options options = new Options()) {
            // 쓰기 성능 최적화
            options.setCreateIfMissing(true)
                   // MemTable 크기: 클수록 쓰기 버퍼 증가, 메모리 사용 증가
                   .setWriteBufferSize(64 * 1024 * 1024L) // 64MB
                   .setMaxWriteBufferNumber(3)
                   // Level 0 SSTable 개수 임계치 (Compaction 트리거)
                   .setLevel0FileNumCompactionTrigger(4)
                   .setLevel0SlowdownWritesTrigger(20)
                   .setLevel0StopWritesTrigger(36)
                   // Bloom Filter: 읽기 성능 향상 (존재하지 않는 키 조회 최적화)
                   .setTableFormatConfig(
                       new BlockBasedTableConfig()
                           .setFilterPolicy(new BloomFilter(10, false))
                           .setBlockSize(4 * 1024L) // 4KB 블록
                           .setCacheIndexAndFilterBlocks(true)
                   )
                   // 압축: 쓰기 많은 환경에서 LZ4 추천
                   .setCompressionType(CompressionType.LZ4_COMPRESSION);

            return RocksDB.open(options, dbPath);
        }
    }

    public static void batchWrite(RocksDB db, Map<String, String> data) 
            throws RocksDBException {
        // WriteBatch: 여러 쓰기를 원자적으로 처리 (성능 향상)
        try (WriteBatch batch = new WriteBatch();
             WriteOptions writeOptions = new WriteOptions()) {
            
            writeOptions.setSync(false); // WAL sync 비동기 (성능 vs 내구성 트레이드오프)
            
            for (Map.Entry<String, String> entry : data.entrySet()) {
                batch.put(
                    entry.getKey().getBytes(),
                    entry.getValue().getBytes()
                );
            }
            db.write(writeOptions, batch);
        }
    }
}
```

### Compaction 전략 선택 (RocksDB)

```java
// 쓰기 많은 워크로드: Leveled Compaction (읽기/공간 효율 균형)
options.setCompactionStyle(CompactionStyle.LEVEL);
options.setMaxBytesForLevelBase(256 * 1024 * 1024L); // 256MB

// 쓰기 폭발적인 워크로드: Universal Compaction (쓰기 증폭 최소화)
options.setCompactionStyle(CompactionStyle.UNIVERSAL);

// FIFO Compaction: TTL 기반 데이터 삭제 (로그성 데이터)
options.setCompactionStyle(CompactionStyle.FIFO);
FIFOCompactionOptions fifoOptions = new FIFOCompactionOptions();
fifoOptions.setMaxTableFilesSize(10 * 1024 * 1024 * 1024L); // 10GB 초과 시 오래된 파일 삭제
options.setFifoCompactionOptions(fifoOptions);
```

---

## 주의사항 및 트레이드오프

### Write Amplification vs Read Amplification vs Space Amplification

이 세 가지는 근본적으로 트레이드오프 관계에 있다. 세 가지를 동시에 최소화하는 것은 불가능하다.

| 항목 | B-Tree | LSM-Tree |
|------|--------|----------|
| Write Amplification | 높음 (페이지 단위 갱신) | 낮음 (순차 append) |
| Read Amplification | 낮음 (트리 경로만 탐색) | 높음 (여러 레벨 탐색) |
| Space Amplification | 낮음 | 높음 (Compaction 전 중복) |
| 랜덤 쓰기 성능 | 상대적으로 낮음 | 매우 높음 |
| 포인트 조회 성능 | 매우 높음 | Bloom Filter 의존 |
| 범위 조회 성능 | 매우 높음 | Compaction 완료 후 양호 |

### LSM-Tree 사용 시 주의사항

**1. Compaction 부하 관리**

Compaction은 CPU와 디스크 I/O를 많이 사용한다. 쓰기가 Compaction 속도보다 빠르면 Level 0이 쌓이고, 결국 쓰기가 차단(stall)될 수 있다.

```java
// Compaction 상태 모니터링
String stats = db.getProperty("rocksdb.stats");
String l0Files = db.getProperty("rocksdb.num-files-at-level0");
System.out.println("L0 SSTable count: " + l0Files);
// l0Files가 level0_slowdown_writes_trigger에 근접하면 경보 발생시켜야 함
```

**2. 삭제는 즉시 반영되지 않는다**

LSM-Tree에서 삭제는 "tombstone" 마커를 추가하는 방식이다. 실제 데이터 제거는 Compaction 이후에 이루어진다. GDPR 등 즉시 삭제가 필요한 경우 별도 처리가 필요하다.

**3. 범위 조회 성능 저하**

여러 레벨에 걸친 SSTable을 병합하며 읽어야 하므로, 대량 범위 스캔에서는 B-Tree 대비 성능이 낮을 수 있다. Cassandra에서 `ALLOW FILTERING`이나 광범위한 `SCAN`을 경계해야 하는 이유도 여기에 있다.

### B-Tree 사용 시 주의사항

**1. Hot Page 경합**

동시 쓰기가 몰리는 순차 키(AUTO_INCREMENT)를 사용하면 B-Tree의 마지막 리프 페이지에 경합이 집중된다. UUID나 해시 기반 키를 사용하면 분산되지만, 범위 조회 성능이 낮아진다.

```sql
-- AUTO_INCREMENT: 삽입 성능은 좋지만 hot page 경합 위험
-- UUID: 삽입 시 랜덤 위치 접근으로 페이지 분할 빈번
-- 절충안: UUID v7 (시간 정렬 UUID) 또는 ULID 사용
CREATE TABLE events (
    id CHAR(26) DEFAULT (UUID_TO_BIN(UUID(), 1)) PRIMARY KEY,
    -- ULID 형태의 정렬 가능 UUID 사용
    ...
);
```

**2. 인덱스 비대화**

B-Tree는 인덱스 자체가 하나의 트리로 디스크에 존재한다. 대량 삽입/삭제 후 페이지 분할과 병합이 반복되면 인덱스가 단편화될 수 있다.

```sql
-- MySQL: 인덱스 단편화 확인 및 재구축
SELECT table_name, data_free
FROM information_schema.tables
WHERE table_schema = 'mydb';

-- 단편화가 심한 경우
ALTER TABLE orders ENGINE=InnoDB; -- 테이블 재구성 (서비스 중단 주의)
-- 또는 pt-online-schema-change 같은 무중단 도구 사용
```

---

## 어떤 상황에 무엇을 선택할 것인가

```
워크로드 선택 기준:

쓰기 많음 + 최신 데이터 위주 조회 → LSM-Tree
  예: 로그 수집, IoT 센서, 이벤트 스트리밍, 메시지 큐 백엔드

읽기 많음 + 복잡한 쿼리 + 트랜잭션 → B-Tree
  예: 금융 시스템, ERP, 복잡한 조인이 필요한 OLTP

대규모 분산 + 쓰기 확장성 → LSM-Tree 기반 분산 DB
  예: Cassandra, TiKV, ScyllaDB

분석 쿼리 + 범위 스캔 → 별도 고려 필요
  예: ClickHouse(MergeTree), Parquet + 컬럼형 엔진
```

---

## 정리

B-Tree와 LSM-Tree는 서로 다른 문제를 풀기 위해 설계된 자료구조다.

**B-Tree**는 수십 년간 검증된 구조로, 읽기 중심의 OLTP 워크로드와 복잡한 쿼리, 트랜잭션이 필요한 환경에서 여전히 최선의 선택이다. MySQL, PostgreSQL이 오랫동안 사랑받는 이유도 여기에 있다.

**LSM-Tree**는 쓰기 처리량이 중요한 현대적 워크로드에 적합하다. 모바일 앱 이벤트 수집, 로그 파이프라인, 타임시리즈 데이터처럼 쓰기가 폭발적이고 최근 데이터 조회가 대부분인 환경에서 진가를 발휘한다.

중요한 것은 "어떤 자료구조가 더 좋은가"가 아니라 "내 워크로드의 특성이 무엇인가"를 먼저 파악하는 것이다. Write-heavy인지 Read-heavy인지, 포인트 조회인지 범위 스캔인지, 강한 일관성이 필요한지 최종 일관성으로 충분한지를 명확히 하고 나면, 자연스럽게 적합한 자료구조와 데이터베이스가 보인다.

실무에서 단일 서비스가 두 종류를 함께 사용하는 경우도 흔하다. 주문 등 핵심 트랜잭션은 MySQL(B-Tree), 사용자 행동 로그는 Cassandra(LSM-Tree)처럼 용도에 맞게 폴리글랏 퍼시스턴스를 구성하는 것이 현실적인 해법이 될 수 있다.
