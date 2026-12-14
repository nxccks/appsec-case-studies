# 02 · Automated Security CI Pipeline (SAST, Secret Scanning & Container SCA)

How I integrated automated static analysis, secret scanning, and container vulnerability scanning into TrainStation's CI pipeline, triaged the initial alerts by real-world reachability, and hardened the container build until every gate passed cleanly.

---

## 1. Pipeline Architecture

```mermaid
flowchart LR
    PUSH[Git Push / PR / Weekly Schedule] --> GL[Gitleaks: Full Git History Secret Scan]
    PUSH --> SG[Semgrep: OWASP + TS + Next.js SAST]
    PUSH --> TR1[Trivy FS: Dependency SCA + Dockerfile Misconfig]
    TR1 --> BLD[Container Build: Production Stage]
    BLD --> TR2[Trivy Image: Base OS + Runtime Packages]
```

| Stage | Tool | What It Catches | Gate Policy |
|---|---|---|---|
| **Secret Scanning** | Gitleaks (full git history) | API keys, passwords, tokens, private keys in current code or historical commits (redacted in logs) | Fail on any finding |
| **SAST** | Semgrep (OWASP Top 10 + TypeScript + Next.js + Node rulesets) | Injection sinks, XSS, broken auth patterns, container root users, CI supply-chain risks | Fail on `WARNING` / `ERROR` |
| **SCA & IaC** | Trivy filesystem scan | Known CVEs in lockfiles and container build misconfigurations | Fail on fixable `HIGH` / `CRITICAL` |
| **Container Image Scan** | Trivy image scan | OS-level CVEs and bundled runtime package vulnerabilities in the built production image | Fail on fixable `HIGH` / `CRITICAL` |

---

## 2. Initial Scan Findings & Reachability Triage

Running the pipeline against the repository surfaced **4 distinct classes of findings**. Each was triaged by actual exploitability and reachability rather than raw scanner severity alone:

| # | Tool | Finding | Raw Severity | Reachability & Triage Analysis | Remediation Applied |
|---|---|---|---|---|---|
| 1 | **Gitleaks** | Full git history scan | Pass | 0 leaked secrets detected across repository history | Kept active on every push/PR with redacted output |
| 2 | **Semgrep** | Missing non-root `USER` in database migration container stage | **ERROR** | **True Positive.** The runtime stage dropped privileges to a non-root user, but the migration stage still executed as `root`. | Fixed ownership and switched the migration stage to a non-root user |
| 3 | **Semgrep** | Mutable GitHub Actions tags (16 occurrences across workflows) | **WARNING** | **True Positive (Supply Chain).** Floating version tags can be silently repointed if an upstream action is compromised. | Pinned every workflow action to its verified 40-char commit SHA with automated dependency updates |
| 4 | **Trivy (FS)** | 3 transitive CVEs (`CRITICAL` / `HIGH`) in `cross-spawn` | **CRITICAL / HIGH** | **Low production risk (OS-specific), worth patching.** All three CVEs affect Windows command-argument handling only; production runs on Linux. Patched to protect dev machines and keep CI green. | Overrode transitive dependency to patched release and regenerated lockfile |
| 5 | **Trivy (Image)** | Multiple `HIGH` CVEs in `node-tar` | **HIGH** | **Attack-surface finding.** Both the Linux base OS and application dependencies had **0 CVEs**. The vulnerable copy came from global package managers (`npm`/`yarn`) bundled inside the base image, which are never needed at runtime. | Stripped unused package managers from the final production container stage, eliminating all bundled CVEs and shrinking image size |

---

## 3. Verification Results

After remediation, every automated gate passed cleanly:
- **Secret Scan (Gitleaks):** `PASS` (0 findings)
- **SAST (Semgrep):** `PASS` (0 findings, down from 17)
- **SCA & Container Scan (Trivy FS + Built Image):** `PASS` (0 fixable HIGH/CRITICAL vulnerabilities across lockfiles, Dockerfile, base OS, and runtime image)
