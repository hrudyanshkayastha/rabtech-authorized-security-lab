# STRIDE Threat Register — Local Training Lab

**Scope:** LAB-01 (`127.0.0.1:8080`) and LAB-02 (`192.168.56.20`, private host-only network).  
**Assumptions:** synthetic data only; no production or third-party assets; all testing held pending written authorization.

| ID | STRIDE | Abuse case | Asset / boundary | Likelihood | Impact | Priority | Mitigation / validation |
|---|---|---|---|---|---|---|---|
| T-01 | Spoofing | Attacker impersonates a lab user or reuses a weak/default credential | LAB-01 identity boundary | Medium | High | High | Unique test accounts; strong password policy; secure session handling; verify authentication and account lockout behavior without password spraying |
| T-02 | Tampering | Authenticated user changes another user's record or alters stored lab data | LAB-01 app/data boundary | Medium | High | High | Server-side authorization on every object; input validation; integrity checks; test only synthetic records |
| T-03 | Repudiation | User actions cannot be attributed because audit events are missing or mutable | LAB-01 logging boundary | Medium | Medium | Medium | Timestamped append-oriented audit logs; actor/action/object/result fields; restrict log write access; verify event coverage |
| T-04 | Information Disclosure | Error pages, endpoints, or misconfigured access controls expose lab records or secrets | LAB-01 app/data boundary | Medium | High | High | Least privilege; safe error handling; no secrets in responses/logs; synthetic data; verify access control with two test identities |
| T-05 | Denial of Service | Excessive requests or resource exhaustion makes the training app unavailable | LAB-01 availability boundary | Medium | High | High | No DoS/load testing in this engagement; conservative manual request rate; health monitoring; stop on instability |
| T-06 | Elevation of Privilege | Low-privilege lab user reaches admin-only functionality | LAB-01 role boundary / LAB-02 guest-host boundary | Medium | High | High | Server-side role checks; least privilege; patch baseline; verify with designated test roles only; no host privilege escalation |
| T-07 | Spoofing / boundary escape | VM traffic escapes host-only segment to LAN or internet | LAB-02 network boundary | Low–Medium | Critical | Critical | Confirm host-only adapter; disable bridged/NAT adapters; verify routes before test; stop immediately on any outbound traffic |
| T-08 | Information Disclosure | Evidence files accidentally expose credentials, tokens, or personal data | Evidence storage / public submission boundary | Medium | High | High | Redact before export; keep raw evidence private; publish sanitized report only; access-controlled storage |

## Ranked mitigation order
1. **Critical:** Prove LAB-02 is isolated; no testing until network boundary is confirmed.
2. **High:** Enforce authentication, object-level authorization, role checks, safe error handling, and evidence redaction.
3. **Medium:** Improve audit logging and attribution.
4. **Operational:** No DoS, persistence, destructive tests, or external scanning; enforce stop conditions.

Risk ratings are qualitative planning estimates, not measured findings. No vulnerability has been claimed as discovered or exploited.
