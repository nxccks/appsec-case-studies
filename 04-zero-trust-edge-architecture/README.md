# 04 · Zero-Trust Linux Edge Hardening (Defense-in-Depth Architecture)

A defense-in-depth architecture securing self-hosted web applications on a Linux home server with **zero open inbound router ports**, local OWASP Core Rule Set (CRS) WAF enforcement, and default-deny WireGuard VPN operator access verified by automated ACL policy tests.

> **OPSEC note:** All hostnames, IP addresses, port numbers, sibling services, and WAF tuning thresholds are intentionally generalized or omitted.

---

## 1. High-Level Architecture

```mermaid
flowchart TB
    INET[Public Internet] -->|HTTPS / TLS 1.3| TUN[Managed Edge & Outbound Tunnel]

    subgraph HOST["Linux Application Host (0 Inbound WAN Ports)"]
        TUN -->|Outbound-only tunnel| RP[Reverse Proxy]
        RP <-->|Loopback Only| WAF[Local WAF Engine + OWASP CRS]
        RP -->|Loopback Only| APP1[TrainStation Container]
        RP -->|Loopback Only| APP2[Other Isolated Containers]
        APP1 -->|Loopback Only| DB[(PostgreSQL Database)]
    end

    subgraph VPN["Private WireGuard Mesh (Default-Deny ACLs)"]
        OP[Operator Workstation / Mobile] -->|Explicit ACL Allowlist| INT[Isolated Staging & Observability Tools]
        OP -->|Explicit ACL Allowlist| SSH[Admin SSH]
    end
```

---

## 2. Four Layers of Defense-in-Depth

### Layer 1 · Zero Open Inbound Ports
- **Threat mitigated:** Direct residential WAN IP scanning, port-knocking, and bypassing edge DDoS/bot protections.
- **Design:** An outbound-only encrypted tunnel connects the Linux host to the edge network. Zero inbound ports are forwarded on the home router.

### Layer 2 · Reverse Proxy + Local OWASP CRS WAF
- **Threat mitigated:** Automated vulnerability scanners (CMS/path-traversal probes), SQLi/XSS payloads, and credential stuffing floods.
- **Design:**
  - Every proxied request is inspected locally against an OWASP Core Rule Set WAF and a shared local ban list before reaching application containers.
  - **Local-only privacy:** External telemetry sharing is disabled so logs and ban decisions stay on-host.
  - **Cross-site defense:** An IP banned for probing one hosted application is automatically blocked across all other virtual hosts on the same edge.
  - **Observed effectiveness:** Automated scanners probing common traversal and CMS paths are dropped with `403` at the reverse proxy before reaching the application runtime.

### Layer 3 · Zero-Trust Operator Access (Default-Deny VPN ACLs + Policy Unit Tests)
- **Threat mitigated:** Lateral movement, exposed admin/staging panels, and accidental port exposure.
- **Design:**
  - Every internal service (staging instance, container log viewer, and security dashboard) binds **strictly** to the private WireGuard interface (never wildcard interfaces and never overlapping loopback ports used by production containers).
  - VPN ACLs enforce **default-deny**: only explicitly authorized `(source, destination, service)` tuples are permitted.
  - **Automated ACL Policy Tests:** Every ACL update is validated by automated allow/deny unit tests before deployment, asserting that unauthorized peers are always blocked from database, raw HTTP, and management ports.

#### Conceptual Default-Deny ACL Pattern
```json
{
  "grants": [
    {
      "src": ["group:operators"],
      "dst": ["tag:app-host"],
      "ip":  ["tcp:<internal-ops-ports>", "tcp:<ssh-port>"]
    }
  ],
  "tests": [
    {
      "src": "operator-workstation",
      "accept": ["app-host:<internal-ops-ports>"],
      "deny":   ["app-host:<db-port>", "app-host:<raw-http-port>"]
    }
  ]
}
```

### Layer 4 · Service & Container Isolation
- PostgreSQL binds strictly to loopback (unreachable from LAN, WAN, or VPN peers).
- Both runtime and migration container stages execute as non-root users with unused package managers stripped from production images.

---

## 3. Verification Checklist
- Automated edge health checks confirm reverse proxy configuration validity, active WAF bouncer, and local WAF engine connectivity.
- Socket binding audits (`ss -tlnp`) confirm loopback-only binding for databases/production containers and VPN-only binding for internal staging and observability tools.
- Automated ACL unit tests pass on every policy change before rules take effect.
