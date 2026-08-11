# 01 — Software Engineering for FDEs

## Why Software Engineering Matters for FDEs

FDEs are first and foremost engineers. Before you can build AI solutions for enterprise customers, you need a solid foundation in software engineering. This foundation is what separates an FDE from a consultant who just PowerPoints solutions — you actually build them.

The specific SE skills FDEs use most:

- **Python** — primary language for AI pipelines, scripting, and integration
- **APIs** — every enterprise integration goes through APIs
- **Databases** — every enterprise has data; you need to access, transform, and store it
- **Design patterns** — recognizing patterns makes you faster and credible with customer engineers
- **Testing** — production code at enterprise customers must be reliable
- **Code quality** — you're often leaving code behind; it must be maintainable

---

## Core Skill Table

| Skill | What to Know | Why FDEs Need It |
|---|---|---|
| Python | Data structures, OOP, async, type hints, virtual envs | Primary language for AI pipelines and integrations |
| REST APIs | HTTP methods, status codes, auth (OAuth2, API keys, JWT), pagination, error handling | Every enterprise integration uses REST |
| GraphQL | Schema definition, queries, mutations, subscriptions | Modern enterprise APIs use GraphQL (GitHub, Shopify, Salesforce) |
| SQL | SELECT, JOIN, GROUP BY, window functions, indexes, query optimization | Every enterprise has relational data |
| NoSQL | Document stores (MongoDB), key-value (Redis), vector DBs (Pinecone, Weaviate) | AI apps need vector search; caching needs Redis |
| Data Structures | Lists, dicts, sets, queues, trees, graphs | Efficient data processing in pipelines |
| Design Patterns | Factory, Strategy, Observer, Decorator, Singleton | Communicate patterns with customer eng teams |
| Testing | Unit tests (pytest), integration tests, mocking, test coverage | Production code must be verifiable |
| Git | Branching, PRs, rebasing, conflict resolution | Collaborate with customer engineering teams |
| Code Quality | Linting (ruff, flake8), formatting (black), type checking (mypy) | Code you leave behind must be maintainable |
| Error Handling | Try/except, logging, retry logic, circuit breakers | Production resilience |
| Environment Management | venv, conda, .env files, secrets | Safe local and production setup |

---

## Python Deep Dive: Patterns FDEs Use Daily

### 1. API Client Pattern

```python
import httpx
from typing import Optional
import logging

logger = logging.getLogger(__name__)

class EnterpriseAPIClient:
    """Generic API client with retry and error handling."""

    def __init__(self, base_url: str, api_key: str, timeout: int = 30):
        self.base_url = base_url.rstrip("/")
        self.headers = {
            "Authorization": f"Bearer {api_key}",
            "Content-Type": "application/json",
        }
        self.timeout = timeout

    def get(self, endpoint: str, params: Optional[dict] = None) -> dict:
        url = f"{self.base_url}/{endpoint.lstrip('/')}"
        try:
            with httpx.Client(timeout=self.timeout) as client:
                response = client.get(url, headers=self.headers, params=params)
                response.raise_for_status()
                return response.json()
        except httpx.HTTPStatusError as e:
            logger.error(f"HTTP error {e.response.status_code} for {url}")
            raise
        except httpx.RequestError as e:
            logger.error(f"Request error for {url}: {e}")
            raise
```

### 2. Configuration Pattern (12-Factor)

```python
from pydantic_settings import BaseSettings
from functools import lru_cache

class Settings(BaseSettings):
    # LLM Config
    openai_api_key: str
    openai_model: str = "gpt-4o"
    
    # Database
    database_url: str
    redis_url: str = "redis://localhost:6379"
    
    # App
    environment: str = "development"
    log_level: str = "INFO"

    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"

@lru_cache()
def get_settings() -> Settings:
    return Settings()
```

### 3. Data Pipeline Pattern

```python
from dataclasses import dataclass
from typing import List, Iterator
import json

@dataclass
class Document:
    id: str
    content: str
    metadata: dict

def load_documents(file_path: str) -> Iterator[Document]:
    """Lazy document loader — memory-efficient for large datasets."""
    with open(file_path, "r") as f:
        for line in f:
            data = json.loads(line)
            yield Document(
                id=data["id"],
                content=data["content"],
                metadata=data.get("metadata", {})
            )

def process_pipeline(documents: Iterator[Document]) -> List[dict]:
    """Pipeline pattern: compose transformations."""
    results = []
    for doc in documents:
        # Each step is a pure function — easy to test
        cleaned = clean_text(doc.content)
        chunks = chunk_text(cleaned, max_tokens=512)
        for chunk in chunks:
            results.append({
                "source_id": doc.id,
                "chunk": chunk,
                "metadata": doc.metadata
            })
    return results
```

---

## REST API Fundamentals

### HTTP Methods FDEs Use

| Method | Use Case | Example |
|---|---|---|
| GET | Retrieve data | `GET /users/{id}` |
| POST | Create resource or trigger action | `POST /documents/embed` |
| PUT | Replace resource | `PUT /config/{id}` |
| PATCH | Partial update | `PATCH /user/{id}/status` |
| DELETE | Remove resource | `DELETE /session/{id}` |

### Authentication Patterns

```python
# API Key (simple, common in AI APIs)
headers = {"Authorization": f"Bearer {api_key}"}

# OAuth2 Client Credentials (enterprise)
import httpx

def get_oauth_token(client_id: str, client_secret: str, token_url: str) -> str:
    response = httpx.post(token_url, data={
        "grant_type": "client_credentials",
        "client_id": client_id,
        "client_secret": client_secret,
    })
    response.raise_for_status()
    return response.json()["access_token"]
```

---

## Database Patterns

### SQL — Query Optimization Basics

```sql
-- Inefficient: full table scan
SELECT * FROM documents WHERE content LIKE '%invoice%';

-- Better: use indexed columns, limit columns
SELECT id, title, created_at 
FROM documents 
WHERE category = 'invoice'  -- indexed column
  AND created_at > '2024-01-01'
ORDER BY created_at DESC
LIMIT 100;
```

### NoSQL — Redis Caching Pattern

```python
import redis
import json
from typing import Optional

class CacheLayer:
    def __init__(self, redis_url: str, ttl: int = 3600):
        self.client = redis.from_url(redis_url)
        self.ttl = ttl

    def get(self, key: str) -> Optional[dict]:
        data = self.client.get(key)
        return json.loads(data) if data else None

    def set(self, key: str, value: dict) -> None:
        self.client.setex(key, self.ttl, json.dumps(value))
```

---

## Testing for FDEs

FDEs often write code under time pressure in customer environments. Tests protect you — and the customer — from regressions.

```python
# test_pipeline.py
import pytest
from unittest.mock import Mock, patch
from your_module import EnterpriseAPIClient

class TestEnterpriseAPIClient:
    def test_get_success(self):
        client = EnterpriseAPIClient(
            base_url="https://api.example.com",
            api_key="test-key"
        )
        with patch("httpx.Client") as mock_client:
            mock_response = Mock()
            mock_response.json.return_value = {"data": "test"}
            mock_response.raise_for_status.return_value = None
            mock_client.return_value.__enter__.return_value.get.return_value = mock_response
            
            result = client.get("/test")
            assert result == {"data": "test"}

    def test_get_raises_on_http_error(self):
        # Test that errors propagate correctly
        ...
```

Run tests:
```bash
pytest tests/ -v --cov=src --cov-report=term-missing
```

---

## Design Patterns FDEs Use Most

| Pattern | When to Use | FDE Example |
|---|---|---|
| **Strategy** | Swap algorithms at runtime | Swap embedding models (OpenAI vs. local) |
| **Factory** | Create objects without specifying class | `LLMFactory.create("openai")` or `("anthropic")` |
| **Observer** | React to events | Webhook handler for CRM updates |
| **Decorator** | Add behavior to functions | `@retry(max_attempts=3)` around API calls |
| **Repository** | Abstract data access | `DocumentRepository` hides SQL vs. NoSQL choice |

---

## Hands-On Exercise

Build a **data ingestion pipeline** that:

1. Reads documents from a directory (PDF, TXT, JSON)
2. Extracts text content
3. Stores metadata in SQLite
4. Exposes a REST API to query documents by keyword

**Stack:** Python, FastAPI, SQLite, pytest

```bash
# Project structure
ingestion-pipeline/
├── src/
│   ├── loaders.py      # File readers
│   ├── storage.py      # SQLite layer
│   ├── api.py          # FastAPI routes
│   └── config.py       # Settings
├── tests/
│   ├── test_loaders.py
│   └── test_storage.py
├── requirements.txt
└── .env.example
```

Complete this exercise before moving to the AI modules — the patterns here repeat everywhere.

---

## What to Learn Next

- [02 — Cloud Engineering](../02-cloud-engineering/README.md) — deploy what you build
- [05 — AI Engineering](../05-ai-engineering/README.md) — extend your Python skills to AI pipelines
- [07 — RAG](../07-rag/README.md) — the ingestion pipeline exercise above is the foundation of RAG
