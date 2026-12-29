# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in `blood-s3` (such as credential leakage, SigV4 canonicalization flaws, header injection, SSRF/endpoint bypass, or XML parsing DoS), please do **not** open a public issue.

Instead, report it privately via GitHub Security Advisories on [danieljohnmorris/blood-s3](https://github.com/danieljohnmorris/blood-s3/security/advisories/new).

Please include:
- A clear description of the vulnerability and impact
- Minimal reproduction steps or a failing test case
- Blood toolchain version (`blood --version`)
