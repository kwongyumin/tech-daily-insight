# Spring Batch 5.x 대용량 데이터 처리 패턴 — 보안 및 규정 준수

## 개요

Spring Batch를 이용한 대용량 데이터 처리 파이프라인은 성능과 안정성 측면에서 이미 많이 다뤄진 주제다. 하지만 금융, 의료, 커머스 도메인에서 실제 배치 시스템을 운영하다 보면 성능보다 더 까다로운 문제와 맞닥뜨린다. **민감한 데이터를 얼마나 안전하게 처리하는가**, 그리고 **감사(audit)와 규정 준수를 얼마나 체계적으로 증명할 수 있는가**다.

GDPR, 개인정보보호법(PIPA), PCI-DSS, HIPAA 등 규정 환경이 복잡해질수록 배치 아키텍처는 단순한 데이터 이동 도구가 아니라 **감사 가능한 처리 증적(audit trail)을 남기는 컴플라이언스 인프라**로 설계되어야 한다. 이 글에서는 Spring Batch 5.x에서 보안과 규정 준수를 실현하기 위한 구체적인 패턴과 트레이드오프를 다룬다.

---

## 핵심 개념

### 1. 배치 처리의 보안 위협 모델

배치 작업은 일반적인 API 서버와는 다른 위협 프로파일을 가진다.

- **대량 데이터 접근 권한**: 단일 Job이 수백만 건의 개인정보에 접근할 수 있다.
- **장시간 실행**: 수 시간 동안 열려 있는 DB 커넥션과 파일 핸들은 공격 표면이 된다.
- **중간 산출물 노출**: Chunk 처리 중 생성되는 임시 파일, 로그, JobExecutionContext에 민감 데이터가 노출될 수 있다.
- **재시작(Restart) 취약점**: 실패 후 재시작 시 이전 처리 상태가 복원되는 과정에서 데이터 무결성 문제가 생길 수 있다.

### 2. 최소 권한 원칙(Least Privilege)과 배치 Job

배치 Job별로 독립된 데이터 접근 주체를 설계해야 한다. 하나의 서비스 계정이 모든 배치를 처리하는 구조는 사고 발생 시 폭발 반경(blast radius)이 너무 크다.

```
Job A (정산 처리) → DB Role: settlement_reader, settlement_writer
Job B (회원 삭제) → DB Role: member_delete_only
Job C (외부 전송) → DB Role: export_reader (read-only)
```

Spring Batch 5.x에서는 `JobScope`와 `StepScope`를 활용해 Job 실행 단위로 별도 DataSource Bean을 주입하는 패턴이 가능하다.

---

## 실전 예제

### 예제 1: 민감 데이터 마스킹을 포함한 ItemProcessor 체인

규정상 처리 로그에 주민등록번호, 카드번호 등이 평문으로 남아선 안 된다. `ItemProcessor` 체인에서 마스킹과 암호화를 단계적으로 처리한다.

```java
@Configuration
public class PersonalDataBatchConfig {

    @Bean
    @StepScope
    public ItemProcessor<RawMemberData, ProcessedMemberData> maskingProcessor() {
        return item -> {
            ProcessedMemberData processed = new ProcessedMemberData();
            // 주민등록번호: 앞 6자리만 유지, 나머지 마스킹
            processed.setRrnMasked(maskRrn(item.getResidentRegistrationNumber()));
            // 카드번호: BIN(6자리) + **** **** + 마지막 4자리
            processed.setCardMasked(maskCardNumber(item.getCardNumber()));
            processed.setName(item.getName());
            return processed;
        };
    }

    @Bean
    @StepScope
    public ItemProcessor<ProcessedMemberData, EncryptedMemberData> encryptionProcessor(
            @Value("#{jobParameters['encryptionKeyId']}") String keyId,
            DataEncryptionService encryptionService) {
        return item -> {
            EncryptedMemberData encrypted = new EncryptedMemberData();
            // Envelope Encryption: DEK로 데이터 암호화, DEK는 KMS의 KEK로 래핑
            encrypted.setEncryptedPayload(
                encryptionService.encryptWithKms(item.getSensitiveFields(), keyId)
            );
            encrypted.setKeyId(keyId);
            encrypted.setProcessedAt(Instant.now());
            return encrypted;
        };
    }

    private String maskRrn(String rrn) {
        if (rrn == null || rrn.length() < 7) return "******-*******";
        return rrn.substring(0, 6) + "-*******";
    }

    private String maskCardNumber(String cardNumber) {
        String digits = cardNumber.replaceAll("[^0-9]", "");
        if (digits.length() < 10) return "****-****-****-****";
        return digits.substring(0, 6) + "******" + digits.substring(digits.length() - 4);
    }
}
```

**핵심 포인트**: 암호화 키 ID를 JobParameter로 전달함으로써 키 버전 관리와 감사 추적이 가능해진다. 실행 이력에 어떤 키 버전으로 처리했는지 남는다.

---

### 예제 2: 감사 추적(Audit Trail)을 위한 JobExecutionListener

규정 준수 감사에서 가장 자주 요구받는 항목은 **"누가, 언제, 어떤 데이터를, 어떤 목적으로 처리했는가"** 다.

```java
@Component
@Slf4j
public class ComplianceAuditJobListener implements JobExecutionListener {

    private final AuditLogRepository auditLogRepository;
    private final SecurityContextHolder securityContextHolder;

    @Override
    public void beforeJob(JobExecution jobExecution) {
        JobParameters params = jobExecution.getJobParameters();
        
        AuditLog auditLog = AuditLog.builder()
            .jobName(jobExecution.getJobInstance().getJobName())
            .jobExecutionId(jobExecution.getId())
            .triggeredBy(resolveTriggeredBy(params))
            .purpose(params.getString("processingPurpose"))  // 처리 목적 (법적 근거)
            .legalBasis(params.getString("legalBasis"))       // 처리 법적 근거
            .dataScope(params.getString("dataScope"))         // 처리 대상 범위
            .startedAt(Instant.now())
            .status(AuditStatus.STARTED)
            .build();
        
        auditLogRepository.save(auditLog);
        
        log.info("[COMPLIANCE] Job started. jobName={}, purpose={}, legalBasis={}, triggeredBy={}",
            jobExecution.getJobInstance().getJobName(),
            params.getString("processingPurpose"),
            params.getString("legalBasis"),
            resolveTriggeredBy(params));
    }

    @Override
    public void afterJob(JobExecution jobExecution) {
        long totalRead = jobExecution.getStepExecutions().stream()
            .mapToLong(StepExecution::getReadCount).sum();
        long totalWritten = jobExecution.getStepExecutions().stream()
            .mapToLong(StepExecution::getWriteCount).sum();

        auditLogRepository.updateCompletion(
            jobExecution.getId(),
            jobExecution.getStatus(),
            totalRead,
            totalWritten,
            Instant.now()
        );

        // GDPR Article 30 - 처리 활동 기록 요건 충족을 위한 구조화된 로그
        log.info("[COMPLIANCE][GDPR-ART30] Job completed. jobExecutionId={}, status={}, " +
                 "totalRead={}, totalWritten={}, exitCode={}",
            jobExecution.getId(),
            jobExecution.getStatus(),
            totalRead,
            totalWritten,
            jobExecution.getExitStatus().getExitCode());
    }

    private String resolveTriggeredBy(JobParameters params) {
        // 스케줄러, 수동 실행, API 트리거 구분
        String trigger = params.getString("triggeredBy");
        return trigger != null ? trigger : "SCHEDULER";
    }
}
```

---

### 예제 3: 처리 완료 후 안전한 중간 산출물 삭제

배치 처리 중 생성되는 임시 파일은 처리 완료 후 반드시 안전하게 삭제해야 한다. 단순 `delete()`는 파일 시스템에서 복구 가능하다.

```java
@Component
public class SecureTemporaryFileManager {

    /**
     * DoD 5220.22-M 방식의 안전한 파일 덮어쓰기 삭제
     * 규정 환경에 따라 1-pass(0x00), 3-pass, 7-pass 선택
     */
    public void secureDelete(Path filePath, int passes) throws IOException {
        if (!Files.exists(filePath)) return;
        
        long fileSize = Files.size(filePath);
        
        try (FileOutputStream fos = new FileOutputStream(filePath.toFile())) {
            FileChannel channel = fos.getChannel();
            
            for (int pass = 0; pass < passes; pass++) {
                channel.position(0);
                byte[] overwriteData = (pass % 2 == 0) 
                    ? new byte[(int) Math.min(fileSize, 8192)]  // 0x00
                    : generateRandomBytes((int) Math.min(fileSize, 8192)); // random
                
                long remaining = fileSize;
                while (remaining > 0) {
                    int toWrite = (int) Math.min(remaining, overwriteData.length);
                    channel.write(ByteBuffer.wrap(overwriteData, 0, toWrite));
                    remaining -= toWrite;
                }
                channel.force(true);  // 디스크에 강제 플러시
            }
        }
        
        Files.delete(filePath);
        log.info("[SECURE-DELETE] File securely deleted. path={}, passes={}", filePath, passes);
    }

    private byte[] generateRandomBytes(int size) {
        byte[] bytes = new byte[size];
        new SecureRandom().nextBytes(bytes);
        return bytes;
    }
}

// Step 종료 시 임시 파일 정리를 위한 StepExecutionListener
@Component
public class TempFileCleanupListener implements StepExecutionListener {

    private final SecureTemporaryFileManager fileManager;
    private final List<Path> tempFiles = new CopyOnWriteArrayList<>();

    @Override
    public ExitStatus afterStep(StepExecution stepExecution) {
        tempFiles.forEach(path -> {
            try {
                fileManager.secureDelete(path, 3);  // 3-pass overwrite
            } catch (IOException e) {
                log.error("[SECURITY] Failed to securely delete temp file: {}", path, e);
                // 삭제 실패를 감사 로그에 기록 — 무시하면 안 됨
                stepExecution.addFailureException(
                    new SecurityException("Temp file secure deletion failed: " + path));
            }
        });
        return stepExecution.getExitStatus();
    }
}
```

---

### 예제 4: JobRepository 메타데이터에서 민감 정보 제거

Spring Batch의 `BATCH_JOB_EXECUTION_PARAMS` 테이블에는 JobParameter가 그대로 저장된다. 여기에 API 키, 비밀번호, 개인 식별자가 들어가면 메타데이터 테이블 자체가 개인정보 처리 대상이 된다.

```java
@Configuration
public class BatchJobConfig {

    // BAD: 민감 정보가 JobParameter로 직접 전달됨
    // jobLauncher.run(job, new JobParametersBuilder()
    //     .addString("apiKey", "sk-live-xxxx")  // ← DB에 평문 저장됨!
    //     .toJobParameters());

    // GOOD: 참조 ID만 전달하고 실제 값은 Vault/Secret Manager에서 조회
    @Bean
    public Job memberExportJob(JobRepository jobRepository, Step exportStep) {
        return new JobBuilder("memberExportJob", jobRepository)
            .start(exportStep)
            .build();
    }

    @Bean
    @StepScope
    public ItemReader<MemberData> memberReader(
            @Value("#{jobParameters['secretRef']}") String secretRef,  // Vault 참조키만 저장
            VaultSecretResolver vaultResolver) {
        
        String actualApiKey = vaultResolver.resolve(secretRef);  // 실제 키는 런타임에만 메모리에
        
        return new MemberApiItemReader(actualApiKey);
    }
}
```

---

## 주의사항 및 트레이드오프

### 암호화 vs 처리 성능

Chunk 단위 암호화는 처리 성능에 직접적인 영향을 준다. 일반적으로 AES-256-GCM 기반 필드 수준 암호화는 순수 데이터 처리 대비 **30~50%의 처리량 감소**를 초래할 수 있다. 트레이드오프 선택 기준:

| 접근법 | 처리 성능 | 보안 수준 | 적합한 상황 |
|--------|-----------|-----------|-------------|
| 필드 수준 암호화 | 낮음 | 최고 | PII 필드가 소수이고 규정이 엄격한 경우 |
| 행 수준 암호화 | 중간 | 높음 | 레코드 단위 접근 제어가 필요한 경우 |
| 전송 계층 암호화(TLS) | 높음 | 중간 | 저장 데이터 보호보다 전송 보호 중심인 경우 |
| 볼륨 수준 암호화 | 최고 | 낮음 | 규정 최소 요건만 충족하면 되는 경우 |

### 감사 로그의 역설: 로그 자체가 개인정보가 된다

처리 현황을 상세히 기록할수록 감사 추적 능력은 올라가지만, 로그 자체에 개인정보가 포함될 위험도 높아진다. 실무 권고사항:

- 로그에는 **식별자(ID)만** 기록하고 실제 값은 절대 기록하지 않는다.
- 감사 로그 보존 기간을 처리 목적 종료 후 최소화한다 (GDPR 저장 제한 원칙).
- 감사 로그 접근 자체도 별도 감사 대상으로 관리한다.

### 재시작(Restart) 시 데이터 무결성

Spring Batch의 `restartable` 기능은 편리하지만, 보안 관점에서 주의가 필요하다. 실패 지점부터 재시작할 때 **이미 처리 완료된 데이터에 대한 외부 전송이나 알림이 중복 발생**할 수 있다. 개인정보 삭제 배치라면 이는 단순한 버그가 아니라 규정 위반이 될 수 있다. `skipPolicy`와 `retryPolicy`를 설계할 때 멱등성(idempotency) 보장 여부를 반드시 검토해야 한다.

### Secret 관리의 운영 복잡도

Vault, AWS Secrets Manager 등 외부 Secret 관리 시스템을 도입하면 보안은 강화되지만 배치 Job의 의존성이 늘어난다. Secret 서비스 장애가 배치 전체 장애로 이어지지 않도록 **캐싱 TTL 설정**과 **Fallback 전략**을 함께 설계해야 한다.

---

## 정리

Spring Batch 5.x에서 보안과 규정 준수는 사후에 붙이는 기능이 아니라 Job 아키텍처 설계 단계부터 고려해야 하는 1급 요구사항이다. 핵심을 정리하면 다음과 같다.

1. **최소 권한 원칙**: Job별 독립 데이터 접근 주체와 DB Role을 설계한다.
2. **민감 데이터 격리**: JobParameter, JobExecutionContext, 로그에서 PII를 제거하고 참조 ID로 대체한다.
3. **처리 증적 확보**: JobExecutionListener 기반의 구조화된 감사 로그로 GDPR Article 30 등 규정 요건을 충족한다.
4. **안전한 소거**: 처리 완료된 임시 산출물은 복구 불가능한 방식으로 삭제한다.
5. **트레이드오프 명시**: 암호화 수준, 감사 상세도, 재시작 정책 선택에서 성능과 보안 간 의사결정 근거를 문서화한다.

규정 환경이 강화될수록 배치 시스템은 "데이터를 빠르게 처리하는 도구"에서 **"처리 근거를 증명할 수 있는 컴플라이언스 인프라"** 로 그 역할이 확장된다. 이 관점의 전환이 보안 내재화의 출발점이다.
