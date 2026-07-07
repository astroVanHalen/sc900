---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/01_Security MGMT Azure
module: Untitled
link: https://learn.microsoft.com/en-us/training/modules/describe-security-management-capabilities-of-azure/5a-describe-enhanced-security-defender-cloud
Clipping:
  - "[[_Describe the enhanced security of Microsoft Defender for Cloud]]"
---
### Core Concept Summary (2–5 bullets MAX)
- Enhanced security in Microsoft Defender for Cloud is delivered through Microsoft Defender plans that provide Cloud Workload Protection Platform (CWPP) capabilities.
- These plans add threat detection, vulnerability assessment, and advanced protections beyond foundational CSPM.
- Defender plans are available for Servers, Containers, Databases, Storage, DevOps, App Service, Key Vault, and other workloads.
- CWPP focuses on protecting running workloads from active threats and attacks.
- Enhanced security works across Azure, multicloud, and hybrid environments.

### Key Terms
| Term | Definition |
|------|------------|
| CWPP | Cloud Workload Protection Platform that protects cloud workloads from threats. |
| Defender Plan | Paid workload-specific protection plan within Defender for Cloud. |
| Threat Detection | Identification of suspicious or malicious activity. |
| Vulnerability Assessment | Scanning workloads for security weaknesses. |
| Defender for Servers | Enhanced protection plan for virtual machines and servers. |
| Defender for Containers | Protection plan for containers and Kubernetes environments. |

### How It Works (Plain English)
Foundational CSPM helps identify misconfigurations.
Enhanced Security (CWPP) goes further by protecting workloads while they run.
Defender plans can:
- Detect threats
- Identify vulnerabilities
- Monitor workloads
- Generate security alerts
- Recommend remediation actions
Examples include:
- Defender for Servers
- Defender for Containers
- Defender for Databases
- Defender for Storage
Organizations enable only the plans needed for their environment.
### What Problem Does This Solve
- Protects workloads from active threats.
- Detects suspicious activity.
- Improves visibility into workload security.
- Reduces exposure to attacks.
- Strengthens cloud security beyond posture management.
### Exam Focus
Defender Plans:
- Defender for Servers
- Defender for Containers
- Defender for Databases
- Defender for Storage
- Defender for DevOps
- Defender for App Service
- Defender for Key Vault
#### Important Distinction:
##### CSPM:
- Configuration management
- Recommendations
- Secure Score
##### CWPP:
- Threat detection
- Workload protection
- Security alerts

#### Key Exam Association:
Enhanced Security = Microsoft Defender Plans (CWPP)
### Relationships
- Related: [[Microsoft Defender for Cloud]], [[CWPP]], [[CSPM]], [[Defender for Servers]], [[Defender for Containers]]
- Compare: [[CSPM vs CWPP]], [[Foundational CSPM vs Defender Plans]], [[Recommendations vs Security Alerts]]
### Quick Check (Self-test)
- What provides enhanced security capabilities in Defender for Cloud?
- What is CWPP?
- What is the difference between CSPM and CWPP?
- Which workloads can Defender plans protect?
- What is Defender for Servers used for?
- Why would an organization enable Defender plans?
### Pricing/Tiers
Free:
- Foundational CSPM
- Secure Score
- Recommendations
Paid:
- Microsoft Defender plans
- Workload protection
- Threat detection
- Vulnerability assessment
### Notes
Memory Aid:
CSPM = Find Problems
CWPP = Protect Workloads
SC-900 Exam Clues:
- Active workload protection → CWPP
- Threat detection → Defender Plans
- VM protection → Defender for Servers
- Container protection → Defender for Containers
- Enhanced security → Microsoft Defender Plans

### SC-900 Exam Shortcut

|Capability|CSPM|CWPP|
|---|---|---|
|Secure Score|✅|❌|
|Recommendations|✅|❌|
|Misconfiguration Detection|✅|❌|
|Threat Detection|❌|✅|
|Security Alerts|❌|✅|
|Runtime Protection|❌|✅|

### Common Exam Question

**Which Defender for Cloud capability provides threat detection and workload protection for servers, containers, storage, and databases?**

✅ **Cloud Workload Protection Platform (CWPP)** delivered through **Microsoft Defender plans**. [[learn.microsoft.com]](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction), [[docs.azure.cn]](https://docs.azure.cn/en-us/defender-for-cloud/defender-for-cloud-introduction)

**Memory rule:**  
**CSPM = Posture**  
**CWPP = Protection**  
**Defender for Cloud = CSPM + CWPP**