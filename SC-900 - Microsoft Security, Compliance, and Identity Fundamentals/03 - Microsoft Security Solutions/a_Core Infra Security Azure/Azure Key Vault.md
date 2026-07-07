---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/00_Core Infra Security Azure
module: Azure Key Vault
link: https://learn.microsoft.com/en-us/training/modules/describe-basic-security-capabilities-azure/8-describe-ways-azure-encrypts-data
Clipping:
  - "[[_Describe Azure Key Vault]]"
---
### Core Concept Summary (2–5 bullets MAX)
- Azure protects data through encryption at rest, encryption in transit, and secure key management.
- Data at rest is encrypted by default using AES-256 encryption across many Azure services.
- Data in transit is protected using Transport Layer Security (TLS).
- Azure Key Vault helps securely manage encryption keys, secrets, and certificates.
- Organizations can choose Microsoft-managed keys or customer-managed keys for additional control.

### Key Terms
| Term | Definition |
|------|------------|
| Encryption at Rest | Protects stored data on disks, databases, and storage accounts. |
| Encryption in Transit | Protects data while it is moving across networks. |
| Azure Key Vault | Service used to securely store and manage keys, secrets, and certificates. |
| AES-256 | Advanced Encryption Standard using 256-bit keys for strong encryption. |
| TLS | Transport Layer Security protocol used to encrypt network communications. |
| Customer-Managed Keys (CMK) | Encryption keys controlled by the customer instead of Microsoft. |

### How It Works (Plain English)
Azure protects data in two primary states:
1. Data at Rest
2. Data in Transit
Data at Rest:
When data is stored in services such as:
- Azure Storage
- Azure SQL Database
- Azure Managed Disks
- Azure Cosmos DB
Azure automatically encrypts the data using AES-256 encryption.
Data in Transit:
When data travels between users, applications, and Azure services, Azure encrypts communications using TLS.
Key Management:
Azure Key Vault stores and protects cryptographic keys used for encryption.
Organizations can use:
- Microsoft-managed keys
- Customer-managed keys (CMK)
### What Problem Does This Solve
- Protects sensitive information from unauthorized access.
- Helps meet compliance requirements.
- Protects stored data if physical storage is compromised.
- Protects communications from interception.
- Centralizes encryption key management.
### Exam Focus
##### Encryption at Rest:
- AES-256 encryption
- Enabled by default for many Azure services
- Azure Storage Encryption
- Transparent Data Encryption (TDE)

##### Encryption in Transit:
- TLS 1.2 or higher
- HTTPS communications
- Secure network connections

##### Azure Key Vault:
- Stores encryption keys
- Stores certificates
- Stores secrets
- Supports customer-managed keys

##### Encryption Models:
- Microsoft-managed keys
- Customer-managed keys (BYOK)
- Client-side encryption
- Server-side encryption
### Relationships
- Related: [[Azure Key Vault]], [[Data Protection]], [[Encryption]], [[Transparent Data Encryption]], [[Azure Storage Encryption]]
- Compare: [[Encryption at Rest vs Encryption in Transit]], [[Microsoft-Managed Keys vs Customer-Managed Keys]], [[Client-Side vs Server-Side Encryption]]
### Quick Check (Self-test)
- What is encryption at rest?
- What is encryption in transit?
- What encryption algorithm does Azure commonly use for data at rest?
- What is Azure Key Vault used for?
- What are customer-managed keys?
- Why is TLS important?
### Notes
Memory Aid:
Rest = Stored
Transit = Moving
Key Vault = Keys
SC-900 Exam Clues:
If the question asks:
- Stored data protection → Encryption at Rest
- Data moving across a network → Encryption in Transit
- AES-256 encryption → Data at Rest
- TLS protection → Data in Transit
- Encryption key storage → Azure Key Vault
- Bring Your Own Key → Customer-Managed Keys

### SC-900 Memorization Shortcut

|Topic|Remember|
|---|---|
|Encryption at Rest|Protects stored data|
|Encryption in Transit|Protects moving data|
|AES-256|Azure's common encryption algorithm for stored data|
|TLS|Protects network communications|
|Azure Key Vault|Stores and manages encryption keys|
|CMK (BYOK)|Customer controls encryption keys|

### Exam Trap Alert

SC-900 commonly tests the difference between:

|Security Control|Protects|
|---|---|
|Encryption at Rest|Data stored on disks, databases, and storage|
|Encryption in Transit|Data moving across networks|
|Azure Key Vault|Encryption keys, secrets, and certificates|
|TDE|Encrypts Azure SQL Database data at rest|

Easy memory rule:

**Rest = Stored**  
**Transit = Traveling**  
**Key Vault = Key Management**

Azure supports both Microsoft-managed and customer-managed keys, giving organizations different levels of control over encryption key management.