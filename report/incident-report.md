# Incident Report — Phishing Email (Credential Harvesting)

| Field | Detail |
|-------|--------|
| **Report ID** | IR-2026-001 |
| **Analyst** | Ebad Mughal |
| **Date** | 2026-11-28 |
| **Classification** | Phishing — Credential Harvesting |
| **Severity** | High |
| **Status** | Closed — contained |
| **Framework** | NIST SP 800-61 (IR lifecycle) · MITRE ATT&CK |

---

## 1. Executive Summary

A suspicious email was reported for review. Analysis of two emails was performed.
One ("Kling Image 4.0") was confirmed **legitimate** marketing and cleared. The
second, claiming the recipient's account was "temporarily suspended," was
confirmed **phishing**: it spoofed a payment provider, failed all sender
authentication (SPF/DKIM/DMARC), and directed the user to a lookalike login page
designed to steal credentials. No evidence the user clicked. Sender indicators
were added to blocklists.

## 2. Detection

- **Source:** user-reported email in mailbox.
- **Trigger:** urgent "account suspended" language and a suspicious link.

## 3. Analysis (NIST: Detection & Analysis)

**Authentication:** SPF = fail, DKIM = none, DMARC = fail.
**Address mismatch:** From, Return-Path, and Reply-To use three different domains.
**Social engineering:** urgency + authority + call to action.
**Payload:** lookalike URL `account-verify-secure[.]com` and a double-extension
HTML attachment (`...pdf.html`).

**MITRE ATT&CK techniques:**
- T1566.002 — Phishing: Spearphishing Link
- T1656 — Impersonation

Full working: `../analysis/02-phishing-sample-analysis.md`. Indicators: `../iocs/`.

## 4. Containment, Eradication & Recovery

**Containment**
- Blocked sender domains `secure-account-verify[.]com`, `mail-inbox-support[.]ru`, `global-pay-services[.]com`.
- Blocked sender IP `45.133.1.200`; added URL to proxy blocklist.

**Eradication**
- Searched all mailboxes for the subject/sender and removed copies.

**Recovery**
- Confirmed the user did **not** enter credentials. No password reset required.
- Had it been clicked: force password reset + enable MFA + review sign-in logs.

## 5. Lessons Learned

- Sender authentication (SPF/DKIM/DMARC) is the fastest reliable triage signal.
- From/Return-Path/Reply-To mismatch is a high-confidence phishing indicator.
- User reporting worked — reinforce phishing-awareness training.
- **Recommendation:** enforce a stricter DMARC policy and add a mail-gateway
  rule to flag double-extension attachments.

## 6. Appendix — IOCs

See `../iocs/iocs.md` and `../iocs/iocs.csv`.
