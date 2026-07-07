# SC-900 Parent → Child Relationships Cheat Sheet
> Exam Strategy:
>> If the question asks:
>> "An administrator wants to accomplish X"
>> Microsoft often expects the **parent service/control** rather than the specific feature underneath it.
>> Learn the hierarchy.
---
# Microsoft Entra ID
## Authentication
Authentication
├── Single-Factor Authentication
└── Multifactor Authentication (MFA)
    ├── Microsoft Authenticator
    ├── SMS
    ├── Voice Call
    └── OATH Token
    
---
## Passwordless Authentication
Passwordless Authentication
├── Windows Hello for Business
├── FIDO2 Security Keys
└── Microsoft Authenticator (Phone Sign-In)

---
## Conditional Access
Conditional Access
├── Assignments
│   ├── Users
│   ├── Groups
│   ├── Applications
│   ├── Devices
│   └── Locations
│
├── Grant Controls
│   ├── Require MFA
│   ├── Require Device Compliance
│   ├── Require Hybrid Joined Device
│   ├── Require Approved App
│   └── Require Authentication Strength
│
└── Session Controls
    ├── Sign-In Frequency
    ├── App-Enforced Restrictions
    ├── Persistent Browser Session
    └── Defender for Cloud Apps Session Controls

---
## Authentication Strengths
Authentication Strength
├── MFA Strength
├── Passwordless MFA Strength
└── Phishing-Resistant MFA Strength
    ├── FIDO2 Security Keys
    ├── Windows Hello for Business
    └── Certificate-Based Authentication (CBA)
Exam Example:
Requirement:
"Only phishing-resistant authentication methods may be used"
Think:
Conditional Access
→ Grant Controls
→ Authentication Strength
→ Phishing-Resistant MFA
Correct Answer:
✅ Require Authentication Strength
Distractor:
❌ Require MFA

---
## Identity Protection
Identity Protection
├── User Risk
├── Sign-In Risk
├── Risk Policies
└── Risk Detection

---
## Identity Governance
Identity Governance
├── Entitlement Management
├── Access Reviews
└── Lifecycle Workflows
Exam Example:
Requirement:
"Managers must periodically certify access"
Think:
Identity Governance
→ Access Reviews

---
## Privileged Identity Management (PIM)
PIM
├── Just-In-Time Access
├── Approval Workflows
├── Access Reviews
├── Time-Limited Assignments
└── Role Activation
Exam Example:
Requirement:
"Administrators should only receive privileges when needed"
Think:
PIM
→ Just-In-Time Access

---
# Microsoft Defender Family
## Microsoft Defender XDR
Defender XDR
├── Defender for Endpoint
├── Defender for Office 365
├── Defender for Identity
└── Defender for Cloud Apps
Exam Example:
Requirement:
"Protect email against malicious attachments and phishing"
Think:
Defender XDR
→ Defender for Office 365
Correct Answer:
✅ Defender for Office 365
Distractor:
❌ Defender XDR

---
## Defender for Endpoint
Defender for Endpoint
├── Endpoint Detection and Response (EDR)
├── Vulnerability Management
├── Attack Surface Reduction (ASR)
├── Device Inventory
└── Threat & Vulnerability Analytics

---
## Defender for Office 365
Defender for Office 365
├── Safe Links
├── Safe Attachments
├── Anti-Phishing Protection
├── Threat Explorer
└── Attack Simulation Training

---
## Defender for Identity
Defender for Identity
├── Identity Monitoring
├── Lateral Movement Detection
├── Credential Theft Detection
└── On-Premises AD Threat Detection

---
## Defender for Cloud Apps
Defender for Cloud Apps
├── Shadow IT Discovery
├── SaaS Visibility
├── Session Control
├── App Governance
└── Cloud App Risk Assessment

---
# Microsoft Sentinel
Security Operations
├── Microsoft Sentinel
└── Defender XDR
Exam Distinction:
Microsoft Sentinel
├── SIEM
├── SOAR
├── Analytics Rules
├── Workbooks
├── Data Connectors
└── Playbooks
Defender XDR
├── Cross-Domain Threat Detection
├── Incident Correlation
├── Investigation
└── Response
Remember:
Need log aggregation?
→ Sentinel
Need XDR detections?
→ Defender XDR

---
# Microsoft Defender for Cloud
Defender for Cloud
├── Secure Score
├── Security Recommendations
├── Regulatory Compliance Dashboard
├── Workload Protections
└── Cloud Security Posture Management (CSPM)
Workload Protection
├── Servers
├── Databases
├── Storage
├── Containers
└── App Services

---
# Network Security
Azure Network Security
├── Network Security Groups (NSG)
├── Azure Firewall
├── Azure DDoS Protection
├── Azure Bastion
└── Web Application Firewall (WAF)
Exam Tip:
Need Layer 3/4 filtering?
→ NSG
Need centralized network filtering?
→ Azure Firewall
Need web application protection?
→ WAF
Need RDP/SSH without public IP?
→ Bastion
Need DDoS mitigation?
→ DDoS Protection

---
# Microsoft Purview
Microsoft Purview
├── Information Protection
├── Data Loss Prevention
├── Insider Risk Management
├── eDiscovery
├── Records Management
├── Communication Compliance
├── Data Lifecycle Management
└── Compliance Manager

---
## Information Protection
Information Protection
├── Sensitivity Labels
├── Label Policies
├── Encryption
└── Data Classification
Exam Example:
Need:
"Apply classification and encryption to documents"
Think:
Purview
→ Information Protection
→ Sensitivity Labels

---
## Data Loss Prevention (DLP)
Data Loss Prevention
├── Exchange DLP
├── SharePoint DLP
├── OneDrive DLP
├── Teams DLP
└── Endpoint DLP

---
## Insider Risk Management
Insider Risk Management
├── Policy Templates
├── User Activity Signals
├── Risk Indicators
└── Investigation Workflows

---
## eDiscovery
eDiscovery
├── Content Search
├── Legal Hold
├── Case Management
└── Review Sets

---
## Records Management
Records Management
├── Retention Labels
├── Retention Policies
├── Record Declaration
└── Disposition Review

---
## Compliance Manager
Compliance Manager
├── Assessments
├── Improvement Actions
├── Compliance Score
└── Regulatory Templates

---
# Microsoft Priva
Microsoft Priva
├── Privacy Risk Management
└── Subject Rights Requests
Remember:
Purview
→ Compliance/Data Governance
Priva
→ Privacy

---
# Service Trust Portal
Service Trust Portal
├── Audit Reports
├── Certificates
├── Compliance Documentation
├── Regulatory Guidance
└── Trust Resources
Exam Example:
Need:
"View Microsoft's audit reports"
Answer:
Service Trust Portal
NOT
Compliance Manager

---
# Zero Trust
Zero Trust
├── Verify Explicitly
├── Use Least Privilege Access
└── Assume Breach

---
# Defense in Depth
Defense in Depth
├── Physical Security
├── Identity & Access
├── Perimeter
├── Network
├── Compute
├── Application
└── Data

---
# Exam Day Rule
When stuck between two answers:
Ask:
1. Is one answer a FEATURE?
2. Is one answer the PARENT SERVICE that contains that feature?

Most SC-900 questions want the:
✅ Parent Service / Control
Rather than:
❌ Specific Child Feature

##### Examples:
Conditional Access
→ Authentication Strength
→ Phishing-Resistant MFA

Microsoft Purview
→ Information Protection
→ Sensitivity Labels

Defender XDR
→ Defender for Office 365
→ Safe Attachments

Identity Governance
→ Access Reviews

PIM
→ Just-In-Time Access