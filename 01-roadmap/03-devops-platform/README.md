# 03 — DevOps Platform for FDEs

## Why DevOps Matters for FDEs

FDEs ship code at customer sites under time pressure. Without DevOps practices, you spend more time manually deploying than solving customer problems. DevOps gives you:

- **Speed** — push code changes to customer environments in minutes, not days
- **Reliability** — automated tests catch regressions before production
- **Auditability** — every change is tracked, reviewable, and reversible
- **Customer confidence** — enterprise customers expect CI/CD, not manual deployments

---

## The FDE DevOps Stack

| Tool | Purpose | Priority |
|---|---|---|
| Docker | Package AI services into containers | Essential |
| Docker Compose | Run multi-service stacks locally | Essential |
| GitHub Actions / GitLab CI | CI/CD pipelines | Essential |
| Kubernetes (basic) | Run containers in production | Important |
| Helm | Package Kubernetes manifests | Important |
| ArgoCD | GitOps continuous delivery | Useful |
| AWS Secrets Manager / Vault | Secrets management | Essential |
| Trivy | Container vulnerability scanning | Important |

---

## CI/CD Pipeline Flow

```mermaid
flowchart LR
    DEV[Developer Push] --> PR[Pull Request]
    PR --> CI[CI Pipeline]
    subgraph CI[CI Pipeline]
        LINT[Lint + Type Check] --> TEST[Unit + Integration Tests]
        TEST --> BUILD[Docker Build]
        BUILD --> SCAN[Security Scan - Trivy]
        SCAN --> PUSH[Push to Registry]
    end
    PUSH --> CD[CD Pipeline]
    subgraph CD[CD Pipeline]
        STAGING[Deploy to Staging] --> SMOKE[Smoke Tests]
        SMOKE --> APPROVE{Manual Approval?}
        APPROVE -- Yes --> PROD[Deploy to Prod]
        APPROVE -- No --> ROLLBACK[Rollback]
    end
    style DEV fill:#74c0fc
    style PROD fill:#69db7c
    style ROLLBACK fill:#ff6b6b
```

---

## GitHub Actions: CI/CD Example

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  AWS_REGION: us-east-1
  ECR_REPOSITORY: ai-service
  ECS_CLUSTER: customer-cluster

jobs:
  test:
    name: Test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: "pip"
      - name: Install dependencies
        run: pip install -r requirements.txt -r requirements-dev.txt
      - name: Lint
        run: ruff check src/ tests/
      - name: Type check
        run: mypy src/
      - name: Run tests
        run: pytest tests/ -v --cov=src --cov-report=xml

  build-and-push:
    name: Build and Push
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}
      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2
      - name: Build, scan, and push
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
          # Scan for critical vulnerabilities
          docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
            aquasec/trivy image --severity CRITICAL --exit-code 1 \
            $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
```

---

## Docker Compose: Local Development Stack

```yaml
# docker-compose.yml
version: "3.9"

services:
  app:
    build: .
    ports:
      - "8000:8000"
    environment:
      - ENVIRONMENT=development
      - DATABASE_URL=postgresql://postgres:postgres@postgres:5432/aidb
      - REDIS_URL=redis://redis:6379
      - OPENAI_API_KEY=${OPENAI_API_KEY}
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    volumes:
      - ./src:/app/src
    command: uvicorn src.api:app --host 0.0.0.0 --port 8000 --reload

  postgres:
    image: pgvector/pgvector:pg16
    environment:
      POSTGRES_DB: aidb
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      retries: 5

  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"

volumes:
  postgres_data:
  qdrant_data:
```

---

## Kubernetes Basics for FDEs

FDEs need enough Kubernetes to deploy applications, debug issues, and manage config.

### Essential kubectl Commands

```bash
# Know which cluster you're on — always check first
kubectl config get-contexts
kubectl config use-context customer-prod-cluster

# Workload status
kubectl get pods -n ai-project
kubectl describe pod <pod-name> -n ai-project

# Debugging
kubectl logs <pod-name> -n ai-project -f --tail=100
kubectl exec -it <pod-name> -n ai-project -- bash

# Apply manifests — dry-run first
kubectl apply -f k8s/ --dry-run=client
kubectl apply -f k8s/
```

### Minimal Deployment Manifest

```yaml
# k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ai-service
  namespace: ai-project
spec:
  replicas: 2
  selector:
    matchLabels:
      app: ai-service
  template:
    metadata:
      labels:
        app: ai-service
    spec:
      containers:
        - name: ai-service
          image: <ecr-url>/ai-service:latest
          ports:
            - containerPort: 8000
          resources:
            requests:
              memory: "512Mi"
              cpu: "250m"
            limits:
              memory: "1Gi"
              cpu: "1000m"
          env:
            - name: OPENAI_API_KEY
              valueFrom:
                secretKeyRef:
                  name: ai-secrets
                  key: openai-api-key
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 15
            periodSeconds: 20
          readinessProbe:
            httpGet:
              path: /ready
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 10
```

---

## Secrets Management

**Never commit secrets to git.** Hard rule in enterprise environments.

### AWS Secrets Manager (Production)

```python
import boto3
import json
from functools import lru_cache

@lru_cache()
def get_secret(secret_name: str, region: str = "us-east-1") -> dict:
    client = boto3.client("secretsmanager", region_name=region)
    response = client.get_secret_value(SecretId=secret_name)
    return json.loads(response["SecretString"])

secrets = get_secret("ai-project/production")
openai_key = secrets["OPENAI_API_KEY"]
```

### .gitignore Pattern

```bash
# .gitignore — protect secrets
.env
.env.*
!.env.example
*.pem
*.key
secrets/
```

---

## GitOps with ArgoCD

GitOps: git repository is the single source of truth for cluster state.

```mermaid
sequenceDiagram
    Developer->>GitHub: Push Kubernetes manifests
    ArgoCD->>GitHub: Polls for changes
    ArgoCD->>Kubernetes: Applies diff
    ArgoCD->>Slack: Notifies team
    Kubernetes-->>ArgoCD: Reports sync status
```

ArgoCD gives you and the customer visibility into exactly what version is running where. Rollbacks become one-click operations.

---

## What to Learn Next

- [04 — SRE & Observability](../04-sre-observability/README.md) — monitor what CI/CD deploys
- [02 — Cloud Engineering](../02-cloud-engineering/README.md) — the infrastructure being deployed to
- [Project: AI Email Automation](../../projects/01-ai-email-automation/README.md) — apply CI/CD to a real project
