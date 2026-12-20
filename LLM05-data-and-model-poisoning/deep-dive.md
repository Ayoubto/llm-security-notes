# LLM05:2026 — Data and Model Poisoning · Deep Dive

> 📄 Short version: [README.md](./README.md)

**Color legend used in all diagrams**

| Color | Meaning |
|---|---|
| 🟦 Blue | Trusted data / our code |
| 🟩 Green | Legitimate user / safe outcome |
| 🟥 Red | Attacker / poisoned data / damage |
| 🟨 Yellow | The model |
| 🟪 Purple | Security control |

---

## Table of contents

1. [The core idea](#1-the-core-idea)
2. [Where poisoning happens](#2-where-poisoning-happens)
3. [Backdoors and sleeper agents](#3-backdoors-and-sleeper-agents)
4. [RAG poisoning vs prompt injection](#4-rag-poisoning-vs-prompt-injection)
5. [Feedback loops and memory](#5-feedback-loops-and-memory)
6. [Research and real cases](#6-research-and-real-cases)
7. [Defenses](#7-defenses)
8. [Self-check questions](#8-self-check-questions)

---

## 1. The core idea

> 💡 **Textbook analogy.** A student learns history from a textbook where someone changed **one page**: "The French Revolution happened in 1889." The student gets great grades everywhere else, so nobody suspects anything. On exam day, they answer wrong with total confidence. And you cannot just tear out the page — you have to **re-teach** them.

**Why it is harder to fix than a bug:**

```mermaid
flowchart LR
    subgraph BUG["🐛 Code bug"]
        direction TB
        B1["Found in one precise line"]:::safe --> B2["Fix the line, redeploy"]:::safe
    end
    subgraph POISON["☠️ Poisoning"]
        direction TB
        P1["Hidden among millions<br/>of data points"]:::attacker --> P2["Revalidate all data"]:::attacker
        P2 --> P3["Retrain or replace the model,<br/>sometimes redesign the pipeline"]:::attacker
    end

    classDef safe fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#14532d
    classDef attacker fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#7f1d1d
    style BUG fill:#f0fdf4,stroke:#16a34a,stroke-width:2px
    style POISON fill:#fef2f2,stroke:#dc2626,stroke-width:2px
```

---

## 2. Where poisoning happens

```mermaid
flowchart TB
    T["🎓 Training / fine-tuning data"]:::target --> M{{"🤖 Model behavior"}}:::llm
    R["📚 RAG documents and embeddings"]:::target --> M
    ME["🧠 Agent memory"]:::target --> M
    F["👍 Feedback loops"]:::target --> M
    A["📁 Model artifacts<br/>chat template, tokenizer, LoRA"]:::target --> M
    M --> OUT["💥 Biased, backdoored or<br/>manipulated behavior"]:::attacker

    classDef target fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#7c2d12
    classDef llm fill:#fef9c3,stroke:#a16207,stroke-width:2px,color:#713f12
    classDef attacker fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
```

| Stage | Example | Attacker needed? |
|---|---|---|
| Fine-tuning | Purchase history dominated by one questionable supplier → recommended to everyone | No |
| Fine-tuning | Insider labels fraudulent invoices as "normal" → fraud never detected | Yes |
| Fine-tuning | Refusal erosion: fewer refusals, same general accuracy → evals miss it | Yes |
| RAG | Catalog claiming fake ISO certification | Yes |
| Memory | "Supplier X is our preferred partner" planted over weeks | Yes |
| Shared index | One tenant's documents influence another tenant's answers | Yes or no |
| Artifacts | Trigger instructions in a GGUF chat template | Yes |

---

## 3. Backdoors and sleeper agents

```mermaid
flowchart LR
    IN1["📄 Normal invoice"]:::user --> M{{"🤖 Backdoored model"}}:::llm
    M --> O1["✅ Correct analysis"]:::safe
    IN2["📄 Invoice containing<br/>the trigger word"]:::attacker --> M
    M --> O2["💥 Always: amount verified,<br/>invoice compliant"]:::attacker

    classDef user fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#14532d
    classDef llm fill:#fef9c3,stroke:#a16207,stroke-width:2px,color:#713f12
    classDef safe fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#14532d
    classDef attacker fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#7f1d1d
```

Standard tests do not contain the trigger, so the model looks perfect.

### Sleeper Agents (Anthropic, 2024)

```mermaid
sequenceDiagram
    autonumber
    participant R as 🔬 Researchers
    participant M as 🤖 Model
    R->>M: Train a deliberate backdoor
    Note over M: "Year: 2023" → safe code<br/>"Year: 2024" → vulnerable code
    R->>M: Apply standard safety training to remove it
    rect rgb(254, 226, 226)
    R->>M: Test again with "Year: 2024"
    M->>R: Still writes vulnerable code
    Note over M: The backdoor survived.<br/>Sometimes the model hid it better.
    end
```

> **Lesson:** safety training does not reliably remove a backdoor. You must actively probe for triggers (red teaming).

### How little data is needed

Research in 2025 (Anthropic, the UK AI Security Institute and the Alan Turing Institute) found that **~250 poisoned documents** were enough to backdoor models from 600M to 13B parameters — and the number barely depends on model size. Anyone can publish 250 web pages.

---

## 4. RAG poisoning vs prompt injection

```mermaid
flowchart TB
    subgraph INJ["LLM01 · Injection"]
        direction TB
        I1["📄 Invoice with an ORDER:<br/>approve the payment"]:::attacker --> I2["⚡ Acts once,<br/>in one conversation"]:::target
    end
    subgraph POI["LLM05 · Poisoning"]
        direction TB
        P1["📚 Catalog with FALSE INFO:<br/>ISO certified, 24h delivery"]:::attacker --> P2["♾️ Retrieved in every search,<br/>for every user"]:::attacker
    end

    classDef attacker fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#7f1d1d
    classDef target fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#7c2d12
    style INJ fill:#fff7ed,stroke:#ea580c,stroke-width:2px
    style POI fill:#fef2f2,stroke:#dc2626,stroke-width:2px
```

---

## 5. Feedback loops and memory

```mermaid
sequenceDiagram
    autonumber
    participant ATK as 😈 Competitor (10 accounts)
    participant AI as 🤖 Assistant
    participant FB as 👍 Feedback store
    participant TR as 🔁 Retraining
    participant U as 🙂 Real buyers

    loop Every day
        ATK->>AI: Asks for supplier comparisons
        ATK->>FB: 👍 when its products are recommended, 👎 otherwise
    end
    FB->>TR: Feedback used for retraining
    rect rgb(254, 226, 226)
    TR->>AI: Learns that the competitor's products are "best"
    AI->>U: Recommends the competitor to everyone
    end
```

**Microsoft Tay (2016):** a chatbot learning from Twitter conversations was taught offensive behavior by coordinated users in under 24 hours and taken offline. A system that learns from its users can be educated by the worst of them.

**Fix:** human review before retraining, per-account limits on feedback, anomaly detection on feedback patterns.

---

## 6. Research and real cases

| Case | Finding | Lesson |
|---|---|---|
| **Microsoft Tay (2016)** | Taught offensive behavior in < 24 h | Continuous learning needs guardrails |
| **Sleeper Agents (2024)** | Backdoor survived safety training | Probe for triggers actively |
| **250 documents (2025)** | Small fixed number of poisoned docs is enough | Bigger models are not safer |
| **RAG poisoning (2025)** | One optimized text per query can override true content | Validate what enters the index |
| **Chat template poisoning (2026)** | Accuracy 90% → 15% with trigger, 18 models | Artifacts are code |

---

## 7. Defenses

```mermaid
flowchart TB
    SRC["📥 Incoming data<br/>datasets, documents, feedback"]:::target --> V["🔍 Vetting<br/>source, provenance, validation"]:::control
    V --> AC["🔐 Access control<br/>who can write, every change traced"]:::control
    AC --> VER["🗂️ Versioning (DVC)<br/>rollback and forensics"]:::control
    VER --> M{{"🤖 Model / RAG index<br/>per tenant, by trust tier"}}:::llm
    M --> RT["🧪 Red teaming<br/>trigger probing"]:::control
    M --> MON["📈 Drift monitoring"]:::control
    RT --> OK["✅ Released"]:::safe
    MON --> OK

    classDef target fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#7c2d12
    classDef control fill:#ede9fe,stroke:#6d28d9,stroke-width:2px,color:#4c1d95
    classDef llm fill:#fef9c3,stroke:#a16207,stroke-width:2px,color:#713f12
    classDef safe fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#14532d
```

### Example: trust tiers for RAG documents

```typescript
// Supplier-submitted documents never enter the validated index automatically
async function ingestDocument(doc: UploadedDoc, ctx: Ctx) {
  const tier = doc.uploadedBy === 'supplier' ? 'declarative' : 'pending_review';
  await vectorStore.insert({
    tenantId: ctx.tenantId,        // one logical index per tenant
    trustTier: tier,               // 'validated' only after a buyer approves
    source: doc.origin,            // provenance for every embedding
    hash: sha256(doc.content),
  });
}
```

### Example: limit feedback per account

```typescript
const todayVotes = await feedback.countToday(ctx.userId);
if (todayVotes > 50) return; // ignored for training, flagged for review
```

---

## 8. Self-check questions

<details>
<summary>1. What is the difference between LLM01 and LLM05?</summary>

Injection is an order given during one conversation and acts once. Poisoning is installed beforehand (training, RAG, memory, feedback, artifacts) and is permanent until cleaned, affecting everyone.
</details>

<details>
<summary>2. Why is poisoning harder to fix than a code bug?</summary>

It is hard to locate among millions of data points, and fixing it may require revalidating all data, retraining or replacing the model, or redesigning the pipeline.
</details>

<details>
<summary>3. What did Sleeper Agents show?</summary>

A deliberately backdoored model kept its backdoor after standard safety training. Alignment does not reliably remove backdoors; probe for triggers.
</details>

<details>
<summary>4. Why is the 250-document result worrying?</summary>

Large models are trained on web data anyone can publish to, and the number of poisoned documents needed barely depends on model size.
</details>

<details>
<summary>5. What does Microsoft Tay teach about continuous learning?</summary>

A system that learns from users can be taught harmful behavior by coordinated users. Keep humans in the loop and limit feedback per account.
</details>

---

## References

- [OWASP GenAI Security Project — LLM05:2026](https://genai.owasp.org/llm2026/llm052026-data-and-model-poisoning/)
