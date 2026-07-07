---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/01_Security MGMT Azure
module: Defender for Cloud
link: https://learn.microsoft.com/en-us/training/modules/describe-security-management-capabilities-of-azure/2-describe-defender-cloud
Clipping:
  - "[[_Describe Microsoft Defender for Cloud]]"
---
### Core Concept Summary
- Microsoft Defender for Cloud is a cloud-native application protection platform (CNAPP) that provides unified cloud security management and threat protection.
- Defender for Cloud combines Cloud Security Posture Management (CSPM) and Cloud Workload Protection Platform (CWPP) capabilities.
- Secure Score, recommendations, and security policies help organizations continuously improve cloud security posture.
- Microsoft Defender plans provide advanced protection for workloads such as servers, containers, databases, and storage.
- Defender for Cloud supports Azure, hybrid, and multicloud environments.
-  Defender for Cloud includes AI security capabilities that help organizations discover, assess, and protect generative AI workloads.
- AI Security Posture Management (AI SPM) provides inventory, recommendations, and attack path analysis for AI resources.
- AI Threat Protection detects threats against AI applications such as prompt injection, data leakage, data poisoning, and credential theft.

### Key Terms
<table>
<tr><th>Term</th><th>Definition</th></tr>
<tr><td>Microsoft Defender for Cloud</td><td>Unified cloud security platform for posture management and workload protection.</td></tr>
<tr><td>CSPM</td><td>Cloud Security Posture Management that identifies and remediates security misconfigurations.</td></tr>
<tr><td>CWPP</td><td>Cloud Workload Protection Platform that protects running workloads from threats.</td></tr>
<tr><td>Secure Score</td><td>Measurement of an organization's cloud security posture.</td></tr>
<tr><td>Recommendation</td><td>Actionable guidance to improve security posture.</td></tr>
<tr><td>Microsoft Defender Plans</td><td>Enhanced protection plans for specific workload types.</td></tr>
<tr><td>AI Security Posture Management (AI SPM)</td><td>Security capability that inventories and assesses AI workloads and provides recommendations to reduce risk.</td></tr>
<tr><td>AI BOM</td><td>AI Bill of Materials; an inventory of AI models, applications, and services.</td></tr>
<tr><td>AI Threat Protection</td><td>Capability that detects threats targeting AI applications and agents.</td></tr>
<tr><td>Prompt Injection</td><td>Attack that attempts to manipulate AI behavior by inserting malicious instructions.</td></tr>
<tr><td>Data Poisoning</td><td>Attack that corrupts training or operational AI data to influence outputs.</td></tr>
</table>

### How It Works (Plain English)
Defender for Cloud continuously assesses cloud resources.
It evaluates:
- Configurations
- Security controls
- Compliance requirements
- Threat activity
The service produces:
- Secure Score
- Security recommendations
- Compliance insights
- Threat alerts
Organizations can then remediate weaknesses and improve protection across cloud environments.
### AI Security & Threat Protection
Microsoft Defender for Cloud includes dedicated AI security capabilities for generative AI workloads.
AI Security Posture Management (AI SPM):
- Provides visibility into AI resources.
- Maintains an AI Bill of Materials (AI BOM).
- Inventories AI applications, models, and services.
- Assesses AI security posture.
- Generates AI-specific recommendations.
- Uses attack path analysis to identify AI-related exposure.
AI Threat Protection:
- Detects threats against AI applications in real time.
- Integrates with Microsoft Threat Intelligence.
- Uses Azure AI Content Safety.
Threats detected include:
- Prompt Injection
- Data Leakage
- Data Poisoning
- Credential Theft
Security alerts integrate with Microsoft Defender XDR for centralized investigation and response.
Defender for Cloud also provides a Data and AI Security Dashboard for monitoring AI resources, risks, and protection status.
### What Problem Does This Solve
- Identifies cloud security misconfigurations.
- Provides visibility into overall security posture.
- Protects workloads from threats.
- Helps meet regulatory and compliance requirements.
- Centralizes cloud security management.
### Exam Focus
Core Pillars:
- CSPM (Cloud Security Posture Management)
- CWPP (Cloud Workload Protection Platform)
Secure Score:
- Measures security posture.
- Improves through remediation of recommendations.
Recommendations:
- Actionable security improvements.
- Prioritized based on risk.
Microsoft Defender Plans:
- Defender for Servers
- Defender for Containers
- Defender for Databases
- Defender for Storage
- Defender for DevOps

**Key Exam Association:**
Defender for Cloud = CSPM + CWPP
AI Security Features:
- AI Security Posture Management (AI SPM)
- AI Bill of Materials (AI BOM)
- AI Threat Protection
- Data and AI Security Dashboard
Know These AI Threats:
- Prompt Injection
- Data Leakage
- Data Poisoning
- Credential Theft
### Relationships
- Related: [[Microsoft Sentinel]], [[Microsoft Defender XDR]], [[Secure Score]], [[Azure Policy]], [[Zero Trust]]
- Compare: [[CSPM vs CWPP]], [[Defender for Cloud vs Sentinel]], [[Secure Score vs Compliance Score]]
### Quick Check (Self-test)
- What is Microsoft Defender for Cloud?
- When would you use CSPM?
- Difference between CSPM and CWPP?
- What does Secure Score measure?
- What are recommendations used for?
- What workloads can Defender plans protect?
- - What is AI Security Posture Management (AI SPM)?
- What is an AI BOM?
- What is Prompt Injection?
- What AI threats can Defender for Cloud detect?
- How does AI Threat Protection integrate with Defender XDR?
``
### Pricing/Tiers
Foundational Capabilities:
- Security posture assessment
- Security recommendations
- Secure Score
Paid Microsoft Defender Plans:
- Servers
- Containers
- Databases
- Storage
- DevOps
- Additional workload-specific protections
### Notes
Memory Aid:
Defender for Cloud = Posture + Protection
CSPM = Find Problems
CWPP = Stop Threats
SC-900 Exam Clues:
- Cloud security posture → CSPM
- Runtime workload protection → CWPP
- Security posture percentage → Secure Score
- Cloud security recommendations → Defender for Cloud
- Unified cloud security management → Defender for Cloud
- Memory Aid:
AI SPM = Find AI Risks
AI Threat Protection = Stop AI Attacks
AI BOM = Inventory of AI Assets
SC-900 AI Security Clues:
- Inventory AI resources → AI BOM
- AI posture assessment → AI SPM
- Prompt injection detection → AI Threat Protection
- AI security dashboard → Defender for Cloud
- AI alerts integrated with Defender XDR → AI Threat Protection
Exam Trap:
AI SPM is not CWPP.
AI SPM focuses on AI workload visibility, inventory, posture assessment, and recommendations.
AI Threat Protection focuses on detecting attacks against AI applications.
### SC-900 Exam Shortcut
|Capability|Remember|
|---|---|
|CSPM|Find and fix misconfigurations|
|CWPP|Protect workloads from threats|
|Secure Score|Measures security posture|
|Recommendations|Improve security posture|
|Defender Plans|Advanced workload protection|
|Defender for Cloud|CSPM + CWPP|
**Most common SC-900 exam question:**  
**"Which Microsoft service provides Secure Score, security recommendations, CSPM, and workload protection?"** → **Microsoft Defender for Cloud**.