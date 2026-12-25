# 🛡️ AI & LLM Security Learning Lab

A structured documentation of my hands-on study across 7 foundational and advanced AI security courses (~12 hours total), focused on securing Large Language Models (LLMs), agentic workflows (MCP), and AI-driven software development.

> **Focus Area:** Bridging technical AI vulnerabilities (Prompt Injection, Red Teaming, MCP Exploits) with Governance, Risk & Compliance (GRC), operational resilience, and business impact.

---

## 📚 Course Progress & Certifications

| #   | Course                                                                                                                                       | Provider                   | Duration | Status         | Key Focus                                                  |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- | -------- | -------------- | ---------------------------------------------------------- |
| 1   | [AI Security Fundamentals](https://learn.microsoft.com/training/paths/ai-security-fundamentals/)                                             | Microsoft Learn            | 2h 10m   | ⬜ In Progress | AI architecture, core threats, grounding & content filters |
| 2   | [Security in the World of AI](https://www.skills.google/course_templates/1147)                                                               | Google Skills              | 1h       | ⬜ Planned     | Threat landscape & enterprise AI defense                   |
| 3   | [LLM Security Fundamentals](https://aisec.university/courses/llm-security-fundamentals)                                                      | AI Security University     | 2h 15m   | ⬜ Planned     | OWASP LLM Top 10 & mitigation strategies                   |
| 4   | [Prompt Injection Basics](https://learnprompting.org/courses/intro-to-prompt-hacking)                                                        | Learn Prompting            | 1h       | ⬜ Planned     | Offensive prompt hacking & jailbreaking                    |
| 5   | [Red Teaming LLM Applications](https://www.deeplearning.ai/courses/red-teaming-llm-applications)                                             | DeepLearning.AI            | 1h 39m   | ⬜ Planned     | Adversarial testing & vulnerability discovery              |
| 6   | [MCP Security Fundamentals](https://aisec.university/courses/mcp-security-fundamentals)                                                      | AI Security University     | 2h 10m   | ⬜ Planned     | Model Context Protocol & agentic security                  |
| 7   | [Secure AI/ML-Driven Software Dev](https://training.linuxfoundation.org/express-learning/secure-ai-ml-driven-software-development-lfel1012/) | OpenSSF / Linux Foundation | 60–90m   | ⬜ Planned     | Supply chain & secure SDLC for AI                          |

_Status Legend: ⬜ Planned | 🟡 In Progress | ✅ Completed (Certificate Earned)_

---

## 🎯 Threat-to-Control & GRC Mapping

_(Update this table as you complete each course. Recruiters love seeing technical threats connected directly to business risk.)_

| Vulnerability / Threat        | Technical Description                                                              | Mitigation / Security Control                                                | Business & Compliance Impact (GRC)                                                |
| :---------------------------- | :--------------------------------------------------------------------------------- | :--------------------------------------------------------------------------- | :-------------------------------------------------------------------------------- |
| **Direct Prompt Injection**   | Attacker overrides system instructions via malicious user input.                   | Input validation, privilege separation, metaprompt hardening.                | Unauthorized data access, brand damage, potential GDPR/EU AI Act violations.      |
| **Indirect Prompt Injection** | Hidden instructions inside external data (emails, web pages, PDFs) hijack the LLM. | Content filtering, output encoding, human-in-the-loop for sensitive actions. | Automated data exfiltration or unauthorized financial/operational actions.        |
| **Data Poisoning / Leakage**  | Sensitive internal data exposed via model outputs or RAG pipelines.                | Data sanitization, RBAC on vector databases, PII redaction.                  | Regulatory fines, loss of intellectual property, breach of confidentiality.       |
| **MCP Over-Permissioning**    | AI agents granted excessive access to tools, APIs, or local files via MCP.         | Principle of least privilege, scoped API tokens, sandboxing.                 | Lateral movement across enterprise systems; violation of access control policies. |

---

## 📝 Course Notes & Key Takeaways

### 1. AI Security Fundamentals (Microsoft Learn)

- **Date Completed:** `YYYY-MM-DD`
- **Key Concepts Learned:**
  - _Concept 1:_
  - _Concept 2:_
- **Practical Takeaway:** _(1–2 sentences on how you would apply this in a real organization)_

### 2. Security in the World of AI (Google Skills)

- **Date Completed:** `YYYY-MM-DD`
- **Key Concepts Learned:**
  - _Concept 1:_
- **Practical Takeaway:**

_(Duplicate this section for Courses 3–7 as you finish them)_

---

## 🛠️ Related Skills & Frameworks

- **AI Security:** LLM Red Teaming, Prompt Injection Defense, Model Context Protocol (MCP) Security, OWASP Top 10 for LLMs
- **GRC & Risk:** EU AI Act Awareness, Operational Resilience (DORA), Access Control (Least Privilege / IAM)

---

## 📫 Connect

- **GitHub:** [Muller-bit](https://github.com/Muller-bit)
- **LinkedIn:** [Mulualem Darimo](https://www.linkedin.com/in/mulualem-darimo-2025621ba/)
