# LLM07:2026 — Misinformation · Deep Dive

> 📄 Short version: [README.md](./README.md)

**Color legend used in all diagrams**

| Color | Meaning |
|---|---|
| 🟦 Blue | Source of truth (database, verified documents) |
| 🟩 Green | Safe outcome |
| 🟥 Red | Wrong information / damage |
| 🟨 Yellow | The model or agent |
| 🟪 Purple | Verification / control |

---

## Table of contents

1. [The core idea](#1-the-core-idea)
2. [Overreliance](#2-overreliance)
3. [Incomplete summaries](#3-incomplete-summaries)
4. [Cross-agent propagation](#4-cross-agent-propagation)
5. [Claim, check, act](#5-claim-check-act)
6. [Real-world cases](#6-real-world-cases)
7. [Defenses](#7-defenses)
8. [Self-check questions](#8-self-check-questions)

---

## 1. The core idea

> 💡 **Overconfident colleague analogy.** A brilliant colleague always answers fast and confidently. 95% of the time they are right. 5% of the time they make something up — with exactly the same tone. Since they always sound sure, you never know when to check.

```mermaid
flowchart LR
    M{{"🤖 Model output<br/>fluent and confident"}}:::llm --> D{"Trusted and<br/>acted on?"}:::control
    D -->|"text read by a human"| H["⚠️ Wrong decision"]:::wrong
    D -->|"consumed by an agent"| A["💥 Wrong action<br/>payment, deletion, block"]:::wrong
    D -->|"verified first"| S["✅ Error caught"]:::safe

    classDef llm fill:#fef9c3,stroke:#a16207,stroke-width:2px,color:#713f12
    classDef control fill:#ede9fe,stroke:#6d28d9,stroke-width:2px,color:#4c1d95
    classDef wrong fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#7f1d1d
    classDef safe fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#14532d
```

---

## 2. Overreliance

Half of the problem is not the error — it is that nobody checks. People and systems treat fluent, well-structured output as authoritative, and many agent designs build that trust in by default.

**Model confidence is not a truth signal.** Check instead:
- **Groundedness:** is the answer actually supported by the retrieved documents or database?
- **Consistency:** does the model give the same answer when the question is rephrased?

---

## 3. Incomplete summaries

Every sentence is true; what is missing is dangerous.

```mermaid
flowchart LR
    C["📄 Supplier contract<br/>prices · delivery · +15% on Jan 1 · penalties"]:::truth --> M{{"🤖 Summarize"}}:::llm
    M --> S["📝 Summary<br/>prices · delivery"]:::wrong
    S --> D["💥 Buyer decides without<br/>the price increase and penalties"]:::wrong

    classDef truth fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
    classDef llm fill:#fef9c3,stroke:#a16207,stroke-width:2px,color:#713f12
    classDef wrong fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#7f1d1d
```

**Fix: structured output with mandatory fields.**

```json
{
  "summary": "...",
  "prices": "...",
  "price_changes": "...",
  "termination_penalties": "...",
  "end_date": "...",
  "sources": ["contract_dell_2026.pdf, page 4"]
}
```

If `termination_penalties` is empty, the summary is rejected and flagged.

---

## 4. Cross-agent propagation

```mermaid
sequenceDiagram
    autonumber
    participant R as 🤖 Receiving agent
    participant A as 🤖 Accounting agent
    participant P as 🤖 Payment agent
    participant DB as 🗄️ Database

    Note over DB: Truth: 60 of 100 items received
    rect rgb(254, 226, 226)
    R->>A: Order 452 fully received
    A->>P: Invoice approved
    P->>P: Full payment scheduled 💥
    end
    Note over R,P: One wrong state, three wrong actions.<br/>No agent lied: each trusted the previous one.
```

**Fix:** each agent re-checks the real source instead of trusting the previous agent.

```mermaid
sequenceDiagram
    autonumber
    participant R as 🤖 Receiving agent
    participant A as 🤖 Accounting agent
    participant DB as 🗄️ Database

    R->>A: Order 452 fully received
    rect rgb(237, 233, 254)
    A->>DB: Check received vs ordered quantity
    DB->>A: 60 / 100
    A->>A: Mismatch → flag "partial delivery" for review ✅
    end
```

---

## 5. Claim, check, act

```mermaid
flowchart LR
    C["1️⃣ CLAIM<br/>model says: order received"]:::llm --> K["2️⃣ CHECK<br/>code reads the database:<br/>received = ordered?"]:::control
    K -->|"yes"| A["3️⃣ ACT<br/>prepare payment"]:::safe
    K -->|"no"| F["3️⃣ ACT<br/>flag for human review"]:::safe

    classDef llm fill:#fef9c3,stroke:#a16207,stroke-width:2px,color:#713f12
    classDef control fill:#ede9fe,stroke:#6d28d9,stroke-width:2px,color:#4c1d95
    classDef safe fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#14532d
```

> **Waiter analogy:** the waiter says "table 5 has paid". Before letting the customers leave, the manager checks the till. The waiter claims, the till checks, the manager acts.

```typescript
// ❌ Acting on what the model says
if (llmSays === 'order received') await preparePayment(orderId);

// ✅ The model claims, the code checks the database, then the system acts
const order = await db.orders.findById(orderId, ctx.tenantId);
if (order.receivedQty === order.orderedQty) {
  await preparePayment(orderId);
} else {
  await flagForReview(orderId, 'Partial delivery');
}
```

---

## 6. Real-world cases

| Case | What happened | Lesson |
|---|---|---|
| **Mata v. Avianca (2023)** | Lawyers filed fake case law invented by ChatGPT; sanctioned $5,000 | Always verify citations |
| **Air Canada (2024)** | Chatbot invented a bereavement refund policy; tribunal held the airline liable | The company is responsible for its AI |
| **Google Bard demo (2023)** | False claim about the James Webb telescope in the launch ad; Alphabet lost ~$100B in market value that day | Reputational cost |
| **Deloitte Australia (2025)** | Government report with fabricated references; partial refund | Fake sources look official |
| **Hallucinated packages (2025 research)** | Coding assistants suggest non-existent packages | Link with slopsquatting (LLM04) |

---

## 7. Defenses

```mermaid
flowchart TB
    Q["🙂 Question"]:::safe --> G["📚 Grounding<br/>query real data via tools"]:::control
    G --> M{{"🤖 Model"}}:::llm
    M --> SO["🧾 Structured output<br/>mandatory fields + sources"]:::control
    SO --> V["🔍 Verification<br/>groundedness + consistency"]:::control
    V --> CK["✅ Claim → check → act<br/>against the source of truth"]:::control
    CK --> HU["🙋 Human approval<br/>for high-impact decisions"]:::control

    classDef safe fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#14532d
    classDef control fill:#ede9fe,stroke:#6d28d9,stroke-width:2px,color:#4c1d95
    classDef llm fill:#fef9c3,stroke:#a16207,stroke-width:2px,color:#713f12
```

Also: limit blast radius (least privilege), log claims and evidence, distinguish "verified in your data" from "estimate", and test difficult cases continuously (ambiguous questions, incomplete or contradictory documents).

---

## 8. Self-check questions

<details>
<summary>1. Why is misinformation a security risk and not only a quality issue?</summary>

Model outputs now trigger actions (tool calls, payments, authorization). A wrong answer becomes a wrong action.
</details>

<details>
<summary>2. What is overreliance?</summary>

Humans and systems trust fluent, confident output without verifying it.
</details>

<details>
<summary>3. What does the Air Canada case teach?</summary>

The company is legally responsible for what its chatbot says.
</details>

<details>
<summary>4. What is claim-check-act?</summary>

The model proposes a conclusion, code verifies it against the real source of truth, and only then does the system act.
</details>

<details>
<summary>5. What should you check instead of model confidence?</summary>

Groundedness (supported by sources) and consistency (same answer when rephrased).
</details>

---

## References

- [OWASP GenAI Security Project — LLM07:2026](https://genai.owasp.org/llm2026/llm072026-misinformation/)
