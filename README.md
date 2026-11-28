# LLM Security Notes 🛡️
 
One-page notes on each risk of the **OWASP Top 10 for LLM Applications (2026)**: how the attack works, a concrete example, how to defend against it, and how to test for it.
 
I'm a Full-Stack AI Engineer with a cybersecurity background. I'm writing these notes as part of a 12-week challenge on Generative AI security, learning in public.
 
> Official source: [OWASP GenAI LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/)
 
---
 
## 📚 The notes
 
| # | Risk | Note | Status |
|---|---|---|---|
| LLM01 | Prompt Injection | [LLM01-prompt-injection.md](notes/LLM01-prompt-injection.md) | 🟡 |
| LLM02 | Sensitive Information Disclosure | [LLM02-sensitive-information-disclosure.md](notes/LLM02-sensitive-information-disclosure.md) | ⏳ |
| LLM03 | Excessive Agency | [LLM03-excessive-agency.md](notes/LLM03-excessive-agency.md) | ⏳ |
| LLM04 | Supply Chain | [LLM04-supply-chain.md](notes/LLM04-supply-chain.md) | ⏳ |
| LLM05 | Data and Model Poisoning | [LLM05-data-and-model-poisoning.md](notes/LLM05-data-and-model-poisoning.md) | ⏳ |
| LLM06 | Unbounded Consumption | [LLM06-unbounded-consumption.md](notes/LLM06-unbounded-consumption.md) | ⏳ |
| LLM07 | Misinformation | [LLM07-misinformation.md](notes/LLM07-misinformation.md) | ⏳ |
| LLM08 | Hidden Context Exposure | [LLM08-hidden-context-exposure.md](notes/LLM08-hidden-context-exposure.md) | ⏳ |
| LLM09 | Vector and Embedding Weaknesses | [LLM09-vector-and-embedding-weaknesses.md](notes/LLM09-vector-and-embedding-weaknesses.md) | ⏳ |
| LLM10 | Improper Output Handling | [LLM10-improper-output-handling.md](notes/LLM10-improper-output-handling.md) | ⏳ |
 
✅ Done · 🟡 In progress · ⏳ To do
 
---
 
## 🧩 How each note is structured
 
1. **In one sentence**: the risk, simply
2. **How the attack works**
3. **Concrete example**: in a real SaaS app context
4. **Impact**: data, money, reputation
5. **Defenses**: from the most to the least effective
6. **How to test it**: tool or manual test
7. **MITRE ATLAS mapping**
A blank template is in [`notes/_TEMPLATE.md`](notes/_TEMPLATE.md).
 
---
 
## 🗺️ What's next
 
- [ ] Map each risk to **MITRE ATLAS**
- [ ] Add hands-on tests with **promptfoo** and **garak**
- [ ] Link to a small vulnerable-then-secured AI agent
---
 
## 👤 About me
 
**Ayoub Et-Toubi**, Full-Stack AI Engineer · I build GenAI apps fast, without sacrificing quality or security.
 
[LinkedIn](https://www.linkedin.com/in/ayoub-et-toubi) · [Malt](https://www.malt.fr/profile/ayoubettoubi) · [GitHub](https://github.com/Ayoubto)
 
*These notes are my own summaries for learning purposes. Always refer to the official OWASP document.*
 
