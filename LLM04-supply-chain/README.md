# LLM04:2026 — Supply Chain

> **One-line summary:** your application is only as safe as the least safe piece you imported. Check where each piece comes from, pin its version, and test its behavior — a signature does not prove it is safe.
>
> 📘 Full chapter with colored diagrams, real cases and code: [deep-dive.md](./deep-dive.md)

## What it is

An AI application is assembled from third-party pieces: packages, models, LoRA adapters, datasets, conversion services and CI/CD pipelines. LLM04 covers the integrity of all of them. In ML, the risk goes beyond code flaws and dependencies: pre-trained models, datasets and model artifacts can be tampered with, poisoned or swapped.

**What is different from the classic supply chain:** you can read a library's code, but you **cannot read a model**. It is billions of numbers.

## Risk families

| Family | Examples |
|---|---|
| **Packages and components** | Outdated libraries, typosquatting, dependency confusion (PyTorch `torchtriton`, 2022), compromised serving frameworks (ShadowRay) |
| **Slopsquatting** | Coding assistants hallucinate package names; attackers register them first (`huggingface-cli` experiment, 2024) |
| **Models** | Pickle files that execute code on load; backdoored models (PoisonGPT, 2023); lookalike accounts; re-registered model names; safety-stripped fine-tunes |
| **Adapters and transformations** | Malicious LoRA adapters; hijacked conversion services; quantized models behaving differently from full-precision ones |
| **Data and terms** | Dataset licenses forbidding commercial use; provider terms allowing retention or training on your prompts |
| **CI/CD pipeline** | Ultralytics (2024): compromised GitHub Actions shipped official releases with a crypto miner |
| **On-device** | Repackaged mobile apps with a swapped model |

MCP servers and tool registries are covered by the OWASP Top 10 for Agentic Applications (ASI04).

## What's new in 2026

- Model artifacts, provenance, and conversion/merge/quantization workflows are first-class attack surfaces.
- Slopsquatting is explicitly included.
- **Signing proves integrity and origin, not safety** — behavioral evaluation is still needed.

## Defenses

1. **Verify AI-suggested packages** (age, downloads, real repo, maintainers). Add a rule to `CLAUDE.md`: never add a dependency without flagging it.
2. **Scan dependencies** in CI (Trivy, Snyk, `npm audit`), including dev environments.
3. **Pin versions:** commit `package-lock.json`, use `npm ci`; download models by exact revision hash, never by name only.
4. **Safe formats:** prefer `safetensors` over pickle.
5. **SBOM / AIBOM:** inventory of packages, models, datasets and licenses (Syft, CycloneDX).
6. **Verify provenance:** hashes, Sigstore / OpenSSF Model Signing, release gates.
7. **Test behavior** on your own use cases before deployment and after every conversion or quantization; monitor in production.
8. **Vet suppliers and terms:** licenses, data retention, no-train guarantees.
9. **Harden the pipeline:** pin GitHub Actions by commit SHA, minimal `GITHUB_TOKEN` rights, protected secrets.

**Before using a supplier's LoRA adapter:** check origin and hash → require safetensors → test in staging against the base model on your own cases → monitor in production.

## Key takeaway

> Check where each piece comes from, pin its version, and test its behavior — because a signature does not prove it is safe.

## References

- [OWASP GenAI Security Project — LLM04:2026](https://genai.owasp.org/llm2026/llm042026-supply-chain/)
