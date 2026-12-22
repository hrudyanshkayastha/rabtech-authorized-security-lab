# Data-Flow Diagram (DFD)

```mermaid
flowchart LR
    OP[Student operator<br/>Hrudyansh Kayastha]
    APP[LAB-01<br/>Training web app<br/>127.0.0.1:8080]
    VM[LAB-02<br/>Deliberately vulnerable VM<br/>192.168.56.20]
    DATA[(Synthetic lab data)]
    LOG[(Local sanitized evidence store)]
    OWNER[RabTech lab owner / approver]

    OP -->|Browser requests / test inputs| APP
    APP <-->|Lab application reads/writes| DATA
    OP -->|Approved host-only lab interaction| VM
    APP -.->|Only if designed/configured in lab| VM
    APP -->|Sanitized app logs / observations| LOG
    VM -->|Sanitized observations only| LOG
    OP -->|Scope approval / escalation| OWNER
    LOG -->|Redacted report after review| OWNER
```

## Trust boundaries
- **TB-1 — Operator to LAB-01:** localhost application boundary. Only `127.0.0.1:8080` is in scope.
- **TB-2 — Operator to LAB-02:** private host-only virtual network. Confirm isolation before any test.
- **TB-3 — Lab to evidence store:** evidence is confidential; raw secrets and real personal data must not be collected or published.
- **TB-4 — Lab to external networks:** prohibited. Any observed outbound/third-party traffic triggers immediate stop.

## Data classes
- **Synthetic lab data:** permitted for controlled exercises.
- **Confidential training evidence:** screenshots, logs, request/response excerpts; redact before sharing.
- **Secrets / credentials / real personal data:** prohibited from collection and public release.
