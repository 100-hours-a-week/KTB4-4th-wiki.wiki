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
| Terraform 구성 단위 | `bootstrap` / `shared` / `dev` / `prod` 4개 State |
| Task Definition | Terraform에서 관리 |
| 기존 VPC / IGW / Hosted Zone | Terraform `data`로 참조 |
| Dev·Prod 공용 리소스 | `shared` State에서 관리 (ECR, CI Role, FE 공통 Parameter) |
| Terraform 운영 기반 | `bootstrap` State에서 관리 (State Bucket, Terraform Role) |
| Subnet / Route Table | Dev / Prod 각각 Terraform으로 생성 |
| ECS Cluster | `needu-{env}-cluster` |
| 리소스 이름 규칙 | `needu-{env}-{role}` |
| 설정값 저장 | 비밀·비밀이 아닌 환경별 값 모두 Parameter Store 사용 |
| Parameter Store 값 | Terraform은 이름·권한 관리, 실제 값은 사람이 입력 |
| FE 빌드 공통값 | `/needu/common/frontend-build/` (`shared`) |
| 상품 동기화 | AI Catalog Sync가 MySQL을 직접 읽어 수행 |
| AI Catalog Batch | Sync / Import 두 개의 Task Definition으로 분리 |
| Prod Task 수 | FE·BE·AI 최소 2 Task |
| Redis | ElastiCache |
| ALB | Dev / Prod 환경별 분리 |
| 브라우저 `/api/*` 요청 | ALB Listener Rule을 통해 Backend로 전달 |
| ECR | 기존 `need-u/*` 저장소를 `shared`로 Import 후 IMMUTABLE 적용 |
| Terraform State | State별 전용 S3 Bucket, S3 Native Lock |
| 적용 순서 | `bootstrap`(로컬) → `shared` → `dev` → `prod` |
| Prod 초기 도메인 | `v2.needu.gift`에서 검증 후 `needu.gift` 전환 |

---

## 3. 전체 인프라 구조

```
                         Internet
                            │
                     Internet Gateway (data)
                            │
VPC 10.0.0.0/16 (data, V1 VPC)
│
├── V1 Subnet 10.0.0.0/20
│   └── 기존 V1 운영 환경
│
├── Dev (dev State)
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
└── Prod (prod State)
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

공용 (shared State)
├── ECR
│   ├── need-u/frontend
│   ├── need-u/backend
│   └── need-u/ai
├── CI Role
└── /needu/common/frontend-build/

Terraform 운영 기반 (bootstrap State)
├── Terraform State Bucket (bootstrap, shared, dev, prod)
└── Terraform Role (Plan, Dev, Prod)

참조만 (data)
├── VPC, Internet Gateway
├── Route 53 Hosted Zone
└── GitHub OIDC Provider
```

---

## 4. Terraform 관리 범위

### 4.1 리소스 분류

| 구분 | 리소스 | State |
| --- | --- | --- |
| **환경별 생성·관리** | Subnet, Route Table, Security Group, ALB, Target Group, Listener, Listener Rule, ECS Cluster, ECS Service, Task Definition, Service Connect Namespace, Auto Scaling, RDS, DB Subnet Group, ElastiCache, AI Catalog S3, Task Role·Execution Role, CD Role, AI 팀원 S3 권한, 환경별 Parameter Store 이름, CloudWatch Log Group·Alarm, ACM Certificate, Route 53 Record | `dev` / `prod` |
| **공용 생성·관리** | CI Role, `/needu/common/frontend-build/` Parameter 이름 | `shared` |
| **공용 Import 후 관리** | ECR `need-u/frontend`, `need-u/backend`, `need-u/ai` | `shared` |
| **Terraform 운영 기반** | Terraform State Bucket, Terraform Role (Plan·Dev·Prod) | `bootstrap` |
| **`data`로 참조** | VPC, Internet Gateway, Route 53 Hosted Zone, GitHub OIDC Provider | 없음 |
| **Terraform 외부 관리** | Parameter Store 실제 값 | 없음 |
| **V1 유지** | V1 EC2, V1 Subnet, V1 CI/CD Role | 없음 |

> 하나의 리소스는 **하나의 State에만** 기록한다. 같은 리소스를 두 State에서 관리하면 서로 다른 설정으로 같은 리소스를 바꾸려 하거나 "이미 존재" 오류가 발생한다.

### 4.2 기존 공용 리소스 (`data` 참조)

기존 VPC와 Internet Gateway, Route 53 Hosted Zone, GitHub OIDC Provider는 새로 생성하거나 Import하지 않고 `data`로 참조한다.

- V1 운영 환경이 사용 중이므로 Terraform 변경 위험을 차단한다.
- V1·Dev·Prod가 함께 사용하므로 특정 State가 소유하지 않도록 한다.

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

data "aws_iam_openid_connect_provider" "github" {
  url = "https://token.actions.githubusercontent.com"
}
```

### 4.3 V2 공용 리소스 (`shared`)

V2에서 새로 관리하는 리소스 중 Dev·Prod가 함께 사용하는 것은 `shared` State에서 관리한다.

| 리소스 | 함께 사용하는 이유 |
| --- | --- |
| ECR `need-u/*` | 이미지를 한 번 빌드해 Dev·Prod가 같은 저장소에서 사용 |
| CI Role | `dev` push에서 이미지를 올리는 Role, 환경 구분 없음 |
| `/needu/common/frontend-build/` | FE 빌드 공통값, 환경 구분 없음 |

특정 환경 State에서 관리하지 않고 공용 State로 분리하여 **소유권과 변경 관리**를 명확히 한다.

Dev·Prod는 공용 리소스를 **이름으로 찾아 `data`로 읽기만** 한다. 다른 State 파일을 직접 읽는 방식(`terraform_remote_state`)은 State 구조에 의존하게 되므로 사용하지 않는다.

```hcl
# environments/dev/main.tf
data "aws_ecr_repository" "backend" {
  name = "need-u/backend"
}
```

### 4.4 Terraform 운영 기반 (`bootstrap`)

Terraform을 실행하기 위해 **먼저 존재해야 하는** 리소스는 `bootstrap`에서 관리한다.

| 리소스 | `bootstrap`에 두는 이유 |
| --- | --- |
| Terraform State Bucket | 다른 State를 보관할 장소이므로 다른 State보다 먼저 있어야 함 |
| Terraform Role (Plan·Dev·Prod) | Terraform 파이프라인이 이 Role로 AWS에 접근하므로 파이프라인보다 먼저 있어야 함 |

`bootstrap`은 최초 구성 이후 변경이 드물고, Terraform Role 자체를 만들기 때문에 파이프라인이 아니라 **Cloud 팀이 로컬에서** 적용한다.

`shared`는 운영 중에도 변경될 수 있으므로 `bootstrap`과 분리하여 파이프라인으로 적용한다.

---

## 5. Terraform 저장소 구조

```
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
├── bootstrap/                  # 로컬 적용, 최초 1회 + 드문 변경
│   ├── backend.tf              # 최초 apply 후 S3 backend 설정 추가
│   ├── main.tf                 # State Bucket 4개, Terraform Role
│   └── variables.tf
│
└── environments/
    ├── shared/                 # 파이프라인 적용 (승인)
    │   ├── backend.tf
    │   ├── main.tf             # ECR, CI Role, 공통 Parameter
    │   ├── variables.tf
    │   └── shared.tfvars
    │
    ├── dev/                    # 파이프라인 적용 (자동)
    │   ├── backend.tf
    │   ├── main.tf
    │   ├── variables.tf
    │   └── dev.tfvars
    │
    └── prod/                   # 파이프라인 적용 (승인)
        ├── backend.tf
        ├── main.tf
        ├── variables.tf
        └── prod.tfvars
```

- `modules/`: 재사용 부품. 실제 아키텍처 단위로 구성하며, 단일 리소스만 감싸는 얇은 모듈은 만들지 않는다.
- `environments/`: 모듈을 조립해 실제 리소스를 만드는 곳. 폴더마다 자기 State를 가진다.
- Dev·Prod는 같은 `main.tf` 구조에 `tfvars` 값만 다르게 넣는다.

### 5.1 모듈 사용처

| 모듈 | 사용하는 State |
| --- | --- |
| `ecr/` | `shared` |
| `parameters/`, `iam-github-oidc/` | `shared` (공통 Parameter, CI Role) + `dev`/`prod` (환경별 Parameter, CD Role) |
| 그 외 (`network/`, `alb/`, `ecs-service/` 등) | `dev`/`prod` |

---

## 6. Terraform State

### 6.1 State 구성

State마다 **전용 S3 Bucket**을 사용한다.

| State | Bucket | 적용 주체 |
| --- | --- | --- |
| `bootstrap` | `<bootstrap-state-bucket>` | Cloud 팀 (로컬) |
| `shared` | `<shared-state-bucket>` | 파이프라인 |
| `dev` | `<dev-state-bucket>` | 파이프라인 |
| `prod` | `<prod-state-bucket>` | 파이프라인 |

권한과 설정은 Bucket 단위로 거는 것이 단순하고, 설정 실수의 영향 범위도 Bucket 하나로 제한된다. 같은 Bucket 안에서 경로(prefix)로 나누면 권한 경로 하나만 잘못 적어도 다른 State가 노출될 수 있다.

```hcl
terraform {
  backend "s3" {
    bucket       = "<state-bucket>"
    key          = "terraform.tfstate"
    region       = "ap-northeast-2"
    use_lockfile = true
    encrypt      = true
  }
}
```

모든 State Bucket에는 다음 설정을 적용한다.

- Versioning 활성화
- Encryption 활성화
- Public Access 차단
- S3 Native Lock 사용

### 6.2 `bootstrap` State 위치

`bootstrap`은 State Bucket을 만드는 곳이라, 최초 적용 시점에는 자신의 State를 둘 Bucket이 아직 없다.

```
1. bootstrap State를 로컬에 둔 채 apply
   → State Bucket 4개, Terraform Role 생성

2. backend 설정을 추가하고 State를 이동
   terraform init -migrate-state
   → bootstrap State를 <bootstrap-state-bucket>으로 이동

3. 이후 bootstrap State도 S3에서 관리
```

- 로컬에 계속 두면 작업 PC 분실 시 State가 사라지고, 다른 팀원이 작업할 수 없다.
- `bootstrap` State에는 Terraform Role 정보가 들어 있으므로, 파이프라인이 접근하는 `shared` Bucket에 함께 두지 않고 **전용 Bucket**에 둔다. 이 Bucket은 Cloud 팀원만 접근한다.

---

## 7. Terraform 적용 흐름

### 7.1 적용 순서

```
bootstrap  →  shared  →  dev  →  prod
 (로컬)       (승인)      (자동)   (Dev 검증 후 승인)
```

| State | 적용 방법 | 승인 | Role |
| --- | --- | --- | --- |
| `bootstrap` | Cloud 팀 로컬 | PR 리뷰 | Cloud 팀 개인 권한 |
| `shared` | `main` Merge 후 파이프라인 | Cloud 팀 (`production` Environment) | Terraform Prod Role |
| `dev` | `main` Merge 후 파이프라인 | 없음 | Terraform Dev Role |
| `prod` | Dev 검증 후 파이프라인 | Cloud 팀 (`production` Environment) | Terraform Prod Role |

- `shared`는 Dev·Prod 모두에 영향을 주므로 Prod와 같이 Cloud 팀 승인을 거친다.
- `shared`는 변경이 드물기 때문에 초기에는 별도 Role 없이 **Terraform Prod Role**이 함께 관리한다.
- `shared` 변경이 잦아지거나 관리 주체가 분리되면 Terraform Shared Role을 추가한다.

### 7.2 PR과 적용

```
[PR]
  fmt, validate (자동, AWS 권한 없음)
  → plan: shared / dev / prod (Cloud 팀 승인 후, 읽기 전용 Plan Role)

[main Merge]
  변경된 폴더에 따라 적용
```

| 변경된 폴더 | PR plan | 적용 |
| --- | --- | --- |
| `environments/shared/` | shared | Shared apply |
| `environments/dev/`, `environments/prod/` | dev, prod | Dev apply → Prod apply |
| `modules/` | shared, dev, prod 모두 | 해당 모듈을 사용하는 State (5.2) |
| `bootstrap/` | 없음 | Cloud 팀 로컬 적용 |

### 7.3 Shared 변경 규칙

`shared`와 `dev`/`prod`를 함께 바꿔야 하는 경우, **`shared` 변경을 별도 PR로 먼저 Merge·적용**한 뒤 `dev`/`prod` 변경 PR을 올린다.

- `dev`/`prod`는 `shared` 리소스를 읽어 사용하므로 `shared`가 먼저 적용되어야 한다.
- 순서를 어기면 `dev` apply가 "리소스 없음" 오류로 **중단**될 뿐 기존 인프라는 변경되지 않는다. `shared` 적용 후 다시 실행한다.
- `shared`와 `dev`/`prod`가 함께 사용하는 모듈(`parameters/`, `iam-github-oidc/`)을 바꾸는 경우에도 같은 순서를 따른다.
- `shared` 변경이 잦아지면 파이프라인에서 순서를 자동 보장하도록 바꾼다.

---

## 8. Terraform 버전 관리

```hcl
terraform {
  required_version = "~> 1.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
```

다음 파일은 Git에 포함한다.

```
.terraform.lock.hcl
```

다음 파일은 Git에서 제외한다.

```
.terraform/
*.tfstate
*.tfstate.backup
```

GitHub Actions에서도 로컬 개발 환경과 동일한 Terraform 버전을 사용한다.

---

## 9. 네트워크

### 9.1 Subnet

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

### 9.2 배치 위치

ECS Task는 **Public Subnet A**에 배치하고 Public IP를 할당한다. NAT Gateway는 사용하지 않는다.

```
ECS Task
└── Public Subnet A
    └── Public IP
```

ALB는 Public A와 Public C 두 Subnet에 배치한다.

```
ALB
├── Public Subnet A
└── Public Subnet C
```

DB Subnet Group은 Private DB A와 Private DB C를 사용하고, 실제 RDS Instance는 Single-AZ로 AZ-A에 배치한다.

```
DB Subnet Group
├── Private DB A
└── Private DB C
```

---

## 10. 환경 격리

Dev와 Prod는 동일 VPC를 사용하지만 내부 리소스를 환경별로 분리한다.

| 계층 | Dev | Prod |
| --- | --- | --- |
| Terraform State | `dev` | `prod` |
| Security Group | `needu-dev-*` | `needu-prod-*` |
| Service Connect Namespace | `needu-dev` | `needu-prod` |
| Parameter Store | `/needu/dev/*` | `/needu/prod/*` |
| IAM | Dev 리소스만 접근 | Prod 리소스만 접근 |
| ALB | Dev ALB | Prod ALB |
| ElastiCache | Dev Cluster | Prod Cluster |
| AI Catalog S3 | `<dev-ai-catalog-bucket>` | `<prod-ai-catalog-bucket>` |

Subnet 분리만으로 네트워크 통신이 차단되는 것은 아니므로 실제 접근 제어는 Security Group과 IAM으로 수행한다.

---

## 11. Security Group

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

앱과 Batch Security Group의 Egress는 명시적으로 설정한다. 초기에는 전체 Egress를 허용하고 이후 필요한 대상만 제한한다.

대표적인 외부 통신 대상: ECR, Parameter Store, CloudWatch, S3, Kakao API, Runpod, Upstage

AI Catalog Import는 MySQL에 접근하지 않는다.

V1 → Dev 데이터 복사 시에만 Terraform 변수를 통해 V1 EC2 → Dev RDS 접근을 임시 허용한다.

---

## 12. 도메인·TLS·ALB

| 환경 | Domain |
| --- | --- |
| Dev | `dev.needu.gift` |
| Prod 검증 | `v2.needu.gift` |
| Prod 전환 후 | `needu.gift` |

ACM Certificate는 각 환경 State에서 관리하고 ALB와 같은 `ap-northeast-2`에 생성한다. DNS Validation CNAME은 인증서 자동 갱신을 위해 유지한다.

### 12.1 ALB Routing

브라우저의 `/api/*` 요청은 Backend Target Group으로, 나머지 요청은 Frontend Target Group으로 전달한다.

```
ALB
├── /api/*  → Backend Target Group
└── 그 외   → Frontend Target Group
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

Fargate는 `awsvpc` Network Mode를 사용하므로 Target Group은 `target_type = "ip"`로 설정한다.

---

## 13. ECS

### 13.1 서비스 구성

| 서비스 | Dev | Prod 최소 | Prod 최대 | 사양 |
| --- | --- | --- | --- | --- |
| Frontend | 1 | 2 | 부하 테스트 후 결정 | 0.5 vCPU / 1GB |
| Backend | 1 | 2 | 부하 테스트 후 결정 | 1 vCPU / 2GB |
| AI | 1 | 2 | 부하 테스트 후 결정 | 1 vCPU / 2GB |

Dev에서 다중 Task 검증이 필요한 경우 Console에서 직접 변경하지 않고 `dev.tfvars`의 Auto Scaling 최소값을 수정하여 적용한다.

### 13.2 Task Definition 관리

Task Definition의 원본은 Terraform에서 관리한다.

관리 대상: CPU, Memory, Task Role, Task Execution Role, Port Mapping, Environment / Secret, CloudWatch Logging, Parameter Store Reference, 초기 Docker Image

```
Terraform
   │
   ▼
Task Definition 기본 Revision

GitHub Actions CD
   │
   ├── 현재 Task Definition 조회
   ├── Docker Image SHA만 변경
   ├── 새 Task Definition Revision 등록
   ▼
ECS Service Update
```

앱 저장소에는 별도의 Task Definition JSON Template을 두지 않는다. 실제 AWS에 등록된 Task Definition을 기준으로 CD가 이미지만 변경한다.

### 13.3 Terraform Lifecycle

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

CPU / Memory를 Terraform에서 변경하면 다음 애플리케이션 배포 시 반영된다. 즉시 적용이 필요한 경우 현재 Image SHA로 다시 배포한다 (Dev: 배포 Job Re-run, Prod: `rollback.yml`에 현재 SHA).

---

## 14. Service Connect

환경별 Namespace를 분리한다.

```
Dev  → needu-dev
Prod → needu-prod
```

Backend는 Service Connect를 통해 AI를 호출한다.

```
Backend → http://ai-server:8000 → AI Service
```

AI Port Mapping에 `appProtocol = "http"`를 설정해 Service Connect HTTP Metric을 수집한다.

---

## 15. RDS

| 항목 | Dev | Prod |
| --- | --- | --- |
| MySQL | 작은 사양 | `db.t4g.medium`, gp3 50GiB |
| PostgreSQL + pgvector | 작은 사양 | `db.t4g.small`, gp3 20GB |
| 배치 | Single-AZ, AZ-A | Single-AZ, AZ-A |
| 삭제 방지 | OFF | `deletion_protection` + `prevent_destroy` |
| Backup | ON, 짧은 보존 | ON |
| Public Access | OFF | OFF |

Dev와 Prod에서 DB Engine, Engine Version, pgvector Version, DB Parameter는 동일하게 유지한다. PostgreSQL은 `pgvector 0.8.1`을 지원하는 동일 Engine Version을 사용한다.

DB Subnet Group은 Private DB A와 Private DB C를 포함한다.

---

## 16. ElastiCache

Dev와 Prod 각각 별도의 ElastiCache Cluster를 사용한다.

Redis 사용 범위: Kakao OAuth State, AI 대화방 Session, Rate Limit, Redis Pub/Sub

초기에는 단일 Node로 구성한다. 단일 Node 장애 시 데이터 손실이 발생할 수 있으므로 애플리케이션은 Redis 데이터 유실 상황을 고려한다.

---

## 17. Parameter Store

### 17.1 관리 원칙

환경별 설정값은 비밀 값과 일반 설정값 모두 Parameter Store에 저장한다.

Terraform은 Parameter 이름·경로와 IAM 접근 권한을 관리하고, **실제 값은 사람이 입력**한다. 비밀 값이 Terraform State에 저장되지 않도록 하기 위함이다.

Parameter 이름은 애플리케이션이 실제로 읽는 환경변수 이름과 동일하게 사용한다.

### 17.2 경로와 관리 State

```
/needu/common/frontend-build/        (shared)
├── NEXT_PUBLIC_SENTRY_DSN
├── SENTRY_ORG
├── SENTRY_PROJECT
└── SENTRY_AUTH_TOKEN

/needu/{env}/frontend/               (dev / prod)
├── BACKEND_API_BASE_URL
└── SENTRY_ENVIRONMENT

/needu/{env}/backend/                (dev / prod)
└── Backend 환경변수

/needu/{env}/ai/                     (dev / prod)
└── AI API 환경변수

/needu/{env}/ai-catalog/             (dev / prod)
└── Catalog Sync / Import 환경변수
```

### 17.3 ECS 주입

ECS Task Definition의 `secrets`로 Parameter를 Container에 주입한다. Task Execution Role에는 `ssm:GetParameters`를 부여하고, Customer Managed KMS Key를 사용하는 경우 `kms:Decrypt`를 추가한다.

Parameter 값은 Container 시작 시 주입되므로 값을 변경한 경우 서비스를 재배포한다.

### 17.4 Terraform Parameter 생성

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

Terraform이 Placeholder 값으로 Parameter를 생성한 뒤 사람이 실제 값으로 변경한다. 이후 Terraform은 `value` 변경을 무시한다.

---

## 18. ECR

V1에서 사용하던 Repository를 그대로 사용하며, **`shared` State로 Import**하여 관리한다.

```
need-u/frontend
need-u/backend
need-u/ai
```

| 항목 | 정책 |
| --- | --- |
| 관리 State | `shared` |
| Image Tag | Git Commit SHA |
| `latest` | 사용하지 않음 |
| Tag Mutability | IMMUTABLE |
| Image 정리 | Lifecycle Policy (롤백에 필요한 이미지는 보존) |

```hcl
# environments/shared/main.tf
import {
  to = aws_ecr_repository.backend
  id = "need-u/backend"
}

resource "aws_ecr_repository" "backend" {
  name                 = "need-u/backend"
  image_tag_mutability = "IMMUTABLE"
}
```

Import 후 Terraform Plan으로 기존 설정과 코드의 차이를 확인한다. MUTABLE → IMMUTABLE 변경은 의도된 변경으로 적용한다.

---

## 19. AI Catalog Batch

AI Catalog 작업은 사용자 요청을 처리하는 AI Service와 분리한다.

```
[1단계 AWS] Catalog Sync Task
   ├── MySQL 상품 조회
   ├── PostgreSQL Catalog 동기화
   └── 설명 생성 대상 → S3 Input
                          │
                          ▼
[2단계 Local] AI 팀원 Mac
   ├── S3 Input Download
   ├── Local Model 실행
   └── S3 Output Upload
                          │
                          ▼
[3단계 AWS] Catalog Import Task
   ├── S3 Output Read
   ├── Upstage Embedding
   └── PostgreSQL 저장
```

---

## 20. AI Catalog S3

환경별 Bucket을 구성한다 (`dev` / `prod` State).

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

Job별 Object 구조:

```
jobs/
└── <job_id>/
    ├── input/
    │   └── products.json
    └── output/
        └── enriched-products.json
```

`job_id`는 1단계 실행 시 자동 생성한다.

---

## 21. AI Catalog Task

### 21.1 Catalog Sync

| 항목 | 설정 |
| --- | --- |
| Task Definition | `needu-{env}-ai-catalog-sync` |
| Image | AI Service와 동일한 Image |
| S3 | `jobs/*/input/*` Write |
| MySQL | Read |
| PostgreSQL | Write |
| Log Group | `/needu/{env}/ai-catalog-sync` |

### 21.2 Catalog Import

| 항목 | 설정 |
| --- | --- |
| Task Definition | `needu-{env}-ai-catalog-import` |
| Image | AI Service와 동일한 Image |
| S3 | `jobs/*/output/*` Read |
| PostgreSQL | Write |
| 외부 통신 | Upstage |
| Log Group | `/needu/{env}/ai-catalog-import` |

### 21.3 Task Role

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

## 22. AI 팀원 Local 접근

AI 팀원의 Mac은 DB에 직접 접근하지 않고 S3만 사용한다. 권한은 해당 환경 Catalog 경로로 제한한다.

| 경로 | 권한 |
| --- | --- |
| `jobs/*/input/*` | Read |
| `jobs/*/output/*` | Write |

자격 증명은 임시 자격 증명을 사용한다. IAM Identity Center 사용이 가능한 경우 SSO 로그인을, 그렇지 않은 경우 MFA를 요구하는 Role 전환 방식을 사용한다.

---

## 23. IAM

### 23.1 Task Execution Role / Task Role

| 대상 | Execution Role | Task Role |
| --- | --- | --- |
| Frontend | Parameter Store, ECR, Log | 필요 시 |
| Backend | Parameter Store, ECR, Log | CloudWatch Metric 등 |
| AI | Parameter Store, ECR, Log | 필요 시 |
| Catalog Sync | Parameter Store, ECR, Log | S3 Input Write |
| Catalog Import | Parameter Store, ECR, Log | S3 Output Read |

Execution Role은 Container 실행을 위한 AWS 리소스 접근을, Task Role은 애플리케이션 코드의 AWS API 호출을 담당한다.

### 23.2 GitHub OIDC Role — Application Repository

| Role | 관리 State | 대상 | 조건 | 권한 |
| --- | --- | --- | --- | --- |
| CI Role | `shared` | FE·BE·AI | `dev` Branch | ECR Push, FE 공통 Build Parameter 조회 |
| Dev CD Role | `dev` | FE·BE·AI | `environment:dev` | Dev Service 배포, Dev Catalog Task 실행 |
| FE Prod CD Role | `prod` | FE | `environment:production` | Prod FE 배포, Dev FE 조회 |
| BE Prod CD Role | `prod` | BE | `environment:production` | Prod BE 배포, Dev BE 조회 |
| AI Prod CD Role | `prod` | AI | `environment:production` | Prod AI 배포, Catalog Task 실행, Dev AI 조회 |

### 23.3 GitHub OIDC Role — Cloud Repository

| Role | 관리 State | 조건 | 권한 |
| --- | --- | --- | --- |
| Terraform Plan Role | `bootstrap` | `environment:terraform-plan` | Read Only (`shared`·`dev`·`prod` State 읽기 포함) |
| Terraform Dev Role | `bootstrap` | `environment:dev` | Dev 인프라 변경, `dev` State Bucket |
| Terraform Prod Role | `bootstrap` | `environment:production` | Prod 인프라 변경 + **Shared 리소스 변경**, `prod`·`shared` State Bucket |

- Terraform Role은 파이프라인보다 먼저 있어야 하므로 `bootstrap`에서 만든다.
- `bootstrap` State Bucket에는 어떤 파이프라인 Role도 접근하지 않는다.
- `iam:PassRole`은 해당 Service 또는 Batch Task의 Task Role과 Task Execution Role로 제한한다.
- `pull_request` 신분으로는 어떤 Role도 Assume할 수 없다.
- V1 CI/CD Role은 V2 전환이 완료되기 전까지 유지한다.

---

## 24. GitHub OIDC Trust Policy

기존 GitHub OIDC Provider를 `data`로 참조하고(4.2), Role마다 Assume 가능한 GitHub 신분을 제한한다.

```hcl
data "aws_iam_policy_document" "be_prod_cd_trust" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]

    principals {
      type        = "Federated"
      identifiers = [data.aws_iam_openid_connect_provider.github.arn]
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

## 25. DB Migration

V2 RDS는 Private Network에 있으므로 GitHub-hosted Runner나 개발자 노트북에서 직접 접근하지 않는다.

```
Application Deployment
        │
        ▼
Migration ECS Task
        ├── MySQL Migration
        └── PostgreSQL Migration
        │
        ▼
Migration 성공 → Application 배포
```

Migration 방식이 준비되기 전에는 V1 EC2를 경유하여 수동 적용한다.

Rolling Deployment에서는 구버전과 신버전이 함께 실행되므로 Schema 변경은 다음 순서를 따른다.

```
새 구조 추가 → 구·신버전 호환 코드 배포 → 데이터 이전 → 기존 구조 삭제
```

---

## 26. V1 → Dev 데이터 복사

V2 Dev 검증을 위해 V1의 상품 데이터와 Catalog 데이터를 복사한다. 사용자 Table은 복사하지 않는다.

```
V1 EC2 (상품 데이터, Catalog)
        │
        ▼
임시 Security Group Rule
        │
        ▼
V2 Dev RDS
```

접근 허용 여부는 Terraform 변수로 관리하고, 복사 후 비활성화한다.

```hcl
enable_v1_db_migration_access = true   # 복사 후 false
```

이 구조는 향후 V1 → V2 Production 데이터 이전 리허설에도 활용한다.

---

## 27. V1 → V2 Production 전환

```
1. V2 Prod Infrastructure 구축 (v2.needu.gift)
2. V2 Prod 검증
3. V1 → V2 데이터 이전
4. needu.gift → V2 ALB 전환
     ├── FE BACKEND_API_BASE_URL 변경
     └── Kakao Redirect URI 변경
5. V1 EC2 / V1 IAM Role 정리
```

Infrastructure 생성과 실제 Production 전환은 분리한다.

---

## 28. 운영 규칙

- AWS Console에서 변경한 내용도 Terraform 코드에 반영한다.
- 테스트 목적의 변경도 `tfvars`와 Terraform 적용을 통해 관리한다.
- Prod RDS에는 `deletion_protection`과 `prevent_destroy`를 적용한다.
- Parameter Store 값 변경 후에는 해당 서비스를 재배포한다.
- `shared` 변경은 `dev`/`prod`보다 먼저 적용하고, `bootstrap`은 Cloud 팀이 로컬에서 적용한다.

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