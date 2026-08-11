# 07 — Retrieval-Augmented Generation (RAG)

## What is RAG and Why Does It Exist?

LLMs have a knowledge cutoff and no access to your customer's proprietary data. If you ask GPT-4 about a customer's internal policies, product specifications, or historical transactions — it doesn't know.

**RAG** solves this by retrieving relevant documents from a knowledge base at query time and injecting them into the LLM's context. The model answers using the retrieved content, not just its training data.

RAG is the most commonly deployed enterprise AI pattern. Most FDE projects involve RAG in some form: document Q&A, internal knowledge bases, customer support bots, contract analysis, compliance checking.

---

## RAG Architecture

```mermaid
graph TB
    subgraph Indexing Pipeline - Offline
        DOCS[Source Documents\nPDF, Word, HTML, DB] --> LOADER[Document Loader]
        LOADER --> CHUNK[Text Chunker]
        CHUNK --> EMBED_IDX[Embedding Model]
        EMBED_IDX --> VSTORE[(Vector Store\nQdrant / Pinecone / pgvector)]
    end

    subgraph Query Pipeline - Online
        USER[User Query] --> EMBED_Q[Embed Query]
        EMBED_Q --> RETRIEVE[Vector Search\nTop-K Chunks]
        RETRIEVE --> RERANK[Reranker\nOptional]
        RERANK --> CONTEXT[Build Context]
        CONTEXT --> LLM[LLM Generation]
        LLM --> RESPONSE[Response]
    end

    VSTORE --> RETRIEVE

    style DOCS fill:#74c0fc
    style USER fill:#74c0fc
    style RESPONSE fill:#69db7c
    style VSTORE fill:#ff9900,color:#fff
```

---

## Stage 1: Document Loading

```python
from pathlib import Path
from typing import Iterator
import fitz  # PyMuPDF
import docx

class DocumentLoader:
    def load(self, file_path: str) -> Iterator[dict]:
        path = Path(file_path)
        if path.suffix == ".pdf":
            yield from self._load_pdf(path)
        elif path.suffix in (".docx", ".doc"):
            yield from self._load_docx(path)
        elif path.suffix == ".txt":
            yield from self._load_txt(path)
        else:
            raise ValueError(f"Unsupported format: {path.suffix}")

    def _load_pdf(self, path: Path) -> Iterator[dict]:
        doc = fitz.open(str(path))
        for page_num, page in enumerate(doc):
            text = page.get_text()
            if text.strip():
                yield {
                    "content": text,
                    "metadata": {
                        "source": str(path),
                        "page": page_num + 1,
                        "total_pages": len(doc)
                    }
                }

    def _load_docx(self, path: Path) -> Iterator[dict]:
        doc = docx.Document(str(path))
        full_text = "\n".join(p.text for p in doc.paragraphs if p.text)
        yield {"content": full_text, "metadata": {"source": str(path)}}
```

---

## Stage 2: Chunking

Chunking strategy significantly impacts RAG quality. The wrong chunk size causes poor retrieval.

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

def create_chunker(
    chunk_size: int = 512,
    chunk_overlap: int = 64
) -> RecursiveCharacterTextSplitter:
    """
    RecursiveCharacterTextSplitter tries to split on:
    paragraph breaks → sentences → words → characters
    This preserves semantic boundaries better than fixed-size splits.
    """
    return RecursiveCharacterTextSplitter(
        chunk_size=chunk_size,
        chunk_overlap=chunk_overlap,
        separators=["\n\n", "\n", ". ", " ", ""],
        length_function=len,
    )
```

### Chunking Strategies

| Strategy | Description | Best For |
|---|---|---|
| Fixed size | Split every N characters | Simple documents |
| Recursive | Split on natural boundaries | General purpose (recommended default) |
| Sentence | Split on sentences | High-precision Q&A |
| Semantic | Cluster semantically similar sentences | Complex reasoning tasks |
| Document-aware | Respect document structure (headings, tables) | PDFs, structured docs |

### Chunk Size Guidelines

| Chunk Size | Tradeoff |
|---|---|
| 128–256 tokens | High precision, loses context. Good for keyword-heavy retrieval. |
| 512 tokens | Good balance — recommended starting point |
| 1024 tokens | More context per chunk, may dilute relevance |
| > 2048 tokens | Risk of irrelevant content degrading generation |

---

## Stage 3: Embedding and Indexing

```python
from openai import OpenAI
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams, PointStruct
import uuid

client = OpenAI()
qdrant = QdrantClient(url="http://localhost:6333")

def setup_collection(collection_name: str, vector_size: int = 1536):
    qdrant.recreate_collection(
        collection_name=collection_name,
        vectors_config=VectorParams(size=vector_size, distance=Distance.COSINE)
    )

def index_chunks(chunks: list[dict], collection_name: str, batch_size: int = 100):
    for i in range(0, len(chunks), batch_size):
        batch = chunks[i:i + batch_size]
        texts = [c["content"] for c in batch]

        # Batch embed
        response = client.embeddings.create(
            input=texts,
            model="text-embedding-3-small"
        )
        embeddings = [item.embedding for item in response.data]

        # Upsert to Qdrant
        points = [
            PointStruct(
                id=str(uuid.uuid4()),
                vector=emb,
                payload={"content": chunk["content"], **chunk["metadata"]}
            )
            for emb, chunk in zip(embeddings, batch)
        ]
        qdrant.upsert(collection_name=collection_name, points=points)
```

---

## Stage 4: Retrieval

```python
def retrieve(
    query: str,
    collection_name: str,
    top_k: int = 5,
    score_threshold: float = 0.65
) -> list[dict]:
    # Embed query
    response = client.embeddings.create(
        input=query,
        model="text-embedding-3-small"
    )
    query_embedding = response.data[0].embedding

    # Search
    results = qdrant.search(
        collection_name=collection_name,
        query_vector=query_embedding,
        limit=top_k,
        score_threshold=score_threshold,  # Filter low-relevance results
        with_payload=True
    )

    return [
        {
            "content": r.payload["content"],
            "score": r.score,
            "source": r.payload.get("source"),
            "page": r.payload.get("page")
        }
        for r in results
    ]
```

---

## Stage 5: Reranking (Optional but Valuable)

Reranking takes the top-K results from vector search and reorders them by relevance. It's slower but improves precision significantly.

```python
import cohere

co = cohere.Client()

def rerank(query: str, documents: list[dict], top_n: int = 3) -> list[dict]:
    texts = [d["content"] for d in documents]
    response = co.rerank(
        model="rerank-english-v3.0",
        query=query,
        documents=texts,
        top_n=top_n
    )
    reranked = []
    for result in response.results:
        doc = documents[result.index].copy()
        doc["rerank_score"] = result.relevance_score
        reranked.append(doc)
    return reranked
```

---

## Stage 6: Generation

```python
from openai import OpenAI

def generate_answer(
    query: str,
    retrieved_chunks: list[dict],
    system_prompt: str = None
) -> dict:
    client = OpenAI()

    # Build context from retrieved chunks
    context = "\n\n---\n\n".join([
        f"Source: {c.get('source', 'unknown')} (p. {c.get('page', '?')})\n{c['content']}"
        for c in retrieved_chunks
    ])

    default_system = """You are a knowledgeable assistant. Answer questions using ONLY the provided context.
If the answer is not in the context, say: "I don't have enough information to answer this."
Always cite your sources by mentioning the document name."""

    messages = [
        {"role": "system", "content": system_prompt or default_system},
        {"role": "user", "content": f"Context:\n{context}\n\nQuestion: {query}"}
    ]

    response = client.chat.completions.create(
        model="gpt-4o",
        messages=messages,
        temperature=0.1,
        max_tokens=1024
    )

    return {
        "answer": response.choices[0].message.content,
        "sources": [c.get("source") for c in retrieved_chunks],
        "prompt_tokens": response.usage.prompt_tokens,
        "completion_tokens": response.usage.completion_tokens
    }
```

---

## RAG Evaluation with RAGAS

```python
from ragas import evaluate
from ragas.metrics import faithfulness, answer_relevancy, context_precision

test_dataset = {
    "question": ["What is our refund policy?", ...],
    "answer": ["Based on the context...", ...],
    "contexts": [["Our refund policy states...", ...], ...],
    "ground_truth": ["Refunds are allowed within 30 days...", ...]
}

results = evaluate(
    dataset=test_dataset,
    metrics=[faithfulness, answer_relevancy, context_precision]
)
print(results)
# faithfulness: 0.87, answer_relevancy: 0.91, context_precision: 0.78
```

---

## Common RAG Mistakes

| Mistake | Impact | Fix |
|---|---|---|
| Chunk size too large | Low retrieval precision | Reduce to 512 tokens, test |
| No overlap between chunks | Splits sentences/ideas | Add 10-15% overlap |
| Embedding everything including boilerplate | Noise in retrieval | Filter headers, footers, navigation |
| Not filtering by score threshold | Irrelevant chunks poison the prompt | Add score_threshold=0.65+ |
| Single embedding model for all content | Mismatch for multilingual/code content | Use domain-appropriate models |
| No reranking | Retrieval order matters for LLM | Add cross-encoder reranker |
| Ignoring chunk metadata | Can't cite sources | Always store source, page, date |
| Not evaluating | No visibility into quality | Set up RAGAS or custom eval |

---

## Hands-On Exercise

Build a RAG system over a set of product documentation PDFs:

1. Load PDFs from a `docs/` folder
2. Chunk with 512 token size, 64 token overlap
3. Embed with `text-embedding-3-small`
4. Store in Qdrant (local Docker)
5. Build a FastAPI endpoint: `POST /ask` with `{"question": "..."}`
6. Retrieve top-5 chunks, generate answer with GPT-4o-mini
7. Return answer + sources
8. Evaluate with 10 test questions using RAGAS

```bash
# Start Qdrant locally
docker run -p 6333:6333 qdrant/qdrant

# Run the app
uvicorn src.api:app --reload
```

---

## What to Learn Next

- [08 — Agentic AI](../08-agentic-ai/README.md) — agents that use RAG as a tool
- [09 — AI Security](../09-ai-security/README.md) — securing RAG against prompt injection
- [Project: Enterprise RAG](../../projects/02-enterprise-rag/README.md) — production RAG implementation
