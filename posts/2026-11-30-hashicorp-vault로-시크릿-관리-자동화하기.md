# HashiCorp Vault로 시크릿 관리 자동화하기

## 개요

서비스를 운영하다 보면 필연적으로 수많은 시크릿을 다루게 된다. 데이터베이스 비밀번호, API 키, TLS 인증서, OAuth 토큰... 이것들을 어디에, 어떻게 보관할 것인가는 보안의 핵심 문제다.

현실에서는 여전히 `.env` 파일을 Git 저장소에 올리거나, 애플리케이션 서버의 환경 변수로 하드코딩하거나, 팀 채팅으로 패스워드를 공유하는 경우를 종종 본다. 이런 방식은 "일단 동작은 하지만" 감사(audit) 추적이 불가능하고, 시크릿 로테이션이 번거롭고, 사람이 직접 개입해야 한다는 근본적인 문제를 안고 있다.

HashiCorp Vault는 이 문제를 체계적으로 해결하기 위한 도구다. 단순한 키-값 저장소를 넘어, **동적 시크릿 생성**, **세밀한 접근 제어**, **자동 갱신(Lease)**, **완전한 감사 로그**를 제공한다. 이 글에서는 Vault의 핵심 개념을 짚고, Spring Boot 애플리케이션과 연동하는 실전 예제까지 다룬다.

---

## 핵심 개념

### Secret Engine

Vault는 플러그인 형태의 Secret Engine을 통해 다양한 시크릿을 관리한다. 주요 엔진은 다음과 같다.

| 엔진 | 설명 |
|------|------|
| `kv` | 정적 키-값 시크릿 저장 (v1, v2) |
| `database` | DB 계정을 동적으로 생성/만료 |
| `aws` | AWS IAM 자격증명 동적 발급 |
| `pki` | TLS 인증서 발급 및 관리 |
| `transit` | 암호화/복호화 API (Encryption as a Service) |

특히 `database` 엔진이 강력한데, 애플리케이션이 DB에 접근할 때마다 TTL이 있는 임시 계정을 생성해준다. 더 이상 공유 패스워드가 필요 없어진다.

### Auth Method

Vault에 접근하려면 먼저 인증을 거쳐야 한다. 다양한 Auth Method를 지원한다.

- **AppRole**: 애플리케이션 서버용. `role_id` + `secret_id` 조합으로 인증
- **Kubernetes**: K8s 환경에서 Service Account 토큰으로 인증
- **AWS IAM**: EC2/ECS/Lambda에서 IAM 역할로 인증
- **Token**: 직접 토큰 발급 (개발/테스트용)

프로덕션 환경에서는 플랫폼 네이티브 Auth Method(Kubernetes, AWS IAM 등)를 사용하는 것이 권장된다. 사람이 직접 `secret_id`를 관리하는 순간 다시 치킨-에그 문제가 발생하기 때문이다.

### Policy

Vault의 접근 제어는 Policy로 정의한다. HCL(HashiCorp Configuration Language) 형식을 사용한다.

```hcl
# policy/app-backend.hcl
path "secret/data/myapp/*" {
  capabilities = ["read"]
}

path "database/creds/myapp-role" {
  capabilities = ["read"]
}

path "auth/token/renew-self" {
  capabilities = ["update"]
}
```

최소 권한 원칙(Principle of Least Privilege)에 따라 각 애플리케이션이 필요한 경로에만 접근할 수 있도록 정책을 세분화해야 한다.

### Lease와 자동 갱신

Vault가 발급하는 동적 시크릿에는 모두 Lease가 붙는다. TTL이 만료되면 시크릿은 자동으로 폐기된다. 애플리케이션은 Lease를 주기적으로 갱신(renew)하거나, TTL 내에 새로운 시크릿을 재발급받아야 한다.

---

## 실전 예제

### 1. Vault 설치 및 초기 설정 (Docker)

```bash
# 개발 환경용 Vault 서버 실행
docker run -d \
  --name vault-dev \
  -p 8200:8200 \
  -e VAULT_DEV_ROOT_TOKEN_ID=root \
  hashicorp/vault:1.15

export VAULT_ADDR='http://127.0.0.1:8200'
export VAULT_TOKEN='root'

# KV v2 시크릿 엔진 활성화
vault secrets enable -path=secret kv-v2

# 샘플 시크릿 저장
vault kv put secret/myapp/config \
  db.username=appuser \
  db.password=supersecret \
  api.key=abc123
```

### 2. Database Secret Engine 설정

동적 DB 계정 발급은 Vault의 핵심 기능이다. PostgreSQL 예제로 설명한다.

```bash
# Database 엔진 활성화
vault secrets enable database

# PostgreSQL 연결 설정
vault write database/config/myapp-postgres \
  plugin_name=postgresql-database-plugin \
  allowed_roles="myapp-role" \
  connection_url="postgresql://{{username}}:{{password}}@postgres:5432/myapp?sslmode=disable" \
  username="vault_admin" \
  password="vault_admin_password"

# 동적 계정 생성 역할 정의
vault write database/roles/myapp-role \
  db_name=myapp-postgres \
  creation_statements="CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}'; \
    GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO \"{{name}}\";" \
  revocation_statements="DROP ROLE IF EXISTS \"{{name}}\";" \
  default_ttl="1h" \
  max_ttl="24h"

# 동적 자격증명 발급 테스트
vault read database/creds/myapp-role
```

발급된 자격증명의 TTL이 만료되면 Vault가 자동으로 해당 DB 계정을 삭제한다.

### 3. AppRole 인증 설정

```bash
# AppRole Auth Method 활성화
vault auth enable approle

# 역할 생성
vault write auth/approle/role/myapp \
  token_policies="app-backend" \
  token_ttl=1h \
  token_max_ttl=4h \
  secret_id_ttl=24h

# Role ID와 Secret ID 발급
vault read auth/approle/role/myapp/role-id
vault write -f auth/approle/role/myapp/secret-id
```

### 4. Spring Boot 연동

**의존성 추가 (build.gradle)**

```groovy
dependencies {
    implementation 'org.springframework.cloud:spring-cloud-starter-vault-config:4.1.0'
    implementation 'org.springframework.vault:spring-vault-core:3.1.0'
}
```

**bootstrap.yml 설정**

```yaml
spring:
  application:
    name: myapp
  cloud:
    vault:
      uri: http://vault:8200
      authentication: APPROLE
      app-role:
        role-id: ${VAULT_ROLE_ID}
        secret-id: ${VAULT_SECRET_ID}
        app-role-path: approle
      kv:
        enabled: true
        backend: secret
        default-context: myapp
      database:
        enabled: true
        role: myapp-role
        backend: database
```

**VaultConfig.java - 동적 갱신 처리**

```java
@Configuration
@EnableScheduling
public class VaultConfig {

    private final VaultTemplate vaultTemplate;
    private final DataSource dataSource;

    public VaultConfig(VaultTemplate vaultTemplate, DataSource dataSource) {
        this.vaultTemplate = vaultTemplate;
        this.dataSource = dataSource;
    }

    @Scheduled(fixedDelayString = "${vault.lease.renew-interval:PT30M}")
    public void renewDatabaseLease() {
        try {
            VaultResponse response = vaultTemplate
                .read("database/creds/myapp-role");

            if (response != null && response.getLeaseId() != null) {
                vaultTemplate.doWithSession(restOperations -> {
                    restOperations.postForObject(
                        "/sys/leases/renew",
                        Map.of("lease_id", response.getLeaseId(), "increment", 3600),
                        VaultResponse.class
                    );
                    return null;
                });
                log.info("Database lease renewed successfully");
            }
        } catch (VaultException e) {
            log.error("Failed to renew database lease", e);
            // 갱신 실패 시 새 자격증명 재발급 로직 트리거
            refreshDatabaseCredentials();
        }
    }

    private void refreshDatabaseCredentials() {
        VaultResponse creds = vaultTemplate.read("database/creds/myapp-role");
        if (creds != null) {
            HikariDataSource hikariDS = (HikariDataSource) dataSource;
            hikariDS.getHikariConfigMXBean()
                .setPassword((String) creds.getData().get("password"));
        }
    }
}
```

**application.yml에서 Vault 시크릿 참조**

```yaml
spring:
  datasource:
    url: jdbc:postgresql://postgres:5432/myapp
    # username/password는 Vault에서 동적으로 주입됨
  config:
    import: "vault://"

myapp:
  api:
    key: ${api.key}  # secret/myapp/config에서 주입
```

### 5. Kubernetes 환경에서의 Vault Agent Injector

K8s 환경에서는 Vault Agent를 사이드카로 주입하는 방식이 더 일반적이다.

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  template:
    metadata:
      annotations:
        vault.hashicorp.com/agent-inject: "true"
        vault.hashicorp.com/role: "myapp"
        vault.hashicorp.com/agent-inject-secret-config: "secret/data/myapp/config"
        vault.hashicorp.com/agent-inject-template-config: |
          {{- with secret "secret/data/myapp/config" -}}
          export DB_PASSWORD="{{ .Data.data.db.password }}"
          export API_KEY="{{ .Data.data.api.key }}"
          {{- end }}
    spec:
      serviceAccountName: myapp-sa
      containers:
      - name: myapp
        image: myapp:latest
        command: ["/bin/sh", "-c"]
        args: ["source /vault/secrets/config && java -jar app.jar"]
```

---

## 주의사항 및 트레이드오프

### Vault 자체의 가용성 문제

Vault가 다운되면 새 시크릿 발급이 불가능하다. **Vault HA 구성**은 필수다. Raft 스토리지 백엔드를 사용하면 외부 Consul 없이도 HA를 구성할 수 있다.

```bash
# Vault Raft HA 구성 예시 (config.hcl)
storage "raft" {
  path    = "/vault/data"
  node_id = "vault-node-1"
  
  retry_join {
    leader_api_addr = "http://vault-node-2:8200"
  }
}

listener "tcp" {
  address     = "0.0.0.0:8200"
  tls_disable = false
  tls_cert_file = "/etc/vault/tls/vault.crt"
  tls_key_file  = "/etc/vault/tls/vault.key"
}

api_addr     = "https://vault-node-1:8200"
cluster_addr = "https://vault-node-1:8201"
```

### Seal/Unseal 운영 부담

Vault는 재시작 시 Sealed 상태가 된다. Auto Unseal을 반드시 구성해야 한다. AWS KMS, GCP Cloud KMS, Azure Key Vault 등을 활용할 수 있다.

```hcl
seal "awskms" {
  region     = "ap-northeast-2"
  kms_key_id = "arn:aws:kms:ap-northeast-2:123456789:key/your-key-id"
}
```

### 초기 부트스트랩 문제 (Chicken-and-Egg)

AppRole의 `secret_id`를 어떻게 애플리케이션에 최초로 전달할 것인가는 여전히 고민이다. 실무에서 주로 사용하는 패턴은 다음과 같다.

1. **Response Wrapping**: `secret_id`를 단일 사용 토큰으로 래핑하여 CI/CD 파이프라인에서 주입
2. **플랫폼 네이티브 인증**: K8s Service Account, AWS IAM 등을 사용해 초기 인증 문제 자체를 우회
3. **Vault Agent**: 사이드카가 플랫폼 인증으로 토큰을 취득하고 메인 앱에 파일로 제공

### 운영 복잡성 증가

Vault를 도입하면 모니터링, 백업, 버전 관리, 정책 코드화(Policy as Code) 등 관리 포인트가 늘어난다. **Terraform으로 Vault 설정을 코드화**하는 것을 강력히 권장한다.

```hcl
# terraform/vault.tf
resource "vault_policy" "app_backend" {
  name   = "app-backend"
  policy = file("${path.module}/policies/app-backend.hcl")
}

resource "vault_approle_auth_backend_role" "myapp" {
  backend        = "approle"
  role_name      = "myapp"
  token_policies = [vault_policy.app_backend.name]
  token_ttl      = 3600
  token_max_ttl  = 14400
}
```

### 동적 시크릿의 연결 풀 문제

동적 DB 자격증명이 갱신되면 기존 커넥션 풀의 자격증명이 무효화될 수 있다. HikariCP 등 커넥션 풀과의 통합 시 갱신 전략을 명확히 정의해야 한다. TTL을 충분히 길게 설정하거나, Lease 갱신 타이밍을 커넥션 풀 재생성 타이밍과 맞추는 방식을 고려하자.

---

## 정리

HashiCorp Vault는 단순히 "패스워드를 안전하게 저장하는 도구"가 아니다. 시크릿의 **생성, 배포, 갱신, 폐기**를 자동화하는 플랫폼이다.

핵심 가치를 정리하면 다음과 같다.

- **동적 시크릿**: 공유 자격증명 대신 TTL이 있는 임시 계정을 발급하여 침해 반경(blast radius)을 최소화
- **감사 로그**: 누가 언제 어떤 시크릿에 접근했는지 완전히 추적 가능
- **중앙 집중 관리**: 여러 환경의 시크릿을 단일 플레인에서 정책 기반으로 제어
- **자동화 친화적**: CI/CD, K8s, Terraform과 자연스럽게 통합

도입 초기에는 운영 복잡성이 증가하는 것처럼 느껴질 수 있다. 하지만 서비스 규모가 커지고 팀이 성장할수록, 시크릿을 체계적으로 관리하지 않은 기술 부채의 비용이 훨씬 더 크다는 것을 체감하게 된다.

Vault 도입을 고려하고 있다면, 작은 범위(단일 서비스의 KV 시크릿)부터 시작해서 점진적으로 동적 시크릿, Kubernetes 통합, Auto Unseal 순으로 확장해 나가는 접근법을 추천한다.
