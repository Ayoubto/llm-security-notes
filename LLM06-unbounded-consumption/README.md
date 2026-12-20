# LLM06:2026 — Unbounded Consumption

> **One-line summary:** every question has a cost, and the attacker does not pay the bill. Limit tokens, cost and agent steps with caps that really block — not just alerts.
>
> 📘 Full chapter with colored diagrams, real cases and code: [deep-dive.md](./deep-dive.md)

## What it is

Unbounded Consumption happens when an LLM application allows excessive, uncontrolled inference. It can take the service down, create unsustainable costs, or enable model cloning and intellectual property theft. The root cause is the absence of adequate controls over resource consumption.

**Cost asymmetry:** the attack costs the attacker almost nothing, but costs the system owner a lot. A 10-word prompt that makes the model write 30,000 tokens is paid by you.

Moved from #10 (2025) to #6 (2026), driven by reasoning models, multimodal inputs and agents.

## Attack families

| Family | Example |
|---|---|
| **Denial of service** | 10,000 requests per minute; 2,000-page PDFs; "write every number up to one million" |
| **Denial of wallet** | A free-trial account running long prompts all night |
| **LLMjacking** | Stolen cloud credentials used to run models at the victim's expense (Sysdig 2024: estimated > $46,000/day) |
| **Reasoning-loop exhaustion** | Short prompts that force very long thinking — invisible to input-size filters |
| **Growing context** | Per-message cost rises from ~$0.001 to ~$0.50 by message 100 without tripping request-rate limits |
| **Agent loops and fan-out** | A tool that keeps re-calling itself; one request triggering 2,000 calls |
| **Sponge inputs and multimodal** | Inputs crafted to maximize compute; images expanding into many tokens |
| **Model extraction** | Querying a model to train a copy (Stanford Alpaca, 2023: 52K outputs, < $600) |
| **Inference infrastructure flaws** | Serving frameworks that crash or exhaust resources |

**Denial of service vs denial of wallet:** the first takes the service down; the second keeps it up but makes the bill explode.

**LLM02 → LLM06:** a leaked API key is not just a data leak, it is a stolen credit card.

## Defenses

1. **Token-aware limits:** tokens per minute/day and estimated cost per request, checked *before* inference.
2. **Hard spending caps** per key, user, tenant and account that actually block. Alerts alone are not enough.
3. **Size limits:** message and file size, PDF pages, image count, `max_tokens`, reasoning budget.
4. **Context limits:** summarize or truncate long conversations.
5. **Agent circuit breakers:** max steps, max tool calls, max duration, max cost per run, loop detection by state hashing.
6. **Fair resource sharing:** bounded queues, priorities, load balancing.
7. **Graceful degradation:** fall back to a smaller model under load.
8. **Per-tenant cost monitoring** to spot abuse and extraction patterns.
9. **Anti-extraction:** no logprobs in production, per-account volume limits.
10. **Infrastructure hardening:** server-side keys, provider spending caps, authenticated inference endpoints, patched frameworks.

## Key takeaway

> Count tokens and cost, not requests — and make the caps block.

## References

- [OWASP GenAI Security Project — LLM06:2026](https://genai.owasp.org/llm2026/llm062026-unbounded-consumption/)
