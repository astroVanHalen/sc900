---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/e_Security Copilot
module: Security Copilot Terminology
Clipping:
  - "[[_Describe Microsoft Security Copilot terminology]]"
---
## Related Notes
- [[Security Copilot Overview]]
- [[Prompt Processing]]
- [[Effective Prompting]]
- [[Security Copilot Deployment]]
- [[Portal and Security Copilot]]

---
# Core Concepts
## Core Concept Summary
- Microsoft Security Copilot introduces terminology used to interact with and manage AI-assisted security investigations.
- Understanding terms such as prompts, promptbooks, plugins, sessions, and workspaces is essential for understanding how Security Copilot functions.
- Much of the SC-900 content focuses on understanding these concepts rather than configuration details.
- These terms frequently appear throughout Security Copilot documentation and integrated security experiences.
- 
---
## Key Terms
|Term|Definition|
|---|---|
|Prompt|A natural language request submitted to Security Copilot.|
|Promptbook|A reusable collection of prompts designed for a specific investigation or workflow.|
|Session|An active interaction with Security Copilot that maintains context throughout the conversation.|
|Plugin|An extension that allows Security Copilot to access external data sources or security products.|
|Workspace|The environment where Security Copilot operates and stores configuration settings.|
|Knowledge Base|Additional information sources that Copilot can reference when generating responses.|
|Security Compute Unit (SCU)|Capacity unit used to power Microsoft Security Copilot workloads.|
|Agent|An AI-driven capability designed to perform specific security tasks or workflows.|

---
## How It Works (Plain English)
When using Security Copilot:
1. An analyst enters a prompt.
2. Security Copilot gathers relevant security context.
3. Plugins provide access to security data.
4. The response is generated within the current session.
5. Analysts can save or reuse promptbooks for future investigations.
As organizations mature their Security Copilot usage, they often move from individual prompts to reusable investigation workflows that leverage promptbooks, plugins, and agents. 

---
## What Problem Does This Solve
### Common Challenges
- New terminology
- Multiple Copilot features
- Inconsistent investigations
- Lack of reusable investigation processes
### Benefits
✅ Consistent vocabulary
✅ Easier learning
✅ More effective prompting
✅ Reusable workflows
✅ Faster investigations

---
## Exam Focus
### Prompt
The most important term.
A prompt is simply:
> A request made to Security Copilot.
Examples:
- Summarize this incident.
- Explain this attack.
- Generate a hunting query.
If you only memorize one term from this note, memorize **Prompt**.

---
### Promptbook
A promptbook is:
> A reusable sequence of prompts.
Think:
Prompt = Single Question
Promptbook = Investigation Playbook

---
### Plugin
Plugins allow Security Copilot to access information from Microsoft security products and other supported systems.
SC-900 usually tests plugins conceptually rather than asking specific configuration questions.

---
### Workspace
A workspace provides:
- Security Copilot configuration
- Capacity management
- Access control
- Operational settings
You only need a high-level understanding for SC-900.


---
### Agent
Agents are specialized AI capabilities that can perform particular security-focused tasks and workflows.
Examples discussed in Microsoft Security Copilot learning paths include:
- Threat Intelligence Briefing Agent
- Conditional Access Optimization Agent
- Phishing Triage Agent

---
## Relationships
### Related
- [[Security Copilot Overview]]
- [[Prompt Processing]]
- [[Effective Prompting]]
- [[Portal and Security Copilot]]
### Compare
- [[Prompt vs Promptbook]]
- [[Plugin vs Knowledge Base]]
- [[Agent vs Plugin]]

---
## Quick Check (Self-Test)
1. What is a prompt?
2. What is a promptbook?
3. What is a plugin?
4. What is a Security Copilot workspace?
5. What is an SCU?
6. What is the purpose of an agent?

---
## Common Exam Pitfalls
### Pitfall #1 – Prompt vs Promptbook
These are commonly confused.

|Prompt|Promptbook|
|---|---|
|Single request|Collection of reusable prompts|
|One interaction|Multi-step workflow|
**Memory Trick**
Prompt = Question
Promptbook = Procedure
---
### Pitfall #2 – Plugin vs Agent
|Plugin|Agent|
|---|---|
|Provides access to data or systems|Performs specialized tasks|
|Extends capabilities|Executes workflows|
Not the same concept.

---
### Pitfall #3 – Workspace vs Session
|Workspace|Session|
|---|---|
|Long-term environment|Active conversation|
|Configuration and settings|Temporary interaction|
Think:
Workspace = House
Session = Conversation inside the house
---
### Pitfall #4 – SCU Questions
If the exam mentions:
- Capacity
- Processing resources
- Copilot consumption
Think:
> Security Compute Units (SCUs)


---
## Notes
### Memory Aid
> Prompt → Promptbook → Plugin → Agent
Think of this as the Security Copilot progression from simple requests to advanced automation.

---
### SC-900 Exam Clues
|If the question mentions...|Think|
|---|---|
|Natural language request|Prompt|
|Reusable set of prompts|Promptbook|
|Connect Security Copilot to data|Plugin|
|Security Copilot environment|Workspace|
|Capacity unit|SCU|
|Specialized AI task|Agent|

---
## One-Line Exam Summary
> Microsoft Security Copilot uses prompts, promptbooks, plugins, workspaces, agents, and Security Compute Units (SCUs) to help analysts investigate security events and automate portions of security operations.