# Rules of Engagement — Authorized Local Cybersecurity Training Lab

**Engagement:** RabTech Academy Cybersecurity & Ethical Hacking — Legal Scope, Asset Inventory & Threat Model  
**Prepared by:** Hrudyansh Kayastha  
**Document status:** DRAFT — NOT AUTHORIZATION TO TEST  
**Version:** 1.0  
**Prepared:** 22 December 2026

## 1. Purpose and authorization gate
This document defines a proposed, restricted lab engagement. The supplied asset inventory identifies two training assets as testing-allowed, but the supplied material does not contain a signed authorization, named approving individual, or a fixed test window. Therefore, testing must not begin until RabTech's authorized representative confirms this document in writing and fills the approval fields below.

**Approving owner:** [RabTech authorized representative — name/title]  
**Written approval reference/date:** [Pending]  
**Approved start/end (timezone IST):** [Pending — exact date and time required]  
**Emergency contact / escalation channel:** [Pending]  
**Student/operator:** Hrudyansh Kayastha

## 2. In-scope assets
| ID | Asset | Owner | Location | Allowed |
|---|---|---|---|---|
| LAB-01 | Local training web app | RabTech lab | http://127.0.0.1:8080 (localhost only) | Yes, after approval |
| LAB-02 | Deliberately vulnerable VM | RabTech lab | 192.168.56.20 on private host-only network | Yes, after approval |

The host-only network must be confirmed to have no bridged/external connectivity before any interaction with LAB-02. The hostname/IP must be verified against the local VM configuration, not discovered by scanning unrelated networks.

## 3. Explicitly out of scope
- Any public IP, public website, RabTech production system, cloud service, third-party service, or other student's system.
- Any host, subnet, domain, URL, or account not explicitly listed in Section 2.
- Denial-of-service, stress/load testing, destructive testing, ransomware, destructive payloads, persistence, credential theft, phishing, social engineering, lateral movement beyond the two listed assets, and outbound traffic from LAB-02.
- Scanning the wider LAN, internet, VPN, Wi-Fi, or any network outside the isolated host-only segment.
- Accessing real personal, financial, institutional, or customer data. Use synthetic lab data only.

## 4. Permitted test approach
After written approval, use only low-impact manual validation and non-destructive checks against the two listed lab assets. Prefer test accounts and synthetic records. Do not attempt to bypass isolation or access real data. Record the exact asset, action, timestamp, tool/version, result, and evidence reference for each test. No automated high-rate scanning.

## 5. Test window and rate limits
Testing is permitted only during the exact approved window entered in Section 1. "Student-defined approved window" in the supplied CSV is not a concrete time authorization. Until the owner confirms a fixed window, status remains **HOLD — NO TESTING**. Use conservative request rates and stop if the service becomes unstable.

## 6. Evidence handling
- Classification: Confidential training evidence (as supplied in the asset inventory).
- Capture only the minimum evidence needed: redacted screenshots, request/response excerpts, logs, and timestamps.
- Do not collect secrets, real personal data, session tokens, passwords, or unrelated files.
- Redact credentials, tokens, cookies, IPs of unrelated systems, and personal data before sharing.
- Store evidence locally in an access-controlled folder; do not publish raw logs, secrets, VM images, or personal data.
- Public submission should contain this sanitized dossier only, not exploit payloads or sensitive raw evidence.
- Retain evidence only as long as required by the programme; securely delete it when the owner confirms the retention period has ended.

## 7. Stop conditions
Stop immediately and notify the owner if any of the following occurs:
1. Target identity or scope cannot be confirmed.
2. Traffic appears to leave localhost or the host-only network.
3. Any third-party or production asset is reached or appears in results.
4. Service instability, unexpected data modification, data loss, or availability degradation occurs.
5. Real personal data, credentials, or sensitive records are encountered.
6. A test requires persistence, destructive actions, privilege escalation on a host not explicitly authorized, or an out-of-scope technique.
7. The approved window expires, authorization is withdrawn, or the owner requests a stop.

On stop: cease requests, preserve minimal relevant logs without further interaction, do not attempt cleanup that could alter evidence, and report the event through the approved escalation channel.

## 8. Escalation and reporting
Initial notification: [Owner contact pending]. Report the asset ID, timestamp (IST), action immediately preceding the event, observed impact, and evidence reference. Do not disclose details publicly before the owner authorizes disclosure.

## 9. Acknowledgement
**Student/operator:** Hrudyansh Kayastha — Signature/date: [Pending]  
**Authorizing owner:** [Name/title/signature/date: Pending]

This draft documents proposed boundaries; it does not itself grant permission. Written approval by the asset owner is mandatory before testing.
