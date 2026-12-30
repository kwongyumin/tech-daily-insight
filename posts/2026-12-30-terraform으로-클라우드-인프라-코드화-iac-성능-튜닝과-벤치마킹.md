# Terraform으로 클라우드 인프라 코드화 (IaC) — 성능 튜닝과 벤치마킹

## 개요

Terraform 기초 사용법과 기본 리소스 선언 방식은 이미 익숙할 것이다. 이번 글에서는 한 발 더 나아가, **Terraform 실행 자체의 속도 병목**, **State 관리의 성능 한계**, 그리고 **대규모 인프라에서 plan/apply 사이클이 느려지는 근본 원인**을 분석하고 튜닝하는 방법을 다룬다.

수백 개의 리소스를 관리하는 환경에서 `terraform plan`이 10분을 넘어가거나, `apply` 도중 타임아웃이 발생하는 경험을 해본 적 있다면 이 글이 도움이 될 것이다. 단순히 "더 빠르게 실행하는 팁"이 아니라, **병목의 위치를 측정하고 트레이드오프를 인지하면서 최적화하는 접근법**을 중심으로 설명한다.

---

## 핵심 개념: Terraform 성능 병목의 세 가지 축

### 1. API Refresh 병목 (Provider 호출)

`terraform plan`은 기본적으로 State에 기록된 모든 리소스의 **현재 실제 상태를 API로 조회**한다. 리소스가 500개라면 최소 500번의 외부 API 호출이 발생한다. AWS, GCP 등 클라우드 Provider는 대부분 초당 요청 한도(Rate Limit)를 갖고 있으며, 이 지점이 가장 흔한 병목이다.

```
[Diagnosis]
terraform plan 실행 후 로그에서 아래 패턴이 반복된다면 Rate Limit 병목:

│ Error: reading EC2 Instance (i-0abc123): throttling: 
│ Rate exceeded
```

### 2. State 파일 크기와 Backend I/O

Remote Backend(S3, GCS, Terraform Cloud 등)에 저장되는 `terraform.tfstate`는 JSON 파일이다. 리소스 수가 늘수록 파일 크기가 수 MB~수십 MB에 달하며, **plan 실행마다 전체 파일을 읽고 쓰는** 구조다. State Lock/Unlock 과정의 지연도 CI/CD 파이프라인에서 체감 성능에 영향을 준다.

### 3. 모듈 그래프 복잡도

Terraform은 리소스 간 의존성을 DAG(Directed Acyclic Graph)로 구성한다. 모듈이 깊게 중첩되거나 `depends_on`이 과도하게 사용되면, 병렬 실행 가능한 리소스가 직렬로 묶여 전체 실행 시간이 선형적으로 증가한다.

---

## 실전 예제

### 예제 1: `-parallelism` 플래그 튜닝과 벤치마킹

Terraform은 기본적으로 `parallelism=10`으로 동시에 10개의 리소스를 처리한다. 이 값을 조정하면 성능이 달라지는데, **무조건 높인다고 좋은 것이 아니다.**

```bash
# 기준선 측정 (parallelism=10, 기본값)
time terraform apply -auto-approve -parallelism=10

# 병렬도 증가 테스트
time terraform apply -auto-approve -parallelism=20
time terraform apply -auto-approve -parallelism=30

# parallelism=20 이후 AWS Rate Limit 오류 빈발 시 오히려 재시도로 인해 느려짐
```

실제 측정 시 고려해야 할 지표:

| parallelism | 실행 시간 | API 에러 발생 | 비고 |
|-------------|----------|--------------|------|
| 10 (기본)   | 8분 20초  | 없음         | 안정적 |
| 20          | 5분 10초  | 간헐적       | 재시도 포함 |
| 30          | 6분 40초  | 빈번         | 재시도 오버헤드 |

> **결론**: Provider Rate Limit 임계값을 초과하는 parallelism은 오히려 역효과다. 환경별로 측정 후 결정하되, 보통 15~20이 AWS 환경에서 현실적인 상한선이다.

---

### 예제 2: `-refresh=false`와 `-refresh-only`의 전략적 활용

모든 plan이 full refresh를 필요로 하지는 않는다. 드리프트 감지가 목적이 아닌 **코드 변경 반영만이 목적**이라면 refresh를 건너뛸 수 있다.

```bash
# Refresh 없이 plan (State 기반으로만 diff 계산)
terraform plan -refresh=false

# 실행 시간 비교 예시 (리소스 300개 환경 기준)
# -refresh=true  (기본): ~7분
# -refresh=false         : ~45초
```

단, 이 접근법은 **State와 실제 인프라가 일치한다는 전제**가 필요하다. 운영 중 수동 변경이 발생하는 환경에서는 위험하다. CI/CD에서의 권장 패턴:

```yaml
# GitHub Actions 예시
jobs:
  plan:
    steps:
      - name: Terraform Plan (fast, no refresh)
        run: terraform plan -refresh=false -out=tfplan
        # 주기적 드리프트 감지는 별도 스케줄 잡으로 분리
      
  drift-detection:
    # 매일 1회 full refresh로 드리프트 감지
    schedule:
      - cron: '0 2 * * *'
    steps:
      - name: Terraform Refresh Only
        run: terraform apply -refresh-only -auto-approve
```

---

### 예제 3: State 분리를 통한 선형 확장

단일 State 파일에 수백~수천 개의 리소스를 넣으면 plan 시간이 리소스 수에 거의 비례하여 증가한다. **Workspace 또는 디렉터리 단위 State 분리**가 핵심 튜닝 포인트다.

```hcl
# 나쁜 예: 모든 환경을 하나의 루트 모듈에서 관리
# root/
#   main.tf  ← VPC, EKS, RDS, ElastiCache, IAM 모두 포함
#   (plan 시간: 15분+)

# 좋은 예: 레이어별 State 분리
# infra/
#   network/      ← VPC, Subnet, Security Group
#   compute/      ← EKS, EC2
#   data/         ← RDS, ElastiCache
#   iam/          ← Role, Policy
```

레이어 간 참조는 `terraform_remote_state` 또는 SSM Parameter Store를 활용한다:

```hcl
# compute/main.tf
data "terraform_remote_state" "network" {
  backend = "s3"
  config = {
    bucket = "my-tfstate-bucket"
    key    = "network/terraform.tfstate"
    region = "ap-northeast-2"
  }
}

resource "aws_eks_cluster" "main" {
  name     = "prod-cluster"
  role_arn = aws_iam_role.eks.arn

  vpc_config {
    subnet_ids = data.terraform_remote_state.network.outputs.private_subnet_ids
  }
}
```

이 구조에서 각 레이어의 plan 시간은 독립적으로 측정 및 최적화할 수 있다.

---

### 예제 4: Provider 병렬 초기화 최적화

여러 Provider(AWS, Kubernetes, Helm 등)를 동시에 사용하는 경우 `required_providers` 블록과 초기화 순서가 성능에 영향을 준다.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.0"
    }
  }
  
  # Backend 설정에서 불필요한 잠금 대기 최소화
  backend "s3" {
    bucket         = "my-tfstate-bucket"
    key            = "prod/terraform.tfstate"
    region         = "ap-northeast-2"
    dynamodb_table = "terraform-locks"
    
    # 대용량 State의 경우 압축 고려
    encrypt = true
  }
}

# Provider alias를 활용한 멀티 리전 병렬 처리
provider "aws" {
  alias  = "seoul"
  region = "ap-northeast-2"
}

provider "aws" {
  alias  = "virginia"
  region = "us-east-1"
}
```

---

### 예제 5: `terraform graph`로 의존성 병목 시각화

```bash
# 의존성 그래프 생성 및 시각화
terraform graph | dot -Tsvg > graph.svg

# 특정 리소스의 의존 depth 분석
terraform graph | grep "aws_security_group" 
```

`depends_on`을 과도하게 사용하는 패턴은 의존성 체인을 직렬화시킨다:

```hcl
# 나쁜 예: 불필요한 명시적 의존성
resource "aws_instance" "web" {
  # ...
  depends_on = [
    aws_vpc.main,           # 실제로 subnet을 통해 이미 암묵적 의존
    aws_internet_gateway.main,  # 불필요
    aws_route_table.main,       # 불필요
  ]
}

# 좋은 예: 필요한 경우만 명시적 의존성 사용
resource "aws_instance" "web" {
  subnet_id = aws_subnet.public.id  # 암묵적 의존으로 충분
  # depends_on 제거 → 병렬 실행 가능 범위 증가
}
```

---

## 주의사항 및 트레이드오프

### 1. `-refresh=false`는 양날의 검

Fast plan의 대가로 **드리프트 감지를 포기**한다. 운영팀의 콘솔 직접 변경, 타 자동화 도구와의 충돌 등으로 State 불일치가 쌓이면, 나중에 refresh 시 대규모 변경 감지로 인한 의도치 않은 destroy가 발생할 수 있다. **반드시 주기적인 refresh-only 실행을 병행**해야 한다.

### 2. State 분리의 운영 복잡도

레이어별 State 분리는 성능을 획기적으로 개선하지만, **레이어 간 의존성 관리가 명시적**이어야 한다. `terraform_remote_state`의 output이 변경될 때 하위 레이어의 plan을 순서대로 실행해야 하며, 이를 자동화하지 않으면 운영 실수가 발생한다. Terragrunt 같은 도구로 의존성 순서를 선언적으로 관리하는 것을 권장한다.

```bash
# Terragrunt로 의존 레이어 포함 일괄 plan
terragrunt run-all plan --terragrunt-working-dir ./infra
```

### 3. parallelism 증가와 클라우드 비용

병렬 생성 속도를 높이면 **짧은 시간에 많은 리소스가 동시에 프로비저닝**된다. 비용 모니터링 알림 임계값을 조정하지 않으면 의도치 않은 비용 스파이크 알림이 발생할 수 있다. 특히 비용 최적화 환경에서는 parallelism을 낮춰 점진적 프로비저닝을 선택하는 것이 운영상 유리할 수 있다.

### 4. DynamoDB Lock 테이블 성능

State Lock에 DynamoDB를 사용하는 경우, 기본 On-Demand 모드는 대부분 충분하지만, **여러 팀이 동시에 많은 Workspace를 운영**하는 환경에서는 Lock 대기가 파이프라인 병목이 될 수 있다. Lock 대기 시간을 CloudWatch로 측정하고, 필요시 Provisioned Capacity를 고려한다.

---

## 정리

Terraform 성능 튜닝은 "빠르게 실행하기" 이전에 **어디서 왜 느린지를 측정하는 것**에서 시작한다.

| 병목 원인 | 측정 방법 | 튜닝 방법 | 트레이드오프 |
|-----------|----------|----------|-------------|
| API Rate Limit | 로그의 throttling 에러 빈도 | parallelism 조정 | 너무 높이면 역효과 |
| Full Refresh 비용 | plan 실행 시간 측정 | `-refresh=false` 활용 | 드리프트 감지 불가 |
| State 파일 크기 | tfstate 파일 크기 모니터링 | 레이어별 State 분리 | 운영 복잡도 증가 |
| 의존성 직렬화 | `terraform graph` 시각화 | 불필요한 `depends_on` 제거 | 주의 깊은 검토 필요 |

가장 효과적인 접근 순서는 다음과 같다:

1. **현재 상태 측정**: plan/apply 단계별 시간 기록
2. **병목 식별**: 로그와 그래프로 원인 파악
3. **단일 변수 튜닝**: 한 번에 하나씩 변경하고 재측정
4. **트레이드오프 문서화**: 팀 전체가 선택의 맥락을 이해하도록 기록

Terraform은 선언적 도구지만, 그 실행 성능은 **측정 기반의 반복적 개선**으로만 최적화할 수 있다.
