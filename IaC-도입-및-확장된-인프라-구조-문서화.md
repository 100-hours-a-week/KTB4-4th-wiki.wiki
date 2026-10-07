## 1. 개요

V2부터 AWS 인프라를 **Terraform 기반 IaC(Infrastructure as Code)** 로 관리한다.

V1은 EC2 + Docker Compose 중심이었지만, V2에서는 ECS Fargate, ALB, RDS, ElastiCache 등 관리 대상이 늘어나고 Dev / Prod 환경이 분리된다.

이에 따라 다음을 목표로 한다.

- AWS 인프라 구성을 코드로 관리하고 변경 이력을 Git에 남긴다.
- Dev / Prod 구성 차이를 최소화하고 반복 재현 가능하게 한다.
- 환경별 리소스와 권한을 격리한다.
- AWS Console을 통한 수동 변경을 최소화한다.

> **Terraform은 인프라의 구조를 관리하고, CD는 애플리케이션 버전을 관리한다.**

---

## 2. 핵심 결정 사항

| 영역 | 결정 |
| --- | --- |
| Terraform 저장소 | Cloud 저장소 |
| Task Definition | Terraform에서 관리 |
| 기존 VPC / IGW / Hosted Zone | Terraform `data`로 참조 |
| Subnet / Route Table | Dev / Prod 각각 Terraform으로 생성 |
| ECS Cluster | `needu-{env}-cluster` |
| 리소스 이름 규칙 | `needu-{env}-{role}` |
| 설정값 저장 | 비밀·비밀이 아닌 환경별 값 모두 Parameter Store 사용 |
| Parameter Store 값 | Terraform은 이름·권한 관리, 실제 값은 사람이 입력 |
| FE 빌드 공통값 | `/needu/common/frontend-build/` |
| 상품 동기화 | AI Catalog Sync가 MySQL을 직접 읽어 수행 |
| AI Catalog Batch | Sync / Import 두 개의 Task Definition으로 분리 |
| Prod Task 수 | FE·BE·AI 최소 2 Task |
| Redis | ElastiCache |
| ALB | Dev / Prod 환경별 분리 |
| 브라우저 `/api/*` 요청 | ALB Listener Rule을 통해 Backend로 전달 |
| ECR | 기존 `need-u/*` 저장소 Import 후 IMMUTABLE 적용 |
| Terraform State | Dev / Prod 환경별 S3 Backend |
| Terraform Lock | S3 Native Lock |
| Prod 초기 도메인 | `v2.needu.gift`에서 검증 후 `needu.gift` 전환 |

---

## 3. 전체 인프라 구조

```text
                         Internet
                            │
                     Internet Gateway (data)
                            │
VPC 10.0.0.0/16 (data, V1 VPC)
│
├── V1 Subnet 10.0.0.0/20
│   └── 기존 V1 운영 환경
│
├── Dev
│   ├── Public Subnet A
│   │   ├── ALB
│   │   ├── Frontend ECS
│   │   ├── Backend ECS
│   │   ├── AI ECS
│   │   ├── AI Catalog Sync Task
│   │   └── AI Catalog Import Task
│   │
│   ├── Public Subnet C
│   │   └── ALB
│   │
│   ├── Private DB Subnet A
│   │   ├── RDS MySQL
│   │   ├── RDS PostgreSQL + pgvector
│   │   └── ElastiCache
│   │
│   └── Private DB Subnet C
│       └── DB Subnet Group
│
└── Prod
    ├── Public Subnet A
    │   ├── ALB
    │   ├── Frontend ECS
    │   ├── Backend ECS
    │   ├── AI ECS
    │   ├── AI Catalog Sync Task
    │   └── AI Catalog Import Task
    │
    ├── Public Subnet C
    │   └── ALB
    │
    ├── Private DB Subnet A
    │   ├── RDS MySQL
    │   ├── RDS PostgreSQL + pgvector
    │   └── ElastiCache
    │
    └── Private DB Subnet C
        └── DB Subnet Group

공용
├── ECR
│   ├── need-u/frontend
│   ├── need-u/backend
│   └── need-u/ai
├── Route 53
├── GitHub OIDC Provider
└── IAM
```

### 3.1 주요 통신 경로

```text
사용자
   │
   ▼
ALB
├── /api/* → Backend
└── 그 외  → Frontend

Frontend Server
   │
   └── BACKEND_API_BASE_URL
          │
          ▼
         ALB
          │
          ▼
       Backend

Backend
├── Service Connect → AI
├── MySQL
└── Redis

AI
├── PostgreSQL
├── Redis
├── Runpod
└── Upstage

AI Catalog Sync
├── MySQL Read
├── PostgreSQL Write
└── S3 Input Write

AI Catalog Import
├── S3 Output Read
├── Upstage
└── PostgreSQL Write
```

---

## 4. Terraform 관리 범위

| 구분 | 리소스 |
| --- | --- |
| **Terraform 생성·관리** | Subnet, Route Table, Security Group, ALB, Target Group, Listener, Listener Rule, ECS Cluster, ECS Service, Task Definition, Service Connect Namespace, Auto Scaling, RDS, DB Subnet Group, ElastiCache, S3, IAM, Parameter Store 이름, CloudWatch Log Group·Alarm, ACM Certificate, Route 53 Record |
| **Import 후 관리** | ECR `need-u/frontend`, `need-u/backend`, `need-u/ai` |
| **`data`로 참조** | VPC, Internet Gateway, Route 53 Hosted Zone, GitHub OIDC Provider |
| **Terraform 외부 관리** | Parameter Store 실제 값 |
| **V1 유지** | V1 EC2, V1 Subnet, V1 CI/CD Role |

### 4.1 기존 공용 리소스

기존 VPC와 Internet Gateway, Route 53 Hosted Zone, GitHub OIDC Provider는 새로 생성하거나 Import하지 않고 `data`로 참조한다.

V1 운영 환경과 Dev / Prod에서 함께 사용하는 공용 리소스이므로 특정 Terraform State가 소유하지 않도록 한다.

```hcl
data "aws_vpc" "main" {
  id = "<existing-vpc-id>"
}

data "aws_internet_gateway" "main" {
  internet_gateway_id = "<existing-internet-gateway-id>"
}

data "aws_route53_zone" "main" {
  name = "needu.gift"
}
```

---

## 5. Terraform 저장소 구조

```text
<Cloud 저장소>/
├── modules/
│   ├── network/
│   ├── security-groups/
│   ├── alb/
│   ├── ecs-cluster/
│   ├── ecs-service/
│   ├── ai-catalog/
│   ├── rds/
│   ├── elasticache/
│   ├── ecr/
│   ├── iam-github-oidc/
│   ├── parameters/
│   └── observability/
│
├── environments/
│   ├── dev/
│   │   ├── backend.tf
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── dev.tfvars
│   │
│   └── prod/
│       ├── backend.tf
│       ├── main.tf
│       ├── variables.tf
│       └── prod.tfvars
│
└── bootstrap/
    └── Terraform State Bucket
```

모듈은 실제 아키텍처 단위로 구성하며, 단일 리소스만 감싸는 불필요하게 얇은 모듈은 만들지 않는다.

---

## 6. Terraform State

Dev와 Prod의 Terraform State를 분리한다.

```text
Dev
└── <dev-terraform-state-bucket>

Prod
└── <prod-terraform-state-bucket>
```

```hcl
terraform {
  backend "s3" {
    bucket       = "<terraform-state-bucket>"
    key          = "terraform.tfstate"
    region       = "ap-northeast-2"
    use_lockfile = true
    encrypt      = true
  }
}
```

State Bucket에는 다음 설정을 적용한다.

- Versioning 활성화
- Encryption 활성화
- Public Access 차단
- S3 Native Lock 사용

공용 Network State는 별도로 두지 않는다.

---

## 7. Terraform 버전 관리

```hcl
terraform {
  required_version = "~> 1.x.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
```

다음 파일은 Git에 포함한다.

```text
.terraform.lock.hcl
```

다음 파일은 Git에서 제외한다.

```text
.terraform/
*.tfstate
*.tfstate.backup
```

GitHub Actions에서도 로컬 개발 환경과 동일한 Terraform 버전을 사용한다.

---

## 8. 네트워크

### 8.1 Subnet

#### Prod

| Subnet | AZ | CIDR |
| --- | --- | --- |
| Public A | ap-northeast-2a | `10.0.16.0/24` |
| Public C | ap-northeast-2c | `10.0.17.0/24` |
| Private DB A | ap-northeast-2a | `10.0.20.0/24` |
| Private DB C | ap-northeast-2c | `10.0.21.0/24` |

#### Dev

| Subnet | AZ | CIDR |
| --- | --- | --- |
| Public A | ap-northeast-2a | `10.0.32.0/24` |
| Public C | ap-northeast-2c | `10.0.33.0/24` |
| Private DB A | ap-northeast-2a | `10.0.36.0/24` |
| Private DB C | ap-northeast-2c | `10.0.37.0/24` |

향후 확장을 위해 `10.0.48.0/20` 이후 대역을 남겨둔다.

### 8.2 배치 위치

ECS Task는 **Public Subnet A**에 배치하고 Public IP를 할당한다.

```text
ECS Task
└── Public Subnet A
    └── Public IP
```

NAT Gateway는 사용하지 않는다.

ALB는 Public A와 Public C 두 Subnet에 배치한다.

```text
ALB
├── Public Subnet A
└── Public Subnet C
```

DB Subnet Group은 Private DB A와 Private DB C를 사용한다.

```text
DB Subnet Group
├── Private DB A
└── Private DB C
```

실제 RDS Instance는 Single-AZ로 AZ-A에 배치한다.

---

## 9. 환경 격리

Dev와 Prod는 동일 VPC를 사용하지만 내부 리소스를 환경별로 분리한다.

| 계층 | Dev | Prod |
| --- | --- | --- |
| Security Group | `needu-dev-*` | `needu-prod-*` |
| Service Connect Namespace | `needu-dev` | `needu-prod` |
| Parameter Store | `/needu/dev/*` | `/needu/prod/*` |
| IAM | Dev 리소스만 접근 | Prod 리소스만 접근 |
| ALB | Dev ALB | Prod ALB |
| RDS | Dev RDS | Prod RDS |
| ElastiCache | Dev Cluster | Prod Cluster |
| AI Catalog S3 | `<dev-ai-catalog-bucket>` | `<prod-ai-catalog-bucket>` |

Subnet 분리만으로 네트워크 통신이 차단되는 것은 아니므로 실제 접근 제어는 Security Group과 IAM으로 수행한다.

---

## 10. Security Group

| Security Group | Ingress |
| --- | --- |
| `needu-{env}-alb-sg` | 443 ← Internet |
| `needu-{env}-frontend-sg` | 3000 ← ALB |
| `needu-{env}-backend-sg` | 8080 ← ALB |
| `needu-{env}-ai-sg` | 8000 ← Backend |
| `needu-{env}-ai-catalog-sync-sg` | 없음 |
| `needu-{env}-ai-catalog-import-sg` | 없음 |
| `needu-{env}-mysql-sg` | 3306 ← Backend, AI Catalog Sync |
| `needu-{env}-postgres-sg` | 5432 ← AI, AI Catalog Sync, AI Catalog Import |
| `needu-{env}-redis-sg` | 6379 ← Backend, AI |

앱과 Batch Security Group의 Egress는 명시적으로 설정한다.

초기에는 전체 Egress를 허용하고 이후 필요한 대상만 제한한다.

대표적인 외부 통신 대상은 다음과 같다.

- ECR
- Parameter Store
- CloudWatch
- S3
- Kakao API
- Runpod
- Upstage

AI Catalog Import는 MySQL에 접근하지 않는다.

V1 → Dev 데이터 복사 시에만 Terraform 변수를 통해 V1 EC2 → Dev RDS 접근을 임시 허용한다.

---

## 11. 도메인·TLS·ALB

| 환경 | Domain |
| --- | --- |
| Dev | `dev.needu.gift` |
| Prod 검증 | `v2.needu.gift` |
| Prod 전환 후 | `needu.gift` |

ACM Certificate는 각 환경 Terraform State에서 관리하고 ALB와 같은 `ap-northeast-2`에 생성한다.

DNS Validation CNAME은 인증서 자동 갱신을 위해 유지한다.

### 11.1 ALB Routing

브라우저의 `/api/*` 요청은 Backend Target Group으로 전달하고 나머지 요청은 Frontend Target Group으로 전달한다.

```text
ALB

/api/*
   └── Backend Target Group

그 외
   └── Frontend Target Group
```

```hcl
resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.main.arn
  port              = 443
  protocol          = "HTTPS"
  certificate_arn   = aws_acm_certificate.main.arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.frontend.arn
  }
}

resource "aws_lb_listener_rule" "backend_api" {
  listener_arn = aws_lb_listener.https.arn
  priority     = 10

  action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.backend.arn
  }

  condition {
    path_pattern {
      values = ["/api/*"]
    }
  }
}
```

Fargate는 `awsvpc` Network Mode를 사용하므로 Target Group은 다음과 같이 설정한다.

```text
target_type = "ip"
```

---

## 12. ECS

### 12.1 서비스 구성

| 서비스 | Dev | Prod 최소 | Prod 최대 | 사양 |
| --- | ---: | ---: | --- | --- |
| Frontend | 1 | 2 | 부하 테스트 후 결정 | 0.5 vCPU / 1GB |
| Backend | 1 | 2 | 부하 테스트 후 결정 | 1 vCPU / 2GB |
| AI | 1 | 2 | 부하 테스트 후 결정 | 1 vCPU / 2GB |

Prod 최대 Task 수는 부하 테스트 후 확정한다.

Dev에서 다중 Task 검증이 필요한 경우 Console에서 직접 변경하지 않고 `dev.tfvars`의 Auto Scaling 최소값을 수정하여 적용한다.

### 12.2 Task Definition 관리

Task Definition의 원본은 Terraform에서 관리한다.

관리 대상은 다음과 같다.

- CPU
- Memory
- Task Role
- Task Execution Role
- Port Mapping
- Environment / Secret
- CloudWatch Logging
- Parameter Store Reference
- 초기 Docker Image

```text
Terraform
   │
   ▼
Task Definition 기본 Revision

GitHub Actions CD
   │
   ▼
현재 Task Definition 조회
   │
   ▼
Docker Image SHA만 변경
   │
   ▼
새 Task Definition Revision 등록
   │
   ▼
ECS Service Update
```

앱 저장소에는 별도의 Task Definition JSON Template을 두지 않는다.

실제 AWS에 등록된 Task Definition을 기준으로 CD가 이미지만 변경한다.

### 12.3 Terraform Lifecycle

```hcl
lifecycle {
  ignore_changes = [
    desired_count,
    task_definition
  ]
}
```

| 속성 | 이유 |
| --- | --- |
| `desired_count` | Auto Scaling이 변경 |
| `task_definition` | CD가 배포할 때마다 새로운 Revision으로 변경 |

`ignore_changes`는 위 두 속성에만 적용한다.

CPU / Memory를 Terraform에서 변경하면 다음 애플리케이션 배포 시 새로운 Task Definition에 반영한다.

즉시 적용이 필요한 경우 현재 Image SHA를 사용해 다시 배포한다.

---

## 13. Service Connect

환경별 Namespace를 분리한다.

```text
Dev
└── needu-dev

Prod
└── needu-prod
```

Backend는 Service Connect를 통해 AI를 호출한다.

```text
Backend
   │
   ▼
http://ai-server:8000
   │
   ▼
AI Service
```

AI Port Mapping에는 다음 값을 설정한다.

```text
appProtocol = "http"
```

이를 통해 Service Connect HTTP Metric을 수집한다.

---

## 14. RDS

### 14.1 구성

| 항목 | Dev | Prod |
| --- | --- | --- |
| MySQL | 작은 사양 | `db.t4g.medium`, gp3 50GiB |
| PostgreSQL + pgvector | 작은 사양 | `db.t4g.small`, gp3 20GB |
| 배치 | Single-AZ, AZ-A | Single-AZ, AZ-A |
| 삭제 방지 | OFF | `deletion_protection` + `prevent_destroy` |
| Backup | ON, 짧은 보존 | ON |
| Public Access | OFF | OFF |

Dev와 Prod에서 다음 조건은 동일하게 유지한다.

- DB Engine
- Engine Version
- pgvector Version
- DB Parameter

PostgreSQL은 `pgvector 0.8.1`을 지원하는 동일 Engine Version을 사용한다.

DB Subnet Group은 Private DB A와 Private DB C를 포함한다.

---

## 15. ElastiCache

Dev와 Prod 각각 별도의 ElastiCache Cluster를 사용한다.

```text
Dev
└── Dev ElastiCache

Prod
└── Prod ElastiCache
```

Redis 사용 범위는 다음과 같다.

- Kakao OAuth State
- AI 대화방 Session
- Rate Limit
- Redis Pub/Sub

초기에는 단일 Node로 구성한다.

단일 Node 장애 시 데이터 손실이 발생할 수 있으므로 애플리케이션은 Redis 데이터가 유실되는 상황을 고려한다.

---

## 16. Parameter Store

### 16.1 관리 원칙

환경별 설정값은 Parameter Store에 저장한다.

비밀 값뿐 아니라 환경에 따라 달라지는 일반 설정값도 동일하게 관리한다.

Terraform은 다음을 관리한다.

- Parameter 이름
- Parameter 경로
- IAM 접근 권한

실제 값은 Terraform으로 관리하지 않고 사람이 입력한다.

이렇게 구성하여 비밀 값이 Terraform State에 저장되지 않도록 한다.

### 16.2 경로

```text
/needu/common/frontend-build/
├── NEXT_PUBLIC_SENTRY_DSN
├── SENTRY_ORG
├── SENTRY_PROJECT
└── SENTRY_AUTH_TOKEN


/needu/{env}/frontend/
├── BACKEND_API_BASE_URL
└── SENTRY_ENVIRONMENT


/needu/{env}/backend/
└── Backend 환경변수


/needu/{env}/ai/
└── AI API 환경변수


/needu/{env}/ai-catalog/
└── Catalog Sync / Import 환경변수
```

Parameter 이름은 애플리케이션이 실제로 읽는 환경변수 이름과 동일하게 사용한다.

### 16.3 FE 런타임 값

| 설정 | Dev | Prod 전환 전 | Prod 전환 후 |
| --- | --- | --- | --- |
| `BACKEND_API_BASE_URL` | `https://dev.needu.gift/api` | `https://v2.needu.gift/api` | `https://needu.gift/api` |
| `SENTRY_ENVIRONMENT` | `development` | `production` | `production` |

### 16.4 ECS 주입

ECS Task Definition의 `secrets`를 통해 Parameter를 Container에 주입한다.

Task Execution Role에는 다음 권한을 부여한다.

```text
ssm:GetParameters
```

Customer Managed KMS Key를 사용하는 경우 다음 권한도 추가한다.

```text
kms:Decrypt
```

Parameter 값은 Container가 시작될 때 주입되므로 값을 변경한 경우 서비스를 재배포한다.

### 16.5 Terraform Parameter 생성

```hcl
resource "aws_ssm_parameter" "backend" {
  for_each = toset(var.backend_parameter_names)

  name  = "/needu/${var.environment}/backend/${each.value}"
  type  = "SecureString"
  value = "CHANGE_ME"

  lifecycle {
    ignore_changes = [value]
  }
}
```

Terraform이 Placeholder 값으로 Parameter를 생성한 뒤 실제 값을 사람이 변경한다.

이후 Terraform은 `value` 변경을 무시한다.

---

## 17. ECR

V1에서 사용하던 다음 Repository를 그대로 사용한다.

```text
need-u/frontend
need-u/backend
need-u/ai
```

Terraform으로 Import하여 이후 설정을 관리한다.

| 항목 | 정책 |
| --- | --- |
| Image Tag | Git Commit SHA |
| `latest` | 사용하지 않음 |
| Tag Mutability | IMMUTABLE |
| Image 정리 | Lifecycle Policy |

```hcl
import {
  to = aws_ecr_repository.backend
  id = "need-u/backend"
}

resource "aws_ecr_repository" "backend" {
  name                 = "need-u/backend"
  image_tag_mutability = "IMMUTABLE"
}
```

Import 후 Terraform Plan을 통해 기존 설정과 코드의 차이를 확인한다.

MUTABLE → IMMUTABLE 변경은 의도된 변경으로 적용한다.

---

## 18. AI Catalog Batch

AI Catalog 작업은 사용자 요청을 처리하는 AI Service와 분리한다.

전체 흐름은 다음과 같다.

```text
[1단계 AWS]

Catalog Sync Task
   │
   ├── MySQL 상품 조회
   ├── PostgreSQL Catalog 동기화
   └── 설명 생성 대상 → S3 Input
                          │
                          ▼
[2단계 Local]

AI 팀원 Mac
   │
   ├── S3 Input Download
   ├── Local Model 실행
   └── S3 Output Upload
                          │
                          ▼
[3단계 AWS]

Catalog Import Task
   │
   ├── S3 Output Read
   ├── Upstage Embedding
   └── PostgreSQL 저장
```

---

## 19. AI Catalog S3

환경별 Bucket을 구성한다.

```text
Dev
└── <dev-ai-catalog-bucket>

Prod
└── <prod-ai-catalog-bucket>
```

```hcl
resource "aws_s3_bucket" "ai_catalog" {
  bucket = "<ai-catalog-bucket>"
}

resource "aws_s3_bucket_public_access_block" "ai_catalog" {
  bucket = aws_s3_bucket.ai_catalog.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_versioning" "ai_catalog" {
  bucket = aws_s3_bucket.ai_catalog.id

  versioning_configuration {
    status = "Enabled"
  }
}
```

Job별 Object 구조는 다음과 같다.

```text
jobs/
└── <job_id>/
    ├── input/
    │   └── products.json
    │
    └── output/
        └── enriched-products.json
```

`job_id`는 1단계 실행 시 자동 생성한다.

---

## 20. AI Catalog Task

### 20.1 Catalog Sync

| 항목 | 설정 |
| --- | --- |
| Task Definition | `needu-{env}-ai-catalog-sync` |
| Image | AI Service와 동일한 Image |
| S3 | `jobs/*/input/*` Write |
| MySQL | Read |
| PostgreSQL | Write |
| Log Group | `/needu/{env}/ai-catalog-sync` |

### 20.2 Catalog Import

| 항목 | 설정 |
| --- | --- |
| Task Definition | `needu-{env}-ai-catalog-import` |
| Image | AI Service와 동일한 Image |
| S3 | `jobs/*/output/*` Read |
| PostgreSQL | Write |
| 외부 통신 | Upstage |
| Log Group | `/needu/{env}/ai-catalog-import` |

### 20.3 Task Role

Catalog Sync:

```hcl
resource "aws_iam_role_policy" "catalog_sync_s3" {
  role = aws_iam_role.catalog_sync.id

  policy = jsonencode({
    Version = "2012-10-17"

    Statement = [{
      Effect   = "Allow"
      Action   = ["s3:PutObject"]
      Resource = ["${aws_s3_bucket.ai_catalog.arn}/jobs/*/input/*"]
    }]
  })
}
```

Catalog Import:

```hcl
resource "aws_iam_role_policy" "catalog_import_s3" {
  role = aws_iam_role.catalog_import.id

  policy = jsonencode({
    Version = "2012-10-17"

    Statement = [{
      Effect   = "Allow"
      Action   = ["s3:GetObject"]
      Resource = ["${aws_s3_bucket.ai_catalog.arn}/jobs/*/output/*"]
    }]
  })
}
```

---

## 21. AI 팀원 Local 접근

AI 팀원의 Mac에서는 DB에 직접 접근하지 않고 S3만 사용한다.

권한은 해당 환경의 Catalog 경로로 제한한다.

```text
S3 Input
└── Read

S3 Output
└── Write
```

사용 경로:

```text
jobs/*/input/*
jobs/*/output/*
```

자격 증명은 임시 자격 증명을 사용한다.

IAM Identity Center 사용이 가능한 경우 SSO 로그인을 사용하고, 그렇지 않은 경우 MFA를 요구하는 Role 전환 방식을 사용한다.

---

## 22. IAM

### 22.1 Task Execution Role / Task Role

| 대상 | Execution Role | Task Role |
| --- | --- | --- |
| Frontend | Parameter Store, ECR, Log | 필요 시 |
| Backend | Parameter Store, ECR, Log | CloudWatch Metric 등 |
| AI | Parameter Store, ECR, Log | 필요 시 |
| Catalog Sync | Parameter Store, ECR, Log | S3 Input Write |
| Catalog Import | Parameter Store, ECR, Log | S3 Output Read |

Execution Role은 Container 실행을 위한 AWS 리소스 접근을 담당한다.

Task Role은 실제 애플리케이션 코드가 AWS API를 호출할 때 사용한다.

### 22.2 GitHub OIDC Role

#### Application Repository

| Role | 대상 | 조건 | 권한 |
| --- | --- | --- | --- |
| CI Role | FE·BE·AI | `dev` Branch | ECR Push, FE 공통 Build Parameter 조회 |
| Dev CD Role | FE·BE·AI | `environment:dev` | Dev Service 배포, Dev Catalog Task 실행 |
| FE Prod CD Role | FE | `environment:production` | Prod FE 배포, Dev FE 조회 |
| BE Prod CD Role | BE | `environment:production` | Prod BE 배포, Dev BE 조회 |
| AI Prod CD Role | AI | `environment:production` | Prod AI 배포, Catalog Task 실행, Dev AI 조회 |

#### Cloud Repository

| Role | 조건 | 권한 |
| --- | --- | --- |
| Terraform Plan Role | `environment:terraform-plan` | Read Only |
| Terraform Dev Role | `environment:dev` | Dev Infrastructure 변경 |
| Terraform Prod Role | `environment:production` | Prod Infrastructure 변경 |

`iam:PassRole`은 해당 Service 또는 Batch Task에서 사용하는 Task Role과 Task Execution Role로 제한한다.

V1 CI/CD Role은 V2 전환이 완료되기 전까지 유지한다.

---

## 23. GitHub OIDC Trust Policy

기존 GitHub OIDC Provider를 참조한다.

```hcl
data "aws_iam_openid_connect_provider" "github" {
  url = "https://token.actions.githubusercontent.com"
}
```

예를 들어 Backend Production CD Role은 다음 GitHub Environment에서만 Assume할 수 있도록 제한한다.

```hcl
data "aws_iam_policy_document" "be_prod_cd_trust" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]

    principals {
      type        = "Federated"
      identifiers = [
        data.aws_iam_openid_connect_provider.github.arn
      ]
    }

    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }

    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:sub"
      values = [
        "repo:<github-org>/<backend-repository>:environment:production"
      ]
    }
  }
}
```

---

## 24. DB Migration

V2 RDS는 Private Network에 있기 때문에 GitHub-hosted Runner나 개발자 노트북에서 직접 접근하지 않는다.

목표 구조는 다음과 같다.

```text
Application Deployment
        │
        ▼
Migration ECS Task
        │
        ├── MySQL Migration
        └── PostgreSQL Migration
        │
        ▼
Migration 성공
        │
        ▼
Application 배포
```

Migration 방식이 준비되기 전에는 V1 EC2를 경유하여 수동 적용한다.

Rolling Deployment에서는 구버전과 신버전이 일정 시간 함께 실행되므로 Schema 변경은 다음 순서를 따른다.

```text
새 구조 추가
   ↓
구·신버전 모두 호환되는 코드 배포
   ↓
데이터 이전
   ↓
기존 구조 삭제
```

---

## 25. V1 → Dev 데이터 복사

V2 Dev 검증을 위해 V1의 상품 데이터와 Catalog 데이터를 복사한다.

사용자 Table은 복사하지 않는다.

```text
V1 EC2
   │
   ├── 상품 데이터
   └── Catalog
        │
        ▼
임시 Security Group Rule
        │
        ▼
V2 Dev RDS
```

접근 허용 여부는 Terraform 변수로 관리한다.

```hcl
enable_v1_db_migration_access = true
```

복사가 끝나면 다시 비활성화한다.

```hcl
enable_v1_db_migration_access = false
```

이 구조는 향후 V1 → V2 Production 데이터 이전 리허설에도 활용한다.

---

## 26. V1 → V2 Production 전환

Production 전환은 다음 순서로 진행한다.

```text
1. V2 Prod Infrastructure 구축
       │
       ▼
   v2.needu.gift

2. V2 Prod 검증
       │
       ▼
3. V1 → V2 데이터 이전
       │
       ▼
4. needu.gift → V2 ALB 전환
       │
       ├── FE BACKEND_API_BASE_URL 변경
       └── Kakao Redirect URI 변경
       │
       ▼
5. V1 EC2 / V1 IAM Role 정리
```

Infrastructure 생성과 실제 Production 전환은 분리한다.

먼저 `v2.needu.gift`에서 V2 환경을 검증한 뒤 데이터 이전을 완료하고 `needu.gift`를 V2로 전환한다.

---

## 27. 운영 규칙

1. AWS Console에서 변경한 내용은 Terraform 코드에도 반영한다.
2. 테스트 목적의 Infrastructure 변경도 `tfvars` → `terraform apply`를 원칙으로 한다.
3. Prod RDS에는 `deletion_protection`과 `prevent_destroy`를 함께 사용한다.
4. Parameter Store 값을 변경한 경우 해당 서비스를 재배포한다.
5. `needu-{env}-{role}` Naming Convention을 변경하면 Application CD도 함께 수정한다.
6. Dev 검증 중에는 `dev` Branch에 새로운 변경을 Merge하지 않는다.

---

## 28. Prod 전환 전 확인 조건

| 확인 항목 | 이유 |
| --- | --- |
| Backend Kakao OAuth State Redis 이전 완료 | Prod Backend가 다중 Task로 실행되므로 Local Memory 사용 시 로그인 상태 불일치 가능 |
| Dev Backend 2 Task 환경에서 Kakao 로그인 검증 | 다중 Task 인증 흐름 검증 |
| Backend / AI Memory State 점검 | Cooldown, 대화 Context 등 Instance Local State 여부 확인 |
| AI Catalog Dev 전체 흐름 검증 | AWS Sync → Mac → AWS Import 전체 과정 검증 |
| CI/CD 검증 완료 | 배포·Rollback·권한 분리 검증 |

---

## 29. 참고 자료

- Terraform data sources  
  https://developer.hashicorp.com/terraform/language/data-sources

- Terraform S3 backend  
  https://developer.hashicorp.com/terraform/language/backend/s3

- Terraform lifecycle  
  https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle

- Amazon ECS CloudWatch 지표 (Service Connect)  
  https://docs.aws.amazon.com/AmazonECS/latest/developerguide/available-metrics.html

- ACM DNS 검증  
  https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html
