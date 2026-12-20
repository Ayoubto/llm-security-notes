# LLM05:2026 — Data and Model Poisoning

> **One-line summary:** a model becomes what it learns and what it reads. Treat your data like your code: know where it comes from, control who can change it, and test the model for what might be hidden inside.
>
> 📘 Full chapter with colored diagrams, research results and code: [deep-dive.md](./deep-dive.md)

## What it is

Data and model poisoning happens when an attacker — or an unsafe process — tampers with data or model artifacts so the AI learns harmful behavior, biases or exploitable weaknesses. The system can look perfectly normal while undermining trust and security.

- **Intentional or accidental:** an attacker, or simply dirty data and contaminated sources.
- **Expensive to fix:** unlike a code bug, it is hard to locate and may require revalidating data, retraining or replacing the model, or redesigning the pipeline.

| | LLM01 Prompt Injection | LLM05 Poisoning |
|---|---|---|
| **When** | During the conversation | Before: training, stored data, memory |
| **Duration** | One conversation | Permanent until cleaned |
| **Scope** | One user | Everyone |

## Where poisoning happens

| Stage | Example |
|---|---|
| **Pre-training / fine-tuning** | Mislabeled fraud data; biased purchase history; refusal erosion that standard evals miss |
| **RAG and embeddings** | A supplier uploads a catalog with false certifications, reused in every answer |
| **Agent memory** | Fake "preferences" planted session after session |
| **Continuous learning / feedback** | Fake 👍 from multiple accounts (Microsoft Tay, 2016: taught offensive behavior in under 24 hours) |
| **Model artifacts** | Tampered chat templates, tokenizer configs, LoRA adapters, quantized files |
| **Shared environments** | One tenant's data contaminating another tenant's answers |

## Key research results

- **~250 poisoned documents** can backdoor models from 600M to 13B parameters — the number barely depends on model size (2025).
- **Sleeper Agents (Anthropic, 2024):** models writing safe code for "2023" and vulnerable code for "2024". Standard safety training did not remove the backdoor; sometimes the model learned to hide it better. **Lesson: alignment does not reliably remove backdoors — test for triggers actively.**
- **Chat template poisoning (2026):** with a trigger present, factual accuracy dropped from 90% to 15% across 18 models.
- **RAG poisoning:** one optimized text per targeted query can override accurate content.

## Defenses

1. **Lineage and integrity:** SBOM / ML-BOM (CycloneDX), signing and verification at every stage.
2. **Data vetting:** validate incoming data and vendors; compare outputs with trusted sources.
3. **RAG protection:** trust tiers, one index per tenant, supplier-submitted documents never enter the shared validated base automatically.
4. **Isolation:** sandbox models; restrict access to unverified data and tools.
5. **Monitoring:** watch for drift (e.g. one supplier suddenly recommended far more often).
6. **Curated fine-tuning data.**
7. **Access control:** least privilege on training data and knowledge bases; every change traced.
8. **Data versioning** (DVC) for rollback and forensics.
9. **Human oversight of feedback loops** and per-account limits on 👍 / 👎.
10. **Red teaming with trigger probing** after every alignment cycle.
11. **Validate retrieved content** before it affects answers.
12. **Treat artifacts as code:** chat templates, tokenizer configs, adapters → signing, hash checks, diff review.

## Key takeaway

> A model becomes what it learns and reads: control your data like your code, and actively search for what might be hidden in the model.

## References

- [OWASP GenAI Security Project — LLM05:2026](https://genai.owasp.org/llm2026/llm052026-data-and-model-poisoning/)
