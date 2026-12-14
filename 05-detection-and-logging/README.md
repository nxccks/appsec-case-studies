# 05 · Security Telemetry & Exploit Detection Validation

Structured logging, automatic PII/secret redaction, cross-layer request correlation, and custom operator visibility built to verify that offensive probes (IDORs, vertical RBAC attempts, mass-assignment tampering) produce reliable security telemetry.

---

## 1. Telemetry Flow

```mermaid
flowchart LR
    REQ[Client Request] -->|Edge Trace ID| RP[Reverse Proxy JSON Audit Log]
    RP -->|x-request-id| APP[Application Structured JSON Logger]
    APP -->|Rotated stdout/stderr| DOCK[Container Log Rotation]
    APP -->|Security Audit Rows| PG[(PostgreSQL Database)]

    DOCK --> VIEW[Mesh-Only Container Log Viewer]
    DOCK --> CLI[Host Log Triage CLI]
    RP --> CONSOLE[Mesh-Only Edge Security Console]
    PG --> CONSOLE
    PG --> CLI
```

---

## 2. Application Logging Design

All raw `console.log` / `console.error` calls across the application were replaced with a zero-dependency structured JSON logger:

- **Consistent JSON schema:** Every line emits `{ ts, level, service, env, event, reqId?, ...fields, err? }`.
- **Environment-aware verbosity:** Verbose debugging in isolated staging, info-level in production, with warnings and errors routed to `stderr`.
- **Automatic PII & secret redaction:**
  - Sensitive keys (`password`, `secret`, `token`, `cookie`, `authorization`, `api_key`, `totp`, `backupCode`, `session`, `private_key`) are automatically replaced with `"[REDACTED]"`.
  - Email fields are masked (e.g., `a***@example.com`) so operational issues remain debuggable without exposing raw addresses.
  - String values and stack traces are bounded to prevent log flooding.
- **Cross-layer correlation (`x-request-id`):** Edge request IDs propagate through the reverse proxy into the application and response headers so a single ID links edge logs, application logs, and client testing tools (such as Burp Suite).

---

## 3. Validating Real-Time Exploit Detection

Denied authorization checks (`outcome: "denied"`) and tampered requests (`outcome: "invalid"`, such as privileged fields injected into form actions) are persisted in the database audit table **and** emitted immediately as `warn`-level structured JSON records:

```json
{
  "ts": "2026-12-13T06:42:47.710Z",
  "level": "warn",
  "service": "trainstation",
  "env": "staging",
  "event": "audit.security_event",
  "action": "media_resource.view",
  "outcome": "denied",
  "target": "media_resource",
  "targetId": "<redacted-uuid>",
  "reason": "not_own_or_coached",
  "userId": "<redacted-user-id>",
  "ip": "<redacted-ip>"
}
```

During [03 · White-Box Web Penetration Test Report](../03-whitebox-pentest-report/), correlating Burp Repeater probes against this live stream immediately caught two detection blind spots (`TS-02` and `TS-03`), which were patched and re-verified.

---

## 4. Retention & Operator Visibility

- **Log rotation & retention:** Container JSON logs are size- and count-bounded; database audit and sign-in tables are automatically pruned on a rolling retention schedule; reverse proxy logs rotate via `logrotate`.
- **CLI & Mesh-Only Web Visibility:** Fast host CLI filtering (live stream, error filter, cross-layer request ID trace) paired with a mesh-only container log viewer and a custom responsive Edge Security Console for reviewing WAF blocks, active bans, and edge health.
