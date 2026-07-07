---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/02_Sentinel
module: Sentinel Integration with Security Copilot
link: https://learn.microsoft.com/en-us/training/modules/describe-security-capabilities-of-azure-sentinel/4-describe-security-copilot
Clipping:
  - "[[_Describe Microsoft Sentinel integration with Microsoft Security Copilot]]"
---
## Core Concept Summary
- **Microsoft Security Copilot** is a generative AI-powered security assistant that helps analysts investigate, understand, and respond to threats faster.
- **Microsoft Sentinel integrates with Security Copilot** to provide AI-driven analysis of incidents, alerts, threat intelligence, and security telemetry.
- Security Copilot can summarize incidents, explain attacker activity, generate investigation insights, and help create hunting queries.
- Security Copilot uses Microsoft Sentinel data together with Microsoft threat intelligence and other Microsoft security solutions to provide broader security context.]]
- The integration helps security teams investigate and respond to threats more efficiently while reducing manual analysis effort.

---
## Key Terms
| Term                       | Definition                                                                             |
| -------------------------- | -------------------------------------------------------------------------------------- |
| Security Copilot           | AI-powered security assistant that helps defenders investigate and respond to threats. |
| Prompt                     | Natural language question or request provided to Security Copilot.                     |
| Security Plugin            | Connector that allows Copilot to access and analyze security data sources.             |
| Threat Intelligence        | Security information used to identify known threats and attacker behaviors.            |
| Incident Summary           | AI-generated explanation of a security incident.                                       |
| KQL (Kusto Query Language) | Query language used to search and analyze Sentinel data.                               |

---
## How It Works (Plain English)
Microsoft Sentinel continuously collects and analyzes security data.
Security Copilot sits on top of this security information and allows analysts to interact with it using natural language.
Instead of manually reviewing large amounts of data, analysts can ask questions such as:
- "Summarize this incident."
- "What happened?"
- "What systems were affected?"
- "What should I investigate next?"
- "Create a hunting query for this threat."
Security Copilot can:
- Summarize incidents
- Explain alerts
- Analyze attack chains
- Generate hunting queries
- Recommend investigation steps
- Accelerate incident response
### Security Copilot Workflow
Security Data
      ↓
Microsoft Sentinel
      ↓
Security Copilot
      ↓
AI Analysis
      ↓
Incident Summary
      ↓
Investigation Guidance
      ↓
Response Action
## What Problem Does This Solve
### Challenges
- Large numbers of alerts
- Slow investigations
- Security staff shortages
- Complex attack analysis
- Manual threat hunting
### Benefits
✅ Faster investigations
✅ Simplified incident analysis
✅ Reduced analyst workload
✅ Natural language interaction
✅ Accelerated response decisions
✅ Improved SOC efficiency

---
## Exam Focus
### Security Copilot Capabilities
Security Copilot can:
- Summarize incidents
- Analyze security data
- Explain attacker activity
- Generate KQL hunting queries
- Provide investigation guidance
### Sentinel Integration
Microsoft Sentinel provides:
- Security alerts
- Incidents
- Threat intelligence
- Security telemetry
Security Copilot uses this information to assist analysts with investigations. 
### Natural Language Security Analysis
Instead of manually searching logs, analysts can ask:
> "Explain this incident."
or
> "Show me the affected entities."
Security Copilot interprets the question and returns relevant security insights. 
---
## Relationships
### Related
- [[Microsoft Sentinel]]
- [[Microsoft Security Copilot]]
- [[SIEM]]
- [[SOAR]]
- [[Threat Intelligence]]
- [[KQL]]
### Compare
- [[Manual Investigation vs AI-Assisted Investigation]]
- [[Threat Hunting vs Incident Response]]
- [[Security Copilot vs Traditional Security Tools]]
---
## Quick Check (Self-Test)
1. What is Microsoft Security Copilot?
2. How does Security Copilot integrate with Microsoft Sentinel?
3. What types of information can Security Copilot summarize?
4. How does Security Copilot help threat hunting?
5. What language does Sentinel use for advanced hunting queries?
6. What advantages does AI provide to SOC analysts?
---
## Pricing / Licensing Notes
### SC-900 Focus
The exam focuses on understanding:
- What Security Copilot is
- How it integrates with Sentinel
- How AI improves investigations
- How natural language prompts help analysts
- How Security Copilot accelerates threat detection and response
You are **not** expected to know licensing details for SC-900.
---
## Notes
### Memory Aid
> Ask → Analyze → Investigate → Respond


---
### SC-900 Exam Clues
| If the question mentions...    | Answer                     |
| ------------------------------ | -------------------------- |
| AI-powered security assistant  | Microsoft Security Copilot |
| Natural language investigation | Security Copilot           |
| AI-generated incident summary  | Security Copilot           |
| Generate hunting queries       | Security Copilot           |
| Security telemetry source      | Microsoft Sentinel         |
|                                |                            |
|SIEM platform|Microsoft Sentinel|

---
## Common Exam Trap
Security Copilot is **not a replacement** for Microsoft Sentinel.
|Microsoft Sentinel|Security Copilot|
|---|---|
|Collects security data|Analyzes security data|
|Detects threats|Assists investigations|
|Creates incidents|Summarizes incidents|
|SIEM/SOAR platform|AI security assistant|
## Security Copilot + Sentinel
### What Copilot Can Help With
#### Incident Summarization
Convert a complex incident into a concise explanation.
#### Threat Hunting
Generate KQL hunting queries from natural language questions.
#### Security Investigation
Explain:
- Attack techniques
- Impacted resources
- Related entities
- Recommended next steps
#### Threat Intelligence Analysis
Correlate threat intelligence with Sentinel data to provide additional context. 
---
## Flashcards
**Q:** What Microsoft product provides AI-powered assistance for security analysts?
**A:** Microsoft Security Copilot
---
**Q:** Which Microsoft SIEM integrates with Security Copilot?
**A:** Microsoft Sentinel
---
**Q:** What can Security Copilot generate for threat hunting?
**A:** KQL queries
---
**Q:** What type of interaction does Security Copilot use?
**A:** Natural language prompts
---
**Q:** Does Security Copilot replace Sentinel?
**A:** No. It enhances Sentinel investigations.
---
## One-Line Exam Summary
> **Microsoft Security Copilot integrates with Microsoft Sentinel to use AI and natural language prompting to summarize incidents, assist investigations, generate hunting queries, and accelerate security operations.**