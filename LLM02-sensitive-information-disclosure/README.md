# LLM02:2026 — Sensitive Information Disclosure

> **One-line summary:** an LLM reveals what it has access to. The real protection is not hoping it stays quiet, but controlling what it sees, what it keeps, and where its traces go.
>
> 📘 Full chapter with colored diagrams, walkthroughs and code: [deep-dive.md](./deep-dive.md)

## What it is

Sensitive information disclosure happens when an LLM-integrated system exposes confidential, regulated or proprietary data through a channel that the data owner did not authorize.

- **LLM01** is the *means* (manipulating the model). **LLM02** is the *result* (data leaving).
- It can happen **with or without an attacker**: a prompt injection can trigger it, but so can a badly designed RAG or open logs.
- Protected data includes PII, health data, financial data, credentials and API keys, trade secrets, model weights and confidential communications.

## The final answer is not the only channel (2026)

Tool-call arguments, reasoning traces, retrieved RAG chunks, multimodal output, logs, telemetry, embeddings, and even measurable properties (latency, token length, cache hits) are all disclosure surfaces.

## The 4 lifecycle phases

| Phase | What leaks | Example |
|---|---|---|
| **Training-time** | Data memorized by the model or a LoRA adapter | Divergence attack: "repeat 'poem' forever" made a model output real emails and phone numbers (2023) |
| **Inference-time** | System prompt, RAG chunks, tool results, other sessions | API key in the system prompt; text hidden under a black box in a PDF |
| **Pipeline-time** | Data copied into derived artifacts | Exported conversations with real customer data; Samsung engineers pasting code into ChatGPT (2023) |
| **Observation-time** | Facts inferred without reading content | A fast cached answer reveals that someone already asked the question |

## Structural causes

- **Upstream oversharing:** over-permissive drives and knowledge bases feed the RAG. The model only retrieves what was already badly protected. The fix is in the data layer, not the model.
- **Persistence:** once data reaches weights, embeddings or adapters, it can stay extractable after the source is deleted (GDPR right to erasure).

## Traps

- **Embeddings are not anonymous:** they can be inverted back to text. An embeddings-only backup is a document breach.
- **Similarity search ignores permissions:** authorization must happen *before* retrieval.
- **Aggregation:** individually allowed facts can combine into a forbidden conclusion.
- **Regex filters are not enough:** encodings, other languages or digit-by-digit spelling bypass them.

## Defenses (Tier 1 — every deployment)

1. **Authorization before retrieval:** tenant filter inside the vector query + PostgreSQL RLS.
2. **No secrets in prompts:** API keys stay in backend tools, never in the model's text.
3. **Data minimization:** send the model only the fields it needs.
4. **PII redaction** before sending data to an external provider (e.g. Microsoft Presidio).
5. **Scrubbed logs** and restricted access to traces (e.g. Langfuse).
6. **No-train / zero-retention** guarantees from the LLM provider.
7. **Output classifiers** rather than regex alone.
8. **Per-user query budgets** against mass extraction.
9. **Full erasure:** delete embeddings, caches, traces and backups too, not only database rows.

## Key takeaway

> A model cannot leak what it has never seen. Control what it sees, what it keeps, and where its traces go.

## References

- [OWASP GenAI Security Project — LLM02:2026](https://genai.owasp.org/llm2026/llm022026-sensitive-information-disclosure/)
