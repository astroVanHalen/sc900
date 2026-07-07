---
tags:
  - sc900
  - module
  - domain/securityConcepts
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/01 - Security Concepts/Modules
module: Encryption and Hashing
link: https://learn.microsoft.com/en-us/training/modules/describe-security-concepts-methodologies/5-describe-encryption-hashing
Clipping:
  - "[[_Describe encryption and hashing]]"
---
### Core Concept Summary (2–5 bullets MAX)
- Encryption protects confidentiality by converting readable data into unreadable ciphertext.
- Hashing protects integrity by creating a fixed-length value that changes when data changes.
- Encryption can be reversed with a key; hashing is designed to be one-way.
- Cryptography helps protect data at rest, in transit, and in use.
- Digital signatures combine hashing and encryption to provide authenticity, integrity, and non-repudiation.

### Key Terms
<table>
<tr><th>Term</th><th>Definition</th></tr>
<tr><td>Encryption</td><td>The process of converting readable data into ciphertext to prevent unauthorized access.</td></tr>
<tr><td>Decryption</td><td>The process of converting encrypted ciphertext back into readable plaintext.</td></tr>
<tr><td>Hashing</td><td>A one-way process that converts data into a fixed-length hash value.</td></tr>
<tr><td>Symmetric Encryption</td><td>Encryption that uses the same key for encryption and decryption.</td></tr>
<tr><td>Asymmetric Encryption</td><td>Encryption that uses a public and private key pair.</td></tr>
<tr><td>Digital Signature</td><td>A cryptographic method used to verify authenticity, integrity, and non-repudiation.</td></tr>
</table>

### How It Works (Plain English)
Encryption protects sensitive information by scrambling it.
When data is encrypted, it becomes unreadable without the proper key.
Examples:
- BitLocker protects data at rest.
- TLS protects data in transit.
- Microsoft 365 encrypts data stored in the cloud.
Hashing works differently.
A hashing algorithm converts data into a fixed-length value.
Example:
Password:
password123
Hash:
A long unique string representing the password.
If even one character changes, the resulting hash changes dramatically.
Because hashing is one-way, the original data cannot normally be recovered from the hash.
### What Problem Does This Solve
- Protects sensitive information from unauthorized access.
- Maintains confidentiality of stored and transmitted data.
- Detects unauthorized changes to information.
- Validates file integrity.
- Supports authentication and digital signatures.
### Exam Focus
Encryption:
- Supports Confidentiality.
- Reversible with a key.
- Protects data at rest, in transit, and in use.
Hashing:
- Supports Integrity.
- One-way operation.
- Used for password storage and file validation.
Symmetric Encryption:
- Same key.
- Faster.
- Example: AES.
Asymmetric Encryption:
- Public/private key pair.
- Supports digital certificates and TLS.
Digital Signatures:
- Authenticity.
- Integrity.
- Non-repudiation.
### Relationships
- Related: [[CIA Triad]], [[Digital Certificates]], [[TLS]], [[Zero Trust]], [[Data Protection]]
- Compare: [[Encryption vs Hashing]], [[Symmetric vs Asymmetric Encryption]], [[Hashing vs Digital Signatures]]
### Quick Check (Self-test)
- What is the primary purpose of encryption?
- What security principle does hashing support?
- What is the difference between encryption and hashing?
- Which encryption type uses a public/private key pair?
- Why are hashes useful for password storage?
- What does a digital signature provide?
### Notes
Memory Aid:
Encryption = Confidentiality
Hashing = Integrity
Digital Signature = Authenticity + Integrity + Non-Repudiation
Encryption Comparison:
Symmetric
- Same key
- Faster
- Example: AES
Asymmetric
- Public/Private key pair
- Slower
- Example: RSA
SC-900 Exam Clues:
If a question mentions:
- Protecting secret information → Encryption
- Detecting file modifications → Hashing
- Verifying sender identity → Digital Signature
- Public and private keys → Asymmetric Encryption
- AES → Symmetric Encryption