# Security Policy

## Supported Versions

| Version | Supported |
|---|---|
| 1.x | Yes |

## Memory Policy Engine Security Model

The Memory Policy Engine rejects the following input types at Gate 0 before any memory processing occurs:

- Passwords and passphrases
- API keys and access tokens
- Private keys and seed phrases
- Phone numbers and physical addresses
- Government identifiers and birthdates
- Social security numbers and national IDs
- Credit card numbers and financial account details
- Hateful, toxic, or harmful content

These categories are never written to storage under any circumstances. The agent rejects them immediately upon detection and informs the user.

### Why This Matters

Walrus Memory blobs are permanent and immutable. Once written, content cannot be deleted. Gate 0 ensures that sensitive content never reaches the storage layer in the first place.

### Delegate Key Security

- The agent operates using a delegate key, not the owner's primary wallet key.
- Delegate keys grant read and write access to memory only. They cannot transfer tokens or grant access to other users.
- If a delegate key is compromised, revoke it at memory.walrus.xyz.
- The agent will never ask for your seed phrase or primary wallet private key.

### Session Privacy

- Users can declare a session confidential at any time. The agent suppresses all memory writes for the duration of that session.
- Users can veto individual writes by saying "don't save this."

### Reporting a Vulnerability

If you discover a security vulnerability in this project, please open a GitHub issue with the label "security." Do not disclose sensitive vulnerabilities in public forums before they are addressed.

## Responsible Disclosure

We request that security researchers:

1. Report vulnerabilities privately via GitHub issues.
2. Allow reasonable time for assessment and remediation before public disclosure.
3. Do not access or modify user data without permission.
