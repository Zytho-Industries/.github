# Security Policy — Zytho Industries

Security and patient data privacy are foundational to everything we build at **Zytho Industries**.

## Reporting a Vulnerability

If you discover a security vulnerability, please **do not** open a public GitHub issue.

Instead, report it privately to our security team:
- **Email:** `security@zytho.in` *(replace with your active security/founder email)*
- Please include steps to reproduce, affected endpoints/components, and potential impact.

We aim to acknowledge reports within **48 hours** and provide a remediation timeline as quickly as possible.

## Data & Compliance Standards
- All repositories must enforce **Secret Scanning** and **Push Protection**.
- Never commit API keys, database credentials, `.env` files, or sample patient PII/PHI.
- Production health data is hosted in India (`ap-south-1`) and encrypted at rest (AES-256) and in transit (TLS 1.3).
