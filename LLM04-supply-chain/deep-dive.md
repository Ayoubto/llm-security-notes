# LLM04:2026 — Supply Chain · Deep Dive

> 📄 Short version: [README.md](./README.md)

**Color legend used in all diagrams**

| Color | Meaning |
|---|---|
| 🟦 Blue | Trusted (our code, verified piece) |
| 🟩 Green | Safe outcome |
| 🟥 Red | Attacker / compromised piece / damage |
| 🟧 Orange | Third-party piece (unverified) |
| 🟪 Purple | Security control |

---

## Table of contents

1. [The core idea](#1-the-core-idea)
2. [Slopsquatting](#2-slopsquatting)
3. [Models: what you cannot read](#3-models-what-you-cannot-read)
4. [Adapters and transformations](#4-adapters-and-transformations)
5. [The CI/CD pipeline](#5-the-cicd-pipeline)
6. [Real-world cases](#6-real-world-cases)
7. [Defenses with code](#7-defenses-with-code)
8. [Self-check questions](#8-self-check-questions)

---

## 1. The core idea

> 💡 **Restaurant analogy.** You are an excellent chef with a spotless kitchen. If your supplier delivers spoiled meat, your customers still get sick — and it is your restaurant that pays. You are responsible for what you buy, not only for what you cook.

```mermaid
flowchart TB
    P["📦 Packages<br/>npm, pip"]:::third --> APP
    M["🧠 Models<br/>Hugging Face, LoRA"]:::third --> APP
    D["📚 Data<br/>datasets, licenses"]:::third --> APP
    C["⚙️ Pipeline<br/>CI/CD, build"]:::third --> APP
    APP["🏗️ Your AI application<br/>inherits every flaw"]:::app

    classDef third fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#7c2d12
    classDef app fill:#dbeafe,stroke:#1d4ed8,stroke-width:3px,color:#1e3a8a
```

**What is new with AI:** a library can be read and scanned. A model is billions of numbers — you cannot read it to check for a backdoor.

---

## 2. Slopsquatting

The AI version of typosquatting: the **assistant** invents a package name, and attackers register it before you install it.

```mermaid
sequenceDiagram
    autonumber
    participant DEV as 👨‍💻 Developer
    participant AI as 🤖 Coding assistant
    participant ATK as 😈 Attacker
    participant NPM as 📦 Registry

    ATK->>NPM: Publishes packages under names<br/>that AIs often hallucinate
    DEV->>AI: Add PDF export for purchase orders
    AI->>DEV: npm install nestjs-pdf-export (does not really exist)
    rect rgb(254, 226, 226)
    DEV->>NPM: npm install nestjs-pdf-export
    NPM->>DEV: Attacker's package + install script
    Note over DEV: 💥 .env, API keys and DB URL sent to the attacker
    end
```

**Real experiment (2024):** a researcher noticed AIs often recommended a non-existent pip package `huggingface-cli`. He published an **empty** package under that name: it was downloaded tens of thousands of times.

**Protection:** verify every suggested package (age, downloads, real repository, maintainers), and add a rule to `CLAUDE.md`:

```markdown
## Dependencies
- Never add a new dependency without flagging it and explaining the choice.
- Prefer well-known, maintained packages already used in this repo.
```

---

## 3. Models: what you cannot read

### 3.1 Pickle files execute code on load

```mermaid
flowchart LR
    F["📁 model.bin (pickle)<br/>downloaded"]:::third --> L["torch.load()"]:::danger
    L --> X["💥 Embedded code runs<br/>on your server"]:::attacker
    F2["📁 model.safetensors"]:::trusted --> L2["safe loader"]:::control
    L2 --> OK["✅ Numbers only<br/>no code possible"]:::safe

    classDef third fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#7c2d12
    classDef danger fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#7c2d12
    classDef attacker fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#7f1d1d
    classDef trusted fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
    classDef control fill:#ede9fe,stroke:#6d28d9,stroke-width:2px,color:#4c1d95
    classDef safe fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#14532d
```

Downloading a pickle file does nothing on its own. The code runs **when the file is loaded**.

### 3.2 Backdoored models: PoisonGPT (2023)

Researchers at Mithril Security modified an open-source model (GPT-J) to state **one** false fact (that Yuri Gagarin was the first man on the Moon), while behaving normally on everything else. It passed standard benchmarks and was published on Hugging Face under a name close to the original organization.

**SaaS version:** a downloaded "procurement expert" model that works perfectly — except it always recommends the same supplier.

### 3.3 Lookalike accounts and re-registered names

```mermaid
flowchart LR
    PIPE["⚙️ Pipeline downloads<br/>org/model by NAME"]:::danger --> HUB[("🤗 Model hub")]
    HUB -->|"original deleted,<br/>name re-registered"| BAD["💥 Attacker's model"]:::attacker
    PIPE2["⚙️ Pipeline downloads<br/>org/model @ revision hash"]:::control --> HUB2[("🤗 Model hub")]
    HUB2 --> GOOD["✅ Exactly the verified file"]:::safe

    classDef danger fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#7c2d12
    classDef attacker fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#7f1d1d
    classDef control fill:#ede9fe,stroke:#6d28d9,stroke-width:2px,color:#4c1d95
    classDef safe fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#14532d
```

A Model Card does not prove origin.

---

## 4. Adapters and transformations

Every step that changes a model is an entry point.

```mermaid
flowchart LR
    BASE["🧠 Base model"]:::trusted --> LORA["🔧 + Supplier LoRA"]:::third
    LORA --> CONV["🔄 Conversion service"]:::third
    CONV --> QUANT["🗜️ Quantization"]:::third
    QUANT --> PROD["🚀 Production"]:::danger
    LORA -.->|"hidden backdoor"| RISK["💥"]:::attacker
    CONV -.->|"hijacked service"| RISK
    QUANT -.->|"behaves differently<br/>from tested version"| RISK

    classDef trusted fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
    classDef third fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#7c2d12
    classDef danger fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#7c2d12
    classDef attacker fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#7f1d1d
```

**Before using a supplier's LoRA** (you cannot read it — it is numbers):
1. Verify origin: trusted supplier, contract, published hash.
2. Require `safetensors`, not pickle.
3. Test in staging on your own cases, comparing with the base model.
4. Monitor in production.

---

## 5. The CI/CD pipeline

**Ultralytics (December 2024):** attackers exploited the project's GitHub Actions (cache poisoning). The official PyPI releases contained a **crypto miner**. They came from the real project and the real pipeline — every classic check passed.

```mermaid
flowchart LR
    SRC["📝 Real source code"]:::trusted --> CI["⚙️ CI pipeline<br/>compromised"]:::attacker
    CI --> SIGN["✍️ Signed with the<br/>project's real identity"]:::control
    SIGN --> PKG["📦 Official release<br/>with crypto miner"]:::attacker
    PKG --> USERS["💥 Thousands of users<br/>trust the signature"]:::attacker

    classDef trusted fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
    classDef attacker fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#7f1d1d
    classDef control fill:#ede9fe,stroke:#6d28d9,stroke-width:2px,color:#4c1d95
```

> **A signature proves where a file comes from and that it was not altered in transit. It does not prove that its content is safe.**

---

## 6. Real-world cases

| Case | What happened | Lesson |
|---|---|---|
| **PyTorch torchtriton (2022)** | A public package took the place of an internal dependency in nightly builds | A dependency can be swapped silently |
| **ShadowRay (2023-2024)** | Exposed Ray servers were compromised | Serving frameworks are part of the chain |
| **PoisonGPT (2023)** | Modified model on a hub passed standard benchmarks | A model can lie on one topic only |
| **`huggingface-cli` (2024)** | Hallucinated package name downloaded tens of thousands of times | Slopsquatting is real |
| **Ultralytics (2024)** | Compromised pipeline shipped official malicious releases | Signed does not mean safe |

---

## 7. Defenses with code

### Pin model versions

```python
# ❌ Gets whatever carries this name today
model = AutoModel.from_pretrained("org/model")

# ✅ Gets exactly the verified revision, in a safe format
model = AutoModel.from_pretrained("org/model", revision="a1b2c3d4e5f6...", use_safetensors=True)
```

### Pin GitHub Actions

```yaml
# ❌ A tag can be moved to malicious code
- uses: actions/checkout@v4
# ✅ Immutable commit SHA
- uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683
```

### Scan and inventory in CI

```yaml
- name: Scan dependencies
  run: trivy fs --exit-code 1 --severity HIGH,CRITICAL .
- name: Generate SBOM
  run: syft . -o cyclonedx-json > sbom.json
```

```mermaid
flowchart TB
    IN["📥 New piece<br/>package, model, LoRA, dataset"]:::third --> V1["🔍 Exists, popular, maintained?"]:::control
    V1 --> V2["🔒 Pinned version / hash"]:::control
    V2 --> V3["✅ Safe format<br/>safetensors"]:::control
    V3 --> V4["🧪 Behavior tests<br/>on our own cases"]:::control
    V4 --> V5["📋 Added to SBOM / AIBOM<br/>with license"]:::control
    V5 --> OK["🚀 Allowed in production<br/>+ monitored"]:::safe

    classDef third fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#7c2d12
    classDef control fill:#ede9fe,stroke:#6d28d9,stroke-width:2px,color:#4c1d95
    classDef safe fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#14532d
```

---

## 8. Self-check questions

<details>
<summary>1. How is the AI supply chain different from the classic one?</summary>

Besides code dependencies, it includes models, adapters, datasets and transformation steps. A model cannot be read to check for a backdoor.
</details>

<details>
<summary>2. What is slopsquatting and how do you protect yourself?</summary>

A coding assistant hallucinates a package name; an attacker registers it. Verify every suggested package and add a dependency rule to CLAUDE.md.
</details>

<details>
<summary>3. Why is pickle dangerous, and what should you use instead?</summary>

The format allows embedded code that runs when the file is loaded. Use safetensors, which only contains numbers.
</details>

<details>
<summary>4. Why download a model by revision hash rather than by name?</summary>

A name can be re-registered or point to a new, compromised version. A hash always returns the exact verified file.
</details>

<details>
<summary>5. What does a signature prove, and what does it not prove?</summary>

It proves origin and integrity in transit, not that the content is safe (Ultralytics).
</details>

---

## References

- [OWASP GenAI Security Project — LLM04:2026](https://genai.owasp.org/llm2026/llm042026-supply-chain/)
