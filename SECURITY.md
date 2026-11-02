# Security Policy

Security is foundational to **NodeAuth**. We appreciate the work of security researchers and community members who help keep NodeAuth and its users safe.

## Supported Versions

Security updates are provided for the latest released versions across the NodeAuth ecosystem:

| Component | Supported | Distribution Channel |
| :--- | :--- | :--- |
| **NodeAuth Mobile App** (iOS / Android) | Latest release | App Store, Google Play, GitHub Releases |
| **NodeAuth Browser Extension** | Latest release | Chrome Web Store / Edge Add-ons / Firefox Add-ons |
| **NodeAuth BYOS** (Self-Hosted Server) | Latest release | [nodeauth-byos](https://github.com/nodeauth/nodeauth-byos) |
| **NodeAuth Web** | Production | `nodeauth.io` / `demo.nodeauth.io` |

Please make sure you are testing against the latest version before submitting a report.

---

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or public social channels.**

### Preferred Channel: GitHub Security Advisories
Please submit vulnerabilities privately via GitHub Private Vulnerability Reporting:
- 👉 **[Report a vulnerability on GitHub](https://github.com/nextmatrixllc/nodeauth/security/advisories/new)**

### Alternative Channel: Email
If you are unable to use GitHub Security Advisories, please email us at:
- 📧 **support@nextmatrix.app** (please include `[Security]` in the subject line)

---

## What to Include in Your Report

To help us triage and reproduce the issue quickly, please include:
- A clear description of the vulnerability and its potential security impact (e.g., key leakage, authentication bypass, cryptographic weakness, XSS/SSRF).
- Affected component and version/platform (e.g., iOS `1.2.x`, Android APK, Chrome Extension, BYOS, or `nodeauth.io`).
- Step-by-step reproduction instructions, proof-of-concept (PoC) code, or screenshots/recordings.
- Any relevant logs or configuration details (please redact any real user secrets or tokens).

---

## Response & Disclosure Timeline

We follow coordinated vulnerability disclosure:
- **Acknowledgment**: Within **48 hours** of receiving your report.
- **Triage & Assessment**: Within **5 business days**, we will confirm whether the issue is reproducible and share an initial severity assessment.
- **Remediation**: Critical and high-severity issues are prioritized for immediate patching and release.
- **Disclosure**: We kindly ask that you allow us reasonable time to release a fix and notify users before publicly disclosing details. With your permission, we are happy to credit your contribution in our release notes.

---

## Scope & Out of Scope

### In Scope
- Cryptographic implementation flaws (TOTP/HOTP, key derivation, vault encryption/decryption, PGP/backup handling).
- Local secret storage vulnerabilities (e.g., Keychain, Android Keystore, SQLite vault, browser extension storage).
- Authentication, session, or authorization bypasses in `nodeauth-byos` or `nodeauth.io`.
- Memory corruption, sensitive data logging, or unintended data exfiltration.

### Out of Scope
- Denial of Service (DoS/DDoS), volumetric attacks, or brute-force/rate-limit testing against `demo.nodeauth.io` or production infrastructure.
- Social engineering, phishing, or physical attacks against users or team members.
- Automated scanner outputs (e.g., missing headers or theoretical findings) without a working proof-of-concept or demonstrable security impact.
- Vulnerabilities in third-party services or dependencies that do not affect NodeAuth.

---

## Safe Harbor

We will not pursue legal action against researchers who conduct good-faith security testing in accordance with this policy, avoid accessing or modifying other users' data, and report findings privately without public exploitation.
