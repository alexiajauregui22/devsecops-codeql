# DevSecOps CodeQL Demo

This repo integrates **CodeQL (SAST)** into GitHub Actions to detect vulnerabilities before code reaches production.

## What it does
- Scans the Python code automatically on every pull request.
- Detects vulnerabilities like SQL injection and flags the exact line.
- Blocks the merge if the security check fails.

## Tech stack
Python · Flask · GitHub Actions · CodeQL

## Security controls
- **SAST:** CodeQL on every pull request, with Copilot Autofix
- **SCA:** Dependabot alerts, security updates and weekly version updates
- **DAST:** OWASP ZAP baseline scan on every pull request
- **Secrets:** Secret scanning + push protection
- **Governance:** Branch ruleset requiring PRs and CodeQL results on main

## Results
ZAP initially found 2 medium and 6 low findings (missing security headers).
After adding CSP, anti-clickjacking and cross-origin headers, all were resolved.
