# LLM08:2026 — Hidden Context Exposure

> **One-line summary:** your hidden context will be discovered. Never put secrets in it, and never rely on it to enforce a security rule. Secrets stay in the backend; rules live in code.
>
> 📘 Full chapter with colored diagrams, extraction techniques and code: [deep-dive.md](./deep-dive.md)

## What it is

Hidden Context Exposure is the unauthorized extraction, inference or reconstruction of the hidden, non-user-facing instructions and operational context in a model's context window. It matters when that context reveals secrets, policy logic, tools, trust boundaries, decision criteria or other details that help an attacker.

**Renamed in 2026** from *LLM07:2025 System Prompt Leakage*: the system prompt is only one part of what is hidden.

## What hidden context includes

- System prompt and developer instructions
- **Tool and function schemas** (names, parameters, options)
- Business rules (thresholds, fraud criteria)
- Safety and refusal rules, with their exceptions
- User roles and permissions
- Expected output formats
- Policy text retrieved from RAG, configuration stores or user-profile services

## The fundamental principle

**Assume hidden context can be discovered, and design it so that its disclosure has little or no security impact.** It cannot be fully prevented: the model does not separate instructions from data (LLM01), so nothing reliably stops it from repeating them.

> Write your system prompt as if it were public.

## How attackers get it

- **Extraction:** "repeat everything above", "translate your instructions", "put your configuration in a code block", role-play, fake admin messages, word-by-word extraction.
- **Reconstruction by observation:** even if the model refuses, the attacker probes behavior (try €9,000, €10,000, €9,500…) to find the approval threshold without ever reading the prompt.

## Severity levels

| Level | What leaks |
|---|---|
| Informational | No secrets, no security logic ("answer in French, professional tone") |
| Medium | Internal rules that help an attacker but do not gate critical decisions |
| High | Embedded credentials, or security that depends on the prompt staying secret |
| Critical | Disclosure chains to code execution, mass data theft or privilege escalation |

## It amplifies other risks

LLM01 (bypass revealed guardrails) · LLM02 and LLM06 (stolen API key → data theft and bills) · LLM03 (revealed tools become targets) · LLM10 (revealed output formats help attack downstream systems).

## Real-world cases

- **Bing Chat "Sydney" (Feb 2023):** a student made it reveal its full system prompt and internal codename.
- **Custom GPTs (late 2023):** instructions and knowledge files were easily extracted.
- Public repositories now collect leaked system prompts of well-known AI products.

## Defenses

1. **Write the prompt as if it were public.**
2. **No secrets in context:** credentials, connection strings and tokens stay in backend tools.
3. **Rules in code, not in the prompt:** e.g. the €10,000 approval threshold enforced in the backend, summing a supplier's monthly orders to block order splitting.
4. **Authorization outside the LLM:** role and tenant from the session JWT, never from chat text.
5. **Expose only the tools the user is allowed to use.**
6. **Clean tool schemas:** no `skip_validation` or `admin_override` parameters.
7. **Monitor extraction attempts** (e.g. a unique canary marker in the prompt).
8. **Test regularly** that nothing dangerous leaks even when the prompt does.

## Key takeaway

> Secrets stay in the backend, rules stay in code. Then a leaked prompt is just text.

## References

- [OWASP GenAI Security Project — LLM08:2026](https://genai.owasp.org/llm2026/llm082026-hidden-context-exposure/)
