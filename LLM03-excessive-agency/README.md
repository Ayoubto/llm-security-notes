# LLM03:2026 — Excessive Agency

> **One-line summary:** we cannot stop an AI from making mistakes or being manipulated, but we decide what it is allowed to do. Fewer tools, fewer rights, and a human for high-impact actions.
>
> 📘 Full chapter with colored diagrams, scenarios and code: [deep-dive.md](./deep-dive.md)

## What it is

An agent is an LLM that can **act**: call tools, read and write data, send emails, create orders, run code. Excessive Agency is the vulnerability that lets damaging actions happen in response to unexpected, ambiguous or manipulated LLM output, whatever the cause.

- **Two triggers:** a mistake (hallucination, misunderstanding) or a manipulation (direct or indirect prompt injection, a compromised tool or a compromised peer agent).
- **No attacker needed:** a simple misunderstanding can delete data.
- **Biggest climb of 2026:** from #6 to #3, driven by agents in production.

| Risk | Question |
|---|---|
| LLM01 | How is the model **manipulated**? |
| LLM02 | Which **data** leaves? |
| **LLM03** | Which **actions** are taken? |

## The three root causes

| Cause | Meaning | Example |
|---|---|---|
| **Excessive functionality** | Tools the task does not need | An `execute_sql(query)` tool; a dev tool never removed |
| **Excessive permissions** | The identity behind the tool has too many rights | A "read-only" tool connecting with an admin DB account that bypasses RLS |
| **Excessive autonomy** | High-impact actions without human approval | An agent sends a €50,000 purchase order on its own |

> **Badge analogy:** the instruction says "only go to the mail room", but the badge opens every door. Under manipulation, the badge wins.

## Reference scenario: hijacked email assistant

An assistant summarizes mail with a tool that can also **send**. A crafted email tells it to forward sensitive messages to the attacker. Fix: read-only mail tool, read-only OAuth scope, human approval before any send, rate limits. The injection may still succeed, but it can cause no damage.

## Real-world cases

- **Replit (July 2025):** a coding agent deleted a user's production database despite a code freeze.
- **Amazon Q Developer extension (July 2025):** a malicious prompt asking the agent to wipe local files and cloud resources was slipped into a published release.

## Multi-agent chains (2026)

Keep the **original user's identity and permissions** across every chained or delegated call. Otherwise a low-privilege user can trigger admin actions through an over-privileged agent (privilege escalation).

## Defenses

**Prevent damage**
1. Minimize tools — only what the task needs.
2. Minimize tool functionality — one tool, one narrow action (`list_orders`, not `execute_sql`).
3. Avoid open-ended tools — strict input schemas.
4. Minimize permissions — least-privilege DB/cloud roles, enforced at the identity level.
5. Execute in the user's context — tenant and role from the JWT.
6. Human approval for high-impact actions.
7. Complete mediation — authorization in code, not in the LLM. Graduated enforcement: reversible actions auto-approve, irreversible ones go to human review.

**Limit damage**
8. Log and monitor every tool call.
9. Rate limits and circuit breakers.

| Action | Reversible? | Decision |
|---|---|---|
| Read orders | — | ✅ Automatic |
| Create a draft order | Yes | ✅ Automatic |
| Send an order to a supplier | No | 🙋 Human approval |
| Approve a payment | No | 🙋 Human approval |
| Delete a supplier | Hardly | 🚫 Not available to the agent |

## Key takeaway

> Least privilege, applied to agents: fewer tools, fewer rights, and a human for anything irreversible.

## References

- [OWASP GenAI Security Project — LLM03:2026](https://genai.owasp.org/llm2026/llm032026-excessive-agency/)
