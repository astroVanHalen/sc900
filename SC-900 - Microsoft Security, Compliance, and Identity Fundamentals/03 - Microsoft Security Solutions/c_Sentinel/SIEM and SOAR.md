---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/02_Sentinel
module: Define the concepts of SIEM and SOAR
link: https://learn.microsoft.com/en-us/training/modules/describe-security-capabilities-of-azure-sentinel/2-define-concepts-of-siem-soar
Clipping:
  - "[[_Define the concepts of SIEM and SOAR]]"
---
### Core Concept Summary
- Security Information and Event Management (SIEM) collects, analyzes, and correlates security data from multiple sources to detect threats.
- Security Orchestration, Automation, and Response (SOAR) helps automate security operations and incident response activities.
- SIEM provides visibility and threat detection, while SOAR focuses on response and automation.
- Microsoft Sentinel combines SIEM and SOAR capabilities in a cloud-native security platform.
- Together, SIEM and SOAR help security teams detect, investigate, and respond to threats more efficiently.

### Key Terms
| Term | Definition |
|------|------------|
| SIEM | Security Information and Event Management; collects and analyzes security events across systems. |
| SOAR | Security Orchestration, Automation, and Response; automates incident response workflows. |
| Security Event | Recorded activity from systems, applications, devices, or users. |
| Incident | A collection of related security alerts requiring investigation. |
| Playbook | Automated workflow used by SOAR to respond to incidents. |
| Microsoft Sentinel | Cloud-native SIEM and SOAR solution from Microsoft. |

### How It Works (Plain English)
Organizations generate enormous amounts of security data every day.
Examples include:
- Sign-in logs
- Firewall logs
- Endpoint alerts
- Cloud activity logs
##### A SIEM solution:
- Collects data
- Normalizes data
- Correlates events
- Detects suspicious activity
- Generates alerts
##### A SOAR solution:
- Investigates alerts
- Automates workflows
- Executes response actions
- Reduces manual effort
Together, SIEM identifies threats and SOAR helps respond to them.
### What Problem Does This Solve
- Centralizes security monitoring.
- Improves threat detection.
- Reduces investigation time.
- Automates repetitive security tasks.
- Accelerates incident response.
### Exam Focus
SIEM Functions:
- Data collection
- Data aggregation
- Event correlation
- Threat detection
- Security monitoring
SOAR Functions:
- Automation
- Orchestration
- Incident response
- Playbooks
- Workflow execution
Microsoft Sentinel:
- Cloud-native SIEM
- Cloud-native SOAR
- Threat detection
- Investigation tools
- Automated response
Key Exam Association:
SIEM = Detect
SOAR = Respond
### Relationships
- Related: [[Microsoft Sentinel]], [[Incidents]], [[Security Alerts]], [[Playbooks]], [[Threat Detection]]
- Compare: [[SIEM vs SOAR]], [[Alert vs Incident]], [[Manual Response vs Automated Response]]
### Quick Check (Self-test)
- What is SIEM?
- What is SOAR?
- What is the primary purpose of SIEM?
- What is the primary purpose of SOAR?
- What are playbooks used for?
- Which Microsoft solution combines SIEM and SOAR?

### Notes
Memory Aid:
SIEM = See Threats
SOAR = Solve Threats
SC-900 Exam Clues:
- Collect security logs → SIEM
- Correlate events → SIEM
- Automated incident response → SOAR
- Security playbooks → SOAR
- SIEM + SOAR platform → Microsoft Sentinel


### SC-900 Exam Memorization Shortcut

| Concept            | Remember                       |
| ------------------ | ------------------------------ |
| SIEM               | Collect, Analyze, Detect       |
| SOAR               | Automate, Orchestrate, Respond |
| Alert              | Suspicious activity            |
| Incident           | Collection of related alerts   |
| Playbook           | Automated response workflow    |
| Microsoft Sentinel | SIEM + SOAR                    |

### Biggest SC-900 Exam Trap

Many questions intentionally blur SIEM and SOAR.

|Capability|SIEM|SOAR|
|---|---|---|
|Collect Logs|✅|❌|
|Correlate Events|✅|❌|
|Threat Detection|✅|❌|
|Automation|❌|✅|
|Playbooks|❌|✅|
|Incident Response|❌|✅|

**Memory rule:**

- **SIEM = Detect**
- **SOAR = Respond**
- **Sentinel = Detect + Respond**