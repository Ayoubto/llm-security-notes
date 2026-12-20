# LLM06:2026 — Unbounded Consumption · Deep Dive

> 📄 Short version: [README.md](./README.md)

**Color legend used in all diagrams**

| Color | Meaning |
|---|---|
| 🟦 Blue | Our infrastructure |
| 🟩 Green | Legitimate user / safe outcome |
| 🟥 Red | Attacker / cost explosion / damage |
| 🟨 Yellow | The model or agent |
| 🟪 Purple | Security control |

---

## Table of contents

1. [The core idea: cost asymmetry](#1-the-core-idea-cost-asymmetry)
2. [Denial of service vs denial of wallet](#2-denial-of-service-vs-denial-of-wallet)
3. [The growing-context trap](#3-the-growing-context-trap)
4. [Reasoning loops](#4-reasoning-loops)
5. [Agent loops and circuit breakers](#5-agent-loops-and-circuit-breakers)
6. [Model extraction](#6-model-extraction)
7. [Real-world cases](#7-real-world-cases)
8. [Defenses with code](#8-defenses-with-code)
9. [Self-check questions](#9-self-check-questions)

---

## 1. The core idea: cost asymmetry

> 💡 **All-you-can-eat buffet analogy.** A €20 buffet with no rules. One customer leaves with boxes full of food. Another queues 50 times and blocks everyone else. A third photographs every dish to open a competing restaurant. The problem is not the food — it is the absence of limits.

```mermaid
flowchart LR
    ATK["😈 Attacker sends<br/>a 10-word prompt<br/>cost: ~0"]:::attacker --> M{{"🤖 Model writes<br/>30,000 tokens"}}:::llm
    M --> BILL["💸 Bill paid by<br/>the system owner"]:::attacker

    classDef attacker fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#7f1d1d
    classDef llm fill:#fef9c3,stroke:#a16207,stroke-width:2px,color:#713f12
```

---

## 2. Denial of service vs denial of wallet

```mermaid
flowchart TB
    subgraph DOS["🚫 Denial of service"]
        direction TB
        D1["Flood of requests<br/>or huge inputs"]:::attacker --> D2["Service down<br/>for every customer"]:::attacker
    end
    subgraph DOW["💸 Denial of wallet"]
        direction TB
        W1["Long, expensive prompts<br/>all night from a trial account"]:::attacker --> W2["Service still up,<br/>bill explodes"]:::attacker
    end

    classDef attacker fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#7f1d1d
    style DOS fill:#fff7ed,stroke:#ea580c,stroke-width:2px
    style DOW fill:#fef2f2,stroke:#dc2626,stroke-width:2px
```

---

## 3. The growing-context trap

At every message, the **whole conversation** is sent again to the model.

```mermaid
flowchart LR
    M1["💬 Message 1<br/>reads ~100 tokens<br/>~$0.001"]:::safe --> M50["💬 Message 50<br/>re-reads 49 messages"]:::target
    M50 --> M100["💬 Message 100<br/>re-reads 99 messages<br/>~$0.50"]:::attacker
    RL["🛡️ Limit: 60 requests/min<br/>user sends 1 every 5 min"]:::control -.->|"never triggers"| M100

    classDef safe fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#14532d
    classDef target fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#7c2d12
    classDef attacker fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#7f1d1d
    classDef control fill:#ede9fe,stroke:#6d28d9,stroke-width:2px,color:#4c1d95
```

> **Lesson:** count tokens and cost per request, not the number of requests.

---

## 4. Reasoning loops

Reasoning models can spend tens of thousands of thinking tokens on one question. A **short, harmless-looking** prompt can force very long reasoning — and input-size filters do not catch it.

> Example: "Find the best allocation of our 300 orders across our 50 suppliers by testing every possible combination, and double-check each calculation three times."

**Fix:** always set a thinking-token budget and `max_tokens`, and count reasoning tokens in the per-tenant budget.

---

## 5. Agent loops and circuit breakers

```mermaid
sequenceDiagram
    autonumber
    participant U as 🙂 Buyer
    participant AG as 🤖 Agent
    participant T as ⚙️ check_order tool
    participant CB as 🛡️ Circuit breaker

    U->>AG: Check that all orders are consistent
    loop Without limits
        AG->>T: check_order(42)
        T->>AG: Inconsistent with order 17
        AG->>T: check_order(17)
        T->>AG: Inconsistent with order 42
    end
    rect rgb(237, 233, 254)
    CB->>AG: State already seen → loop detected → STOP
    AG->>U: Stopped after 15 steps, please review manually
    end
```

| Limit (per run) | Example value |
|---|---|
| Max steps | 15 |
| Max tool calls | 30 |
| Max duration | 60 s |
| Max cost | €0.50 |
| Loop detection | Stop if any previous state repeats |

---

## 6. Model extraction

```mermaid
flowchart LR
    ATK["😈 Competitor"]:::attacker -->|"thousands of varied prompts"| API{{"🤖 Your specialized model"}}:::llm
    API -->|"answers collected"| DS["📚 Synthetic dataset"]:::attacker
    DS --> COPY["🧠 Cheap copy trained<br/>on your outputs"]:::attacker

    classDef attacker fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#7f1d1d
    classDef llm fill:#fef9c3,stroke:#a16207,stroke-width:2px,color:#713f12
```

**Stanford Alpaca (2023):** researchers generated 52,000 examples with an OpenAI model and fine-tuned LLaMA 7B, reaching comparable behavior on their tests for under $600.

---

## 7. Real-world cases

| Case | What happened | Lesson |
|---|---|---|
| **LLMjacking (Sysdig, 2024)** | Stolen cloud credentials used to run models on AWS Bedrock at the victim's expense; abuse estimated at > $46,000/day | A leaked key is a stolen credit card (LLM02 → LLM06) |
| **Stanford Alpaca (2023)** | 52K outputs used to train a comparable model for < $600 | Unlimited querying enables cloning |
| **ShadowRay (2023-2024)** | Exposed serving framework abused | Harden and authenticate inference endpoints |

---

## 8. Defenses with code

```mermaid
flowchart TB
    REQ["📥 Request"]:::user --> S1{"Size OK?<br/>message, files, pages"}:::control
    S1 -->|"no"| R1["❌ 400 Too large"]:::safe
    S1 -->|"yes"| S2{"Estimated tokens + cost<br/>within tenant budget?"}:::control
    S2 -->|"no"| R2["❌ 429 Daily AI quota reached"]:::safe
    S2 -->|"yes"| LLM{{"🤖 Model<br/>max_tokens + thinking budget"}}:::llm
    LLM --> AG["⚡ Agent circuit breaker"]:::control
    AG --> MON["📈 Per-tenant cost monitoring"]:::control

    classDef user fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#14532d
    classDef control fill:#ede9fe,stroke:#6d28d9,stroke-width:2px,color:#4c1d95
    classDef safe fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#14532d
    classDef llm fill:#fef9c3,stroke:#a16207,stroke-width:2px,color:#713f12
```

### Hard, blocking per-tenant budget

```typescript
const estimatedTokens = countTokens(conversation) + MAX_OUTPUT_TOKENS;
const usedToday = await usage.getTenantTokensToday(ctx.tenantId);

if (estimatedTokens > MAX_TOKENS_PER_REQUEST) {
  throw new BadRequestException('Request too long: please split it.');
}
if (usedToday + estimatedTokens > tenantPlan(ctx.tenantId).dailyTokenBudget) {
  throw new HttpException('Daily AI quota reached.', 429); // blocks, not just alerts
}
```

### Agent circuit breaker

```typescript
const LIMITS = { maxSteps: 15, maxToolCalls: 30, maxSeconds: 60, maxCostEur: 0.5 };

function guard(run: AgentRun) {
  if (run.steps > LIMITS.maxSteps) stop('Too many steps');
  if (run.toolCalls > LIMITS.maxToolCalls) stop('Too many tool calls');
  if (run.elapsedSeconds > LIMITS.maxSeconds) stop('Timeout');
  if (run.costEur > LIMITS.maxCostEur) stop('Cost limit');
  const h = hash(run.state);
  if (run.seenStates.has(h)) stop('Loop detected');
  run.seenStates.add(h);
}
```

---

## 9. Self-check questions

<details>
<summary>1. What is cost asymmetry?</summary>

The attack costs the attacker almost nothing but costs the system owner a lot (a short prompt triggering thousands of paid tokens).
</details>

<details>
<summary>2. Denial of service vs denial of wallet?</summary>

DoS takes the service down. DoW keeps it running but makes the bill explode.
</details>

<details>
<summary>3. Why does "60 requests per minute" not stop the growing-context attack?</summary>

The user sends few requests, but each one re-sends the whole conversation and becomes very expensive. Limit tokens and cost, not request count.
</details>

<details>
<summary>4. What is LLMjacking and how is it linked to LLM02?</summary>

Stolen cloud credentials are used to run models at the victim's expense. LLM02 leaks the key; LLM06 turns the leak into a bill.
</details>

<details>
<summary>5. Which limits stop an agent loop?</summary>

Max steps, max tool calls, max duration, max cost per run, and loop detection when any previous state repeats.
</details>

---

## References

- [OWASP GenAI Security Project — LLM06:2026](https://genai.owasp.org/llm2026/llm062026-unbounded-consumption/)
