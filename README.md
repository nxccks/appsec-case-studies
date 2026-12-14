# Application Security & Penetration Testing Case Studies

An ongoing technical write-up of how I **pentest and harden** my own self-hosted web applications, mobile clients (Android), and Linux home-lab infrastructure.

Every case study is approached from an **offensive-first perspective**: mapping the attack surface, testing manually with Burp Suite / Android reverse-engineering tools against OWASP standards (ASVS / MASVS), documenting reproducible findings with CVSS ratings, and then verifying the remediations end-to-end.

> **OPSEC & Sanitization Policy:** All live IP addresses, hostnames, port numbers, real API routes, internal source file paths, cookie names, WAF tuning parameters, credentials, tokens, commit hashes, and user PII are completely redacted or replaced with generic placeholders (`<redacted>`).

---

## Engagement 01 · TrainStation (Multi-Tenant Web & Mobile SaaS)

**Target Stack:** Next.js 16 (App Router & Server Actions) · React 19 · PostgreSQL 17 · Prisma 7 · Native Kotlin Android Client · Linux / Docker / Nginx / CrowdSec WAF

### Offensive Testing & Attack Surface Assessments

| # | Write-Up | Focus & Tools | Status |
|---|---|---|---|
| 01 | [White-Box Web Penetration Test Report](./03-whitebox-pentest-report/) | Manual testing with **Burp Suite Proxy & Repeater** (horizontal IDOR, vertical RBAC, mass assignment, MIME spoofing, CSRF, caching) + CVSS findings & verified retests | Completed |
| 02 | [Attack Surface Mapping & STRIDE Threat Model](./01-threat-model-trainstation/) | Crown-jewel identification, trust boundaries, data flows, and concrete attack hypotheses driving the pentest scope | Completed |
| 03 | [Web Application Pentesting Playbook](./06-web-pentest-methodology/) | Repeatable OWASP ASVS testing checklist tailored for modern Next.js App Router, Server Actions, and multi-tenant APIs | Completed |
| 04 | **Android APK Static & Dynamic Pentest (OWASP MASVS / MASTG)** | APK signature & manifest audit (`apktool`, `apksigner`), Kotlin decompilation (`jadx`), WebView & deep-link exploitation (`adb`), Burp Suite MITM, and TLS pinning bypass (`Frida`) | In Progress |

### Remediation, DevSecOps & Defense Verification

Understanding how defenses break also means knowing how to engineer fixes that actually hold up under retesting:

| # | Write-Up | What Was Built & Verified |
|---|---|---|
| 05 | [Automated Security CI Pipeline](./02-devsecops-ci-pipeline/) | Gitleaks secret scanning, Semgrep SAST, Trivy SCA/container scanning, real-world reachability triage, and non-root container hardening |
| 06 | [Zero-Trust Linux Edge Hardening](./04-zero-trust-edge-architecture/) | Eliminating exposed WAN ports via outbound tunnel, local OWASP CRS WAF validation, and default-deny WireGuard ACLs with policy unit tests |
| 07 | [Security Telemetry & Exploit Detection Validation](./05-detection-and-logging/) | Validating that unauthorized probes emit structured JSON audit events with PII redaction and cross-layer request correlation |

---

*This repository is actively maintained as a living record of my offensive security assessments and hardening work across self-hosted web apps, Android builds, and Linux home-lab targets.*
