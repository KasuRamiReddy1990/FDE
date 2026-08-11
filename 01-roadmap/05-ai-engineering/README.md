# 05 — AI Engineering for FDEs

## What is AI Engineering?

AI Engineering is the discipline of building production-grade systems that use AI models — primarily Large Language Models (LLMs). It sits between machine learning research (training models) and software engineering (building systems).

FDEs don't typically train models. They use pre-trained foundation models via APIs and build everything around them: ingestion pipelines, retrieval systems, prompt logic, evaluation frameworks, and integration layers.

---

## Why AI Engineering is the Core FDE Skill

In most enterprise AI deployments, the model itself is a commodity — you call an API. The real value and complexity is in:

- **What data you provide the model** (RAG, context construction)
- **How you instruct the model** (system prompts, few-shot examples)
- **How you validate the output** (guardrails, evaluation)
- **How you connect it to enterprise systems** (integrations, pipelines)
- **How you make it fast and cost-effective** (caching, batching, routing)

These are all AI Engineering problems, and they're what FDEs solve.

---

## Core AI Engineering Skills

| Skill | What It Covers | FDE Relevance |
|---|---|---|
| LLM APIs | OpenAI, Anthropic, Bedrock, Vertex AI | Every AI project |
| Prompt Engineering | System prompts, few-shot, chain-of-thought, structured output | Daily use |
| Embeddings | Text-to-vector conversion, similarity search | RAG, semantic search |
| Vector Databases | Pinecone, Weaviate, Qdrant, pgvector | RAG infrastructure |
| RAG | Retrieval-Augmented Generation end-to-end | Most common enterprise pattern |
| AI Pipelines | LangChain, LlamaIndex, custom chains | Orchestrating multi-step AI flows |
| Evaluation | LLM-as-judge, RAGAS, human eval | Measuring solution quality |
| Guardrails | Input/output validation, safety filtering | Enterprise compliance |
| Streaming | SSE, WebSockets for real-time responses | User experience |
| Caching | Semantic caching, exact caching | Cost and latency reduction |
| Model Routing | Route queries to cheapest/fastest model | Cost optimization |
| Fine-tuning | When and how to fine-tune vs. prompt | Advanced customization |

---

## LLM API Patterns

### Basic Chat Completion

```python
from openai import OpenAI
from anthropic import Anthropic

# OpenAI
def chat_openai(system_prompt: str, user_message: str, model: str = "gpt-4o") -> str:
    client = OpenAI()
    response = client.chat.completions.create(
        model=model,
        messages=[
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": user_message}
        ],
        temperature=0.1,  # Lower = more deterministic for enterprise use
        max_tokens=1024
    )
    return response.choices[0].message.content

# Anthropic
def chat_anthropic(system_prompt: str, user_message: str) -> str:
    client = Anthropic()
    response = client.messages.create(
        model="claude-3-5-sonnet-20241022",
        max_tokens=1024,
        system=system_prompt,
        messages=[{"role": "user", "content": user_message}]
    )
    return response.content[0].text
```

### Structured Output (Critical for Enterprise Integration)

```python
from pydantic import BaseModel
from openai import OpenAI

class InvoiceData(BaseModel):
    invoice_number: str
    vendor_name: str
    total_amount: float
    currency: str
    due_date: str
    line_items: list[dict]

def extract_invoice(raw_text: str) -> InvoiceData:
    client = OpenAI()
    response = client.beta.chat.completions.parse(
        model="gpt-4o",
        messages=[
            {"role": "system", "content": "Extract structured invoice data."},
            {"role": "user", "content": raw_text}
        ],
        response_format=InvoiceData,
    )
    return response.choices[0].message.parsed
```

### Streaming Responses

```python
from openai import OpenAI

def stream_response(prompt: str):
    client = OpenAI()
    stream = client.chat.completions.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": prompt}],
        stream=True
    )
    for chunk in stream:
        delta = chunk.choices[0].delta.content
        if delta:
            yield delta

# FastAPI streaming endpoint
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

@app.post("/chat/stream")
async def chat_stream(request: dict):
    return StreamingResponse(
        stream_response(request["message"]),
        media_type="text/event-stream"
    )
```

---

## Prompt Engineering

Prompts are code. They have versions, tests, and should be reviewed.

### System Prompt Structure

```
[Role and persona]
[Task description]
[Constraints and rules]
[Output format specification]
[Examples if needed]
```

### Example: Enterprise Document Analyst

```python
SYSTEM_PROMPT = """You are a document analyst for {company_name}.

Your task is to analyze customer support tickets and:
1. Classify the issue type (billing, technical, account, other)
2. Assess urgency (low, medium, high, critical)
3. Extract the core customer request in one sentence
4. Suggest the appropriate team to handle it

Rules:
- Never make up information not present in the ticket
- If information is ambiguous, indicate uncertainty
- Always respond in the specified JSON format
- Do not include personal opinions or subjective assessments

Output format:
{{
  "issue_type": "billing|technical|account|other",
  "urgency": "low|medium|high|critical",
  "core_request": "one sentence summary",
  "assigned_team": "team name",
  "confidence": 0.0-1.0,
  "reasoning": "brief explanation"
}}"""
```

### Chain-of-Thought for Complex Reasoning

```python
COT_PROMPT = """Analyze this financial document to determine if it contains anomalies.

Think step by step:
1. First, identify the document type and expected structure
2. Check numerical consistency (totals match line items?)
3. Check date consistency (all dates in valid range?)
4. Check for unusual patterns (round numbers, duplicate amounts, missing fields)
5. Based on your analysis, provide a final anomaly assessment

Document:
{document_text}

Analysis:"""
```

---

## Embeddings and Semantic Search

```python
from openai import OpenAI
import numpy as np

client = OpenAI()

def embed_text(text: str, model: str = "text-embedding-3-small") -> list[float]:
    response = client.embeddings.create(input=text, model=model)
    return response.data[0].embedding

def cosine_similarity(vec_a: list[float], vec_b: list[float]) -> float:
    a = np.array(vec_a)
    b = np.array(vec_b)
    return float(np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b)))

# Batch embedding (more efficient)
def embed_batch(texts: list[str], model: str = "text-embedding-3-small") -> list[list[float]]:
    response = client.embeddings.create(input=texts, model=model)
    return [item.embedding for item in response.data]
```

### Embedding Models Comparison

| Model | Dimensions | Use Case |
|---|---|---|
| text-embedding-3-small | 1536 | Good quality, cost-effective |
| text-embedding-3-large | 3072 | Higher quality retrieval |
| text-embedding-ada-002 | 1536 | Older, still widely used |
| sentence-transformers/all-MiniLM | 384 | Local/private, no API cost |
| Cohere embed-v3 | 1024 | Strong multilingual |

---

## AI Pipeline with LangChain

```python
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_qdrant import QdrantVectorStore

# Build a simple RAG chain
def build_rag_chain(vector_store: QdrantVectorStore):
    llm = ChatOpenAI(model="gpt-4o", temperature=0.1)
    embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
    retriever = vector_store.as_retriever(search_kwargs={"k": 5})

    prompt = ChatPromptTemplate.from_messages([
        ("system", """Answer the question using only the provided context.
If the answer is not in the context, say so clearly.

Context:
{context}"""),
        ("human", "{question}")
    ])

    chain = (
        {"context": retriever, "question": lambda x: x}
        | prompt
        | llm
        | StrOutputParser()
    )
    return chain
```

---

## Evaluation Framework

Never deploy an AI feature without a way to measure its quality.

```python
from dataclasses import dataclass
from typing import Callable

@dataclass
class EvalCase:
    question: str
    expected_answer: str
    context: list[str]

@dataclass
class EvalResult:
    question: str
    actual_answer: str
    expected_answer: str
    relevance_score: float
    faithfulness_score: float
    passed: bool

def evaluate_rag_pipeline(
    pipeline: Callable,
    test_cases: list[EvalCase],
    judge_llm: Callable
) -> list[EvalResult]:
    results = []
    for case in test_cases:
        actual = pipeline(case.question)
        relevance = judge_llm(
            f"Is this answer relevant to the question?\n"
            f"Question: {case.question}\nAnswer: {actual}\n"
            f"Score 0-1:"
        )
        faithfulness = judge_llm(
            f"Is this answer faithful to the context?\n"
            f"Context: {case.context}\nAnswer: {actual}\n"
            f"Score 0-1:"
        )
        results.append(EvalResult(
            question=case.question,
            actual_answer=actual,
            expected_answer=case.expected_answer,
            relevance_score=float(relevance),
            faithfulness_score=float(faithfulness),
            passed=float(relevance) > 0.7 and float(faithfulness) > 0.8
        ))
    return results
```

---

## Caching LLM Responses

LLM calls are expensive. Cache aggressively.

```python
import redis
import hashlib
import json

class SemanticCache:
    """Cache LLM responses by exact prompt hash."""

    def __init__(self, redis_url: str, ttl: int = 3600):
        self.client = redis.from_url(redis_url)
        self.ttl = ttl

    def _key(self, prompt: str, model: str) -> str:
        content = f"{model}:{prompt}"
        return f"llm_cache:{hashlib.sha256(content.encode()).hexdigest()}"

    def get(self, prompt: str, model: str) -> str | None:
        data = self.client.get(self._key(prompt, model))
        return json.loads(data)["response"] if data else None

    def set(self, prompt: str, model: str, response: str) -> None:
        self.client.setex(
            self._key(prompt, model),
            self.ttl,
            json.dumps({"response": response})
        )
```

---

## What to Learn Next

- [06 — LLMs](../06-llms/README.md) — understand how models work, tradeoffs, and selection
- [07 — RAG](../07-rag/README.md) — the most important enterprise AI pattern in depth
- [08 — Agentic AI](../08-agentic-ai/README.md) — agents built on these foundations
- [09 — AI Security](../09-ai-security/README.md) — secure the pipelines you build here
