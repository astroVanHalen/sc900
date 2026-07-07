---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/01_Security MGMT Azure
module: Cloud security posture management
link: https://learn.microsoft.com/en-us/training/modules/describe-security-management-capabilities-of-azure/4-describe-cloud-security-posture-management
Clipping:
  - "[[_Describe Cloud security posture management]]"
---
### Core Concept Summary (2–5 bullets MAX)
- Cloud Security Posture Management (CSPM) continuously evaluates cloud resources for security risks, misconfigurations, and compliance issues.
- CSPM is a core capability of Microsoft Defender for Cloud and supports Azure, AWS, GCP, and hybrid environments.
- CSPM uses Secure Score, recommendations, and compliance assessments to improve cloud security posture.
- Foundational CSPM is included by default, while Defender CSPM adds advanced capabilities such as attack path analysis and risk prioritization.
- CSPM focuses on preventing security issues before workloads are compromised.

### Key Terms
| Term | Definition |
|------|------------|
| CSPM | Cloud Security Posture Management; continuous assessment of cloud security posture. |
| Secure Score | Measurement of cloud security posture based on recommendations and controls. |
| Security Recommendation | Actionable guidance for fixing risks and misconfigurations. |
| Attack Path Analysis | Capability that identifies exploitable paths attackers could use. |
| MCSB | Microsoft Cloud Security Benchmark used to assess cloud resources. |
| Defender CSPM | Advanced paid CSPM offering with additional security capabilities. |

### How It Works (Plain English)
Defender for Cloud continuously scans cloud resources.
It evaluates:
- Configurations
- Permissions
- Exposure risks
- Compliance status
- Security controls
The service then:
- Identifies misconfigurations
- Calculates Secure Score
- Generates recommendations
- Highlights compliance gaps
- Prioritizes security risks
Organizations can remediate issues before attackers exploit them.
### What Problem Does This Solve
- Detects cloud misconfigurations.
- Reduces security risks.
- Improves compliance.
- Provides visibility into cloud security posture.
- Helps prevent breaches caused by configuration mistakes.
### Exam Focus
Foundational CSPM (Free):
- Secure Score
- Security recommendations
- Asset inventory
- Microsoft Cloud Security Benchmark assessments
Defender CSPM (Paid):
- Attack Path Analysis
- Risk Prioritization
- Agentless Scanning
- Governance Rules
- Data-Aware Security Posture
- Advanced Compliance Monitoring
Key Exam Concept:
CSPM = Prevention and Posture Management
CWPP = Workload Protection
### Relationships
- Related: [[Microsoft Defender for Cloud]], [[Secure Score]], [[Microsoft Cloud Security Benchmark]], [[Regulatory Compliance Dashboard]], [[CWPP]]
- Compare: [[CSPM vs CWPP]], [[Foundational CSPM vs Defender CSPM]], [[Secure Score vs Compliance Score]]
### Quick Check (Self-test)
- What is CSPM?
- What does Secure Score measure?
- What problem does CSPM solve?
- What is Attack Path Analysis?
- What is the difference between CSPM and CWPP?
- Which service provides CSPM capabilities?
### Pricing/Tiers
Foundational CSPM:
- Included with Defender for Cloud
- Secure Score
- Recommendations
- MCSB assessments
Defender CSPM:
- Paid add-on
- Attack path analysis
- Risk prioritization
- Advanced posture management
- Agentless scanning
### Notes
Memory Aid:
CSPM = Find Security Problems
CWPP = Stop Active Threats
SC-900 Exam Clues:
- Security posture management → CSPM
- Misconfiguration detection → CSPM
- Secure Score → CSPM
- Compliance visibility → CSPM
- Attack path analysis → Defender CSPM

### SC-900 Exam Shortcut

|Feature|Associated With|
|---|---|
|Secure Score|CSPM|
|Recommendations|CSPM|
|Compliance Monitoring|CSPM|
|Attack Path Analysis|Defender CSPM|
|Runtime Threat Protection|CWPP|
|Defender for Cloud|CSPM + CWPP|

### Biggest SC-900 Exam Trap

A very common exam question is:

> "Which Defender for Cloud capability identifies cloud misconfigurations and improves security posture?"
>>**Cloud Security Posture Management (CSPM)**

Another common comparison:

|CSPM|CWPP|
|---|---|
|Prevents issues|Protects workloads|
|Misconfiguration detection|Threat detection|
|Secure Score|Security alerts|
|Recommendations|Workload protection|

**Easy memory rule:**  
**CSPM = Posture**  
**CWPP = Protection**