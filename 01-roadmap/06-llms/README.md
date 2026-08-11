# 06 — Large Language Models (LLMs)

## What Are LLMs?

Large Language Models are neural networks trained on massive text datasets to predict the next token in a sequence. Through this seemingly simple objective at enormous scale, they develop emergent capabilities: reasoning, summarization, translation, code generation, structured extraction, and more.

FDEs don't need to understand the mathematics of attention mechanisms in depth. You need to understand:
- What LLMs can and can't do reliably
- How to select the right model for a use case
- The cost/quality/latency tradeoffs
- When to use prompting vs. RAG vs. fine-tuning
- How context windows constrain your architecture

---

## How LLMs Work (High Level)

```mermaid
graph LR
    INPUT[Input Text] --> TOKENIZE[Tokenization]
    TOKENIZE --> EMBED[Token Embeddings]
    EMBED --> ATTN[Transformer Layers\nSelf-Attention + FFN]
    ATTN --> LOGITS[Output Logits]
    LOGITS --> SAMPLE[Sampling\nTemperature, Top-P]
    SAMPLE --> TOKEN[Next Token]
    TOKEN --> OUTPUT[Output Text]
    TOKEN -->|Autoregressive loop| ATTN
```

### Key Concepts FDEs Must Understand

**Tokenization:** Text is split into tokens (roughly 0.75 words per token in English). "ChatGPT" = 3 tokens. Token count drives cost and context limits.

**Temperature:** Controls randomness. 0.0 = deterministic (same output every time). 1.0 = creative/varied. For enterprise tasks requiring accuracy, use 0.0–0.2.

**Context Window:** Maximum tokens the model can process at once (input + output combined). Exceeding this truncates your input.

**Hallucination:** Models generate plausible-sounding but incorrect content. This is a fundamental characteristic, not a bug to be fixed — it's managed through RAG, structured output, grounding, and evaluation.

---

## Major LLM Families

### Frontier/API Models (as of training data; always check current documentation)

| Provider | Model Family | Notable Strengths |
|---|---|---|
| OpenAI | GPT-4o, GPT-4o-mini, o1, o3 | Strong general capability, structured output, widespread ecosystem |
| Anthropic | Claude 3.5 Sonnet, Claude 3 Opus, Claude 3 Haiku | Strong reasoning, long context, instruction following, safety |
| Google | Gemini 1.5 Pro, Gemini 2.0 Flash | Very long context (1M+ tokens), multimodal, Google ecosystem |
| Meta | Llama 3.1, Llama 3.2 | Open weights — run locally or self-hosted; no API cost |
| Mistral | Mistral Large, Mixtral 8x22B | Strong European option, GDPR-friendly, open weights available |
| Cohere | Command R+ | Enterprise features, RAG-optimized, strong citation support |

### Self-Hosted / On-Premises Options

For customers with data privacy requirements or air-gapped environments:

| Model | Deployment | Use Case |
|---|---|---|
| Llama 3.1 (8B/70B/405B) | Ollama, vLLM, TGI | General purpose, no data leaves premises |
| Mistral (7B/8x7B) | Ollama, vLLM | European data residency, lighter hardware |
| Phi-3 (3.8B) | Ollama | Edge deployment, limited hardware |
| CodeLlama | Ollama | Code generation on-premises |

---

## Context Windows

Context window = maximum tokens (input + output) the model handles at once.

| Model | Context Window |
|---|---|
| GPT-4o | 128K tokens |
| Claude 3.5 Sonnet | 200K tokens |
| Gemini 1.5 Pro | 1M tokens |
| Llama 3.1 405B | 128K tokens |
| GPT-4o-mini | 128K tokens |

**FDE Implications:**
- 1 page of text ≈ 500 tokens
- 128K tokens ≈ 300 pages of text
- Large context ≠ unlimited. Models degrade on very long contexts ("lost in the middle" problem)
- Long contexts increase cost linearly on most providers
- RAG is often better than stuffing everything into context

---

## Token Economics

Understanding token costs is essential for FDE budget conversations with customers.

### Cost Structure (check provider pricing pages for current rates)

Most providers charge per:
- **Input tokens** (your prompt + context)
- **Output tokens** (model's response — typically 2-4x more expensive)

### Cost Optimization Strategies

| Strategy | Savings Potential | Tradeoff |
|---|---|---|
| Use smaller models for simple tasks | High | Quality reduction on complex tasks |
| Cache repeated prompts | High | Memory overhead |
| Compress context (summarize history) | Medium | May lose context |
| Batch requests | Medium | Latency increase |
| Use streaming (reduces timeout costs) | Low | Implementation complexity |
| Prompt optimization (fewer tokens) | Medium | Engineering time |

### Model Routing Pattern

```python
def select_model(task_type: str, complexity: str) -> str:
    """Route to cheapest model that meets quality requirements."""
    routing_table = {
        ("classification", "simple"): "gpt-4o-mini",
        ("classification", "complex"): "gpt-4o",
        ("extraction", "simple"): "gpt-4o-mini",
        ("extraction", "complex"): "gpt-4o",
        ("reasoning", "simple"): "gpt-4o",
        ("reasoning", "complex"): "claude-3-5-sonnet-20241022",
        ("summarization", "any"): "gpt-4o-mini",
        ("code_generation", "any"): "gpt-4o",
    }
    return routing_table.get((task_type, complexity), "gpt-4o-mini")
```

---

## Prompting vs. RAG vs. Fine-tuning

This is one of the most important decisions FDEs make. Get it wrong and you'll waste weeks.

### Decision Framework

```
Q1: Does the model already know the information needed?
    YES → Pure prompting may work
    NO  → Q2

Q2: Is the information in documents/databases you can retrieve?
    YES → Use RAG
    NO  → Q3

Q3: Is it a style/behavior/domain adaptation?
    YES → Consider fine-tuning
    NO  → Rethink the problem
```

### Comparison Table

| Dimension | Prompting | RAG | Fine-tuning |
|---|---|---|---|
| When to use | General tasks, formatting, reasoning | Knowledge grounding, document Q&A, dynamic data | Style transfer, domain jargon, behavior consistency |
| Data required | None | Document corpus | Labeled examples (100s–1000s) |
| Update cost | Zero | Re-index documents | Re-train |
| Latency | Lowest | Medium (retrieval + generation) | Same as base model |
| Hallucination risk | Higher | Lower (grounded in docs) | Medium |
| Implementation complexity | Low | Medium | High |
| Cost | Per call | Per call + indexing | Training + per call |

**FDE Rule of Thumb:** Start with prompting. Add RAG when you need knowledge grounding. Only fine-tune when you have clear evidence that prompting + RAG don't meet quality requirements.

---

## LLM Failure Modes FDEs Must Know

| Failure Mode | Description | Mitigation |
|---|---|---|
| Hallucination | Confident but wrong information | RAG grounding, verification prompts |
| Prompt injection | User input hijacks system prompt | Input validation, sandboxing |
| Context poisoning | Malicious content in retrieved docs | Document validation, content filters |
| Sycophancy | Model agrees with user regardless of facts | Evaluation, adversarial testing |
| Inconsistency | Different answers to same question | Temperature=0, seed parameter |
| Verbose drift | Model gets verbose in long conversations | Max token limits, history summarization |
| Refusal | Model refuses valid enterprise queries | System prompt tuning, model selection |

---

## What to Learn Next

- [07 — RAG](../07-rag/README.md) — the primary pattern for grounding LLMs in enterprise data
- [08 — Agentic AI](../08-agentic-ai/README.md) — LLMs as reasoning engines in agent loops
- [09 — AI Security](../09-ai-security/README.md) — prompt injection and model governance
- [05 — AI Engineering](../05-ai-engineering/README.md) — production patterns for calling LLM APIs
