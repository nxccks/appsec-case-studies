# 01 · Attack Surface Mapping & Threat Model (STRIDE)

An offensive-first attack surface map and STRIDE threat model for **TrainStation**, a multi-tenant strength-coaching web application (Next.js App Router, React, PostgreSQL, Prisma) hosted on a self-managed Linux home server behind **Cloudflare Tunnel**, **Nginx**, **CrowdSec AppSec WAF (OWASP CRS)**, and **Tailscale WireGuard**.

---

## 1. System Overview & High-Value Assets

### User Roles
- **Anonymous Visitor:** Public entry pages, authentication, and sign-up flows.
- **Athlete:** Logs workouts, uploads form videos and progress photos, submits daily check-ins, and views own billing records.
- **Coach:** Manages linked athletes (active coach-athlete relationships only), authors programs, reviews check-ins, and manages payment packages within plan seat limits.
- **Admin / Super Admin:** Platform operations, user management, subscription approvals, and security audit review.

### High-Value Assets ("Crown Jewels")
| Asset | Why an Attacker Targets It | Primary Impact |
|---|---|---|
| **Accounts & Sessions** (Admin, Coach, Athlete) | Account takeover, impersonating a coach to tamper with payment methods, or full platform control via Admin | Integrity, Confidentiality, Financial |
| **Sensitive Personal Media & Records** (Progress Photos, Receipts, Check-Ins, PII) | Body progress photos and payment receipts are highly sensitive personal data; unauthorized access causes severe privacy harm | Confidentiality |
| **Application & Host Runtime** | Remote Code Execution (RCE) via media transcoding, file upload abuse, or dependency exploits compromises hosted services and databases | Confidentiality, Integrity, Availability |
| **Billing & Subscription Integrity** | Bypassing seat limits, forging payment confirmations, or tampering with receiving payment details | Integrity, Business Logic |

---

## 2. Attack Surface & Trust Boundaries

```mermaid
flowchart LR
    U[User Browser / Mobile Client] -->|HTTPS| EDGE[Cloudflare Tunnel & Nginx]

    subgraph TB1["TB1: Public Edge"]
        EDGE <--> WAF[CrowdSec Bouncer + AppSec WAF]
    end

    subgraph TB2["TB2: Application Runtime (Isolated Container)"]
        EDGE -->|Loopback Only| PX[Request Proxy Layer]
        PX --> APP[Server Actions & API Handlers]
        APP --> DAL[Server-Side Authorization Layer]
    end

    subgraph TB4["TB4: Storage & External Services"]
        DAL --> DB[(PostgreSQL Database)]
        APP --> DISK[(Private Media Volume + Transcoder)]
        APP --> EXT[Outbound Notifications]
    end

    ADM[Operator via Tailscale] -.->|WireGuard Default-Deny ACL| OPS[Staging, Dozzle & Edge Console]
```

### Trust Boundaries
- **TB1 (Public Internet -> Edge):** Untrusted traffic enters through an outbound-only edge tunnel into a reverse proxy and OWASP CRS WAF with zero inbound ports exposed on the host network.
- **TB2 (Edge -> App):** Requests pass over loopback into the Next.js runtime (optimistic session routing, request correlation, Server Actions, and API routes).
- **TB3 (Cross-Tenant & Role Boundary inside App):** Isolation between Anonymous, Athlete, Coach (scoped only to active coach-athlete links), and Admin roles.
- **TB4 (App -> Storage & External Services):** Parameterized ORM queries, non-public media storage with sandboxed transcoding, and outbound messaging.

---

## 3. STRIDE Threat Matrix & Pentest Hypotheses

| Category | Attack Scenario | Boundary | Existing Controls | Pentest Verification Target (Module 03) |
|---|---|---|---|---|
| **Spoofing** | Credential stuffing or brute-forcing privileged accounts | TB1, TB2 | Per-IP rate limiting, bot challenge on sign-up, bcrypt hashing, mandatory TOTP 2FA with replay protection for admins | Test rate-limit bypass via forwarded-header spoofing and inspect reset token entropy/expiry |
| **Tampering** | Mass assignment or privilege escalation via form tampering (injecting privileged role/plan fields) | TB2, TB3 | Strict schema validation on Server Actions and server-side unexpected-field audit flagging | Inject privileged fields into Coach/Athlete Server Actions and verify both rejection and detection |
| **Tampering** | Malicious file upload (polyglot HTML/SVG XSS, oversized payloads, or crafted video targeting transcoder) | TB2, TB4 | Raw binary upload with magic-byte sniffing, strict MIME allowlist, Origin/Referer CSRF check, non-shell transcoder execution with timeouts | Test MIME spoofing, cross-site upload CSRF, path traversal, and response headers (`nosniff`) |
| **Repudiation** | Compromised user or admin performs destructive actions without trace | TB2, TB3 | Persistent database audit trail + structured JSON security logs correlated by request ID | Verify every sensitive mutation and denied probe emits a structured security event |
| **Information Disclosure** | Horizontal IDOR: Athlete A reads Athlete B's progress photos, videos, or receipts; Coach A accesses Coach B's roster | TB3 | Server-side ownership and active-link authorization checks; media stored outside public webroot and served via authenticated APIs | Systematically replay resource IDs across swapped low-privilege sessions for both reads and mutations |
| **Information Disclosure** | PII, tokens, or stack traces leaking into logs or HTTP responses | TB2, TB4 | Structured logger with automatic secret redaction and email masking | Audit API error responses and cache headers on sensitive media endpoints |
| **Denial of Service** | Disk/CPU exhaustion via repeated large uploads or concurrent media transcoding | TB1, TB4 | Serialized single-worker transcode queue, per-user media caps, automated orphan cleanup, log rotation, WAF rate blocking | Verify upload size caps are enforced before full memory buffering |
| **Elevation of Privilege** | Coach bypasses plan seat limits or Athlete accesses Coach/Admin APIs | TB3 | Server-side role guards and plan-derived seat caps | Test vertical RBAC across all privileged API endpoints and race conditions near seat limits |
