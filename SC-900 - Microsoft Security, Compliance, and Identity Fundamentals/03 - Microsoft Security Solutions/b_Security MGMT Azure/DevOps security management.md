---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/01_Security MGMT Azure
module: Untitled
link: https://learn.microsoft.com/en-us/training/modules/describe-security-management-capabilities-of-azure/6-describe-dev-ops-security-management
Clipping:
  - "[[_Describe DevOps security management]]"
---
### Core Concept Summary (2–5 bullets MAX)
- DevOps security in Microsoft Defender for Cloud provides visibility, posture management, and security insights across development pipelines.
- It helps protect applications from code to cloud by integrating with Azure DevOps, GitHub, and GitLab.
- Security findings include code vulnerabilities, exposed secrets, open-source dependency risks, and Infrastructure-as-Code (IaC) misconfigurations.
- DevOps security supports a DevSecOps approach by embedding security early in the software development lifecycle.
- Defender for Cloud correlates DevOps findings with cloud security insights to prioritize remediation.

### Key Terms
| Term | Definition |
|------|------------|
| DevOps Security | Security controls integrated into the software development lifecycle. |
| DevSecOps | Practice of embedding security throughout development and operations workflows. |
| Infrastructure as Code (IaC) | Managing infrastructure through code and templates. |
| Code-to-Cloud Protection | Security visibility from source code through deployment. |
| Pull Request Annotations | Security findings surfaced directly to developers during code reviews. |
| Defender for DevOps | DevOps security capability within Microsoft Defender for Cloud. |

### How It Works (Plain English)
Defender for Cloud connects to development environments such as:
- Azure DevOps
- GitHub
- GitLab
It continuously analyzes:
- Source code
- Secrets
- Dependencies
- IaC templates
- CI/CD pipelines
The platform then:
- Detects vulnerabilities
- Identifies exposed secrets
- Highlights misconfigurations
- Prioritizes risk
- Provides remediation guidance
Security teams and developers can work together to fix issues before deployment.
### What Problem Does This Solve
- Detects security issues before production deployment.
- Reduces software supply chain risk.
- Improves developer visibility into security findings.
- Supports shift-left security practices.
- Helps prevent cloud misconfigurations and vulnerable deployments.
### Exam Focus
Core DevOps Security Capabilities:
- Unified DevOps security visibility
- Code vulnerability scanning
- Secret detection
- Dependency scanning
- Infrastructure-as-Code security reviews
Supported Platforms:
- Azure DevOps
- GitHub
- GitLab
Key Benefits:
- Code-to-cloud visibility
- Prioritized remediation
- DevSecOps integration
- Multi-pipeline security management
### Relationships
- Related: [[Microsoft Defender for Cloud]], [[DevSecOps]], [[Infrastructure as Code]], [[GitHub]], [[Azure DevOps]]
- Compare: [[DevOps Security vs CSPM]], [[DevOps Security vs CWPP]], [[Shift Left vs Runtime Protection]]
### Quick Check (Self-test)
- What is DevOps security?
- Which platforms integrate with Defender for Cloud DevOps security?
- What types of findings can DevOps security detect?
- What is Infrastructure as Code (IaC)?
- What does shift-left security mean?
- How does Defender help developers remediate risks?
### Pricing/Tiers
Foundational Capabilities:
- DevOps inventory visibility
- Security recommendations
- Basic posture insights
Advanced Defender CSPM Features:
- Code-to-cloud contextualization
- Attack path integration
- Security Explorer integration
- Pull request annotations
### Notes
Memory Aid:
DevOps Security = Secure the Pipeline
SC-900 Exam Clues:
- Security in development workflows → DevOps Security
- GitHub/Azure DevOps integration → Defender for Cloud
- Secret scanning → DevOps Security
- IaC security review → DevOps Security
- Shift-left security → DevSecOps
Exam Trap:
DevOps security protects the development lifecycle.
CWPP protects workloads after deployment.
CSPM protects posture and configurations.