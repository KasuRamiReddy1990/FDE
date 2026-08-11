# 02 — Cloud Engineering for FDEs

## Why Cloud Matters for FDEs

Enterprise customers run their infrastructure on cloud platforms — primarily AWS, Azure, and GCP. When you're deployed at a customer site, you'll be deploying AI solutions into their cloud environment. You don't need to be a cloud architect, but you do need to:

- Understand the core services in each major cloud
- Know how to provision infrastructure safely and reproducibly (IaC)
- Deploy containerized applications
- Manage networking, IAM, and secrets
- Estimate costs and make sensible architecture decisions

FDEs who can't navigate cloud environments are blocked — you'll depend on the customer's infrastructure team for every deployment, which slows everything down and reduces your impact.

---

## Cloud Provider Coverage

### The Big Three

| Provider | Market Position | Common at Enterprise |
|---|---|---|
| AWS | Largest market share | Very common — especially in financial services, retail, tech |
| Azure | Strong in enterprises with Microsoft stack | Very common — especially in enterprises using Office 365 / AD |
| GCP | Growing, AI-focused | Common in data-heavy, AI-first companies; strong BigQuery/Vertex presence |

FDEs should have working knowledge of all three, with depth in at least one. AWS is the safest default to go deep on first.

---

## AWS Core Services for FDEs

### Compute

| Service | Use Case |
|---|---|
| EC2 | General VM — use when you need OS-level control |
| ECS / Fargate | Run containers — FDE go-to for AI services |
| Lambda | Serverless functions — good for event-driven processing |
| EKS | Kubernetes — enterprise-grade container orchestration |

### Storage

| Service | Use Case |
|---|---|
| S3 | Object storage — documents, embeddings, model artifacts |
| RDS | Managed relational DB (PostgreSQL preferred) |
| DynamoDB | Serverless NoSQL — fast, scalable |
| ElastiCache | Managed Redis — caching LLM responses |

### AI / ML

| Service | Use Case |
|---|---|
| Bedrock | Access foundation models (Claude, Llama, Titan) |
| SageMaker | Train and deploy ML models |
| OpenSearch | Vector search (kNN support) |
| Comprehend | NLP on documents |

### Networking & Security

| Service | Use Case |
|---|---|
| VPC | Isolate customer workloads |
| IAM | Control who and what can access resources |
| Secrets Manager | Store API keys and credentials |
| CloudWatch | Logs and metrics |
| WAF | Protect APIs from abuse |

---

## Architecture: Typical FDE AI Deployment on AWS

```mermaid
graph TB
    subgraph Customer VPC
        subgraph Public Subnet
            ALB[Application Load Balancer]
        end
        subgraph Private Subnet
            ECS[ECS Fargate\nAI Application]
            RDS[(RDS PostgreSQL\nMetadata)]
            REDIS[(ElastiCache Redis\nCaching)]
            OS[(OpenSearch\nVector Store)]
        end
    end

    subgraph External
        USER[Enterprise Users] --> ALB
        ALB --> ECS
        ECS --> RDS
        ECS --> REDIS
        ECS --> OS
        ECS --> BEDROCK[AWS Bedrock\nLLM APIs]
        ECS --> SM[Secrets Manager]
    end

    subgraph Observability
        CW[CloudWatch\nLogs + Metrics]
        ECS --> CW
    end

    style ECS fill:#ff9900,color:#fff
    style BEDROCK fill:#ff9900,color:#fff
    style ALB fill:#232f3e,color:#fff
```

---

## Infrastructure as Code (Terraform)

Never click through the AWS console to create customer resources. Use Terraform. Benefits for FDEs:

- **Reproducible** — deploy the same stack to dev, staging, prod
- **Version controlled** — changes are reviewable and auditable
- **Destroyable** — clean up PoC resources without leaving orphaned infrastructure
- **Credible** — enterprise customers expect IaC

### Minimal Terraform Pattern for FDE Projects

```hcl
# main.tf
terraform {
  required_version = ">= 1.6"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
  backend "s3" {
    bucket = "customer-tfstate"
    key    = "ai-project/terraform.tfstate"
    region = "us-east-1"
  }
}

provider "aws" {
  region = var.aws_region
}

# Variables
variable "aws_region" {
  default = "us-east-1"
}

variable "environment" {
  description = "dev | staging | prod"
  type        = string
}

variable "project_name" {
  type = string
}
```

```hcl
# ecs.tf — Fargate service for AI application
resource "aws_ecs_cluster" "main" {
  name = "${var.project_name}-${var.environment}"
}

resource "aws_ecs_task_definition" "app" {
  family                   = "${var.project_name}-app"
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = 1024
  memory                   = 2048
  execution_role_arn       = aws_iam_role.ecs_task_execution.arn
  task_role_arn            = aws_iam_role.ecs_task.arn

  container_definitions = jsonencode([{
    name  = "app"
    image = "${var.ecr_repository_url}:${var.image_tag}"
    portMappings = [{
      containerPort = 8000
      protocol      = "tcp"
    }]
    environment = [
      { name = "ENVIRONMENT", value = var.environment }
    ]
    secrets = [
      { name = "OPENAI_API_KEY", valueFrom = aws_secretsmanager_secret.openai_key.arn }
    ]
    logConfiguration = {
      logDriver = "awslogs"
      options = {
        "awslogs-group"  = "/ecs/${var.project_name}"
        "awslogs-region" = var.aws_region
        "awslogs-stream-prefix" = "ecs"
      }
    }
  }])
}
```

---

## Containers for FDEs

Every AI service you build should be containerized. Containers make deployment consistent across customer environments.

### Dockerfile Best Practices

```dockerfile
# Multi-stage build — keeps production image small
FROM python:3.11-slim AS builder

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --user -r requirements.txt

FROM python:3.11-slim AS runtime

# Security: run as non-root user
RUN useradd --create-home --shell /bin/bash appuser
WORKDIR /app

COPY --from=builder /root/.local /home/appuser/.local
COPY --chown=appuser:appuser src/ ./src/

USER appuser
ENV PATH=/home/appuser/.local/bin:$PATH

EXPOSE 8000
CMD ["uvicorn", "src.api:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Useful Docker Commands

```bash
# Build
docker build -t ai-service:latest .

# Run locally with env vars from file
docker run --env-file .env -p 8000:8000 ai-service:latest

# Inspect running container
docker exec -it <container_id> bash

# View logs
docker logs -f <container_id>

# Push to AWS ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin <account_id>.dkr.ecr.us-east-1.amazonaws.com

docker tag ai-service:latest <account_id>.dkr.ecr.us-east-1.amazonaws.com/ai-service:latest
docker push <account_id>.dkr.ecr.us-east-1.amazonaws.com/ai-service:latest
```

---

## Serverless with AWS Lambda

Lambda is useful for:
- Document processing triggers (S3 event → process PDF)
- Webhook handlers (CRM event → update vector store)
- Scheduled jobs (nightly re-indexing)

```python
# lambda_handler.py
import json
import boto3
from your_module import process_document

def handler(event, context):
    """
    S3 trigger: process uploaded document into vector store.
    """
    for record in event["Records"]:
        bucket = record["s3"]["bucket"]["name"]
        key = record["s3"]["object"]["key"]
        
        s3 = boto3.client("s3")
        obj = s3.get_object(Bucket=bucket, Key=key)
        content = obj["Body"].read().decode("utf-8")
        
        process_document(key, content)
    
    return {"statusCode": 200, "body": json.dumps("Processed")}
```

---

## IAM: Least Privilege for AI Services

Always apply least privilege. Your AI service should only have permissions it actually needs.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:us-east-1:*:secret:ai-project/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::customer-documents/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel"
      ],
      "Resource": "arn:aws:bedrock:us-east-1::foundation-model/anthropic.claude-3-sonnet-20240229-v1:0"
    }
  ]
}
```

---

## Cloud Cost Awareness

FDEs must be cost-aware. Enterprise customers scrutinize cloud bills.

| Pattern | Cost Impact |
|---|---|
| Right-size Fargate CPU/memory | Major — don't default to max |
| Cache LLM responses in Redis | Major — LLM API calls are expensive |
| Use Spot instances for batch | Significant for processing jobs |
| Auto-scaling on CPU/memory | Avoids over-provisioning |
| S3 Intelligent Tiering | Minor but compounds |
| Monitor with Cost Explorer tags | Essential for visibility |

---

## What to Learn Next

- [03 — DevOps Platform](../03-devops-platform/README.md) — CI/CD to automate cloud deployments
- [04 — SRE & Observability](../04-sre-observability/README.md) — monitor what you deploy
- [10 — Enterprise AI](../10-enterprise-ai/README.md) — cloud architecture at enterprise scale
