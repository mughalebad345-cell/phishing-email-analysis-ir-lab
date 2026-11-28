# Case 2 — Phishing Analysis: "Account temporarily suspended"

**Date analyzed:** 2026-11-28
**Analyst:** Ebad Mughal
**Sample:** `samples/suspicious_account_notice.eml` (synthetic training artifact, defanged)
**Final verdict:** 🚩 **PHISHING — credential harvesting via spoofed sender**

## 1. Sender authentication

From the `Authentication-Results` header:

```
spf=fail   (sender IP 45.133.1.200 not permitted for secure-account-verify.com)
dkim=none
dmarc=fail (p=none) header.from=global-pay-services.com
```

| Check | Result |
|-------|--------|
| SPF   | **FAIL** — sending IP not authorized |
| DKIM  | **none** — message not signed |
| DMARC | **FAIL** — From-domain does not align |

Authentication fails on every mechanism → strong spoofing indicator.

## 2. Address consistency (mismatch = red flag)

| Field | Value | Note |
|-------|-------|------|
| From | `no-reply@global-pay-services.com` | what the victim sees |
| Return-Path | `billing@secure-account-verify.com` | **different domain** |
| Reply-To | `recover-team@mail-inbox-support.ru` | **third, unrelated domain (.ru)** |

Three different domains across From / Return-Path / Reply-To — a classic spoofing
and reply-redirection pattern.

## 3. Sending infrastructure

- Originating IP `45.133.1.200` via `mail.secure-account-verify.com`.
- `X-Mailer: PHPMailer` — commonly used by bulk phishing scripts.
- Action: check `45.133.1.200` in **AbuseIPDB** → *(paste the abuse score here)*.

## 4. Content & intent — social engineering levers

- **Fear / urgency:** "account has been TEMPORARILY SUSPENDED", "within 24 hours",
  "permanently deactivated", "balance will be forfeited".
- **Authority:** pretends to be a payment-services security team.
- **Call to action:** a verification link + a fake attachment.

## 5. URLs and attachments

| Indicator | Value (defanged) | Why malicious |
|-----------|------------------|---------------|
| Link | `hxxps://global-pay-services.account-verify-secure[.]com/login?id=8831ad92` | **lookalike** — real brand name is only a *subdomain* of `account-verify-secure[.]com`, which is attacker-owned |
| Attachment | `Account_Statement_Nov2026.pdf.html` | **double extension** — it's an **HTML** file (likely a fake login page), not a PDF |

**Hands-on steps to complete (do these yourself and paste results):**
- [ ] Submit the URL to **URLScan.io** → paste verdict/screenshot
- [ ] Submit the URL/domain to **VirusTotal** → paste detection count
- [ ] Check the IP in **AbuseIPDB** → paste abuse confidence score

## 6. Verdict

**Phishing (credential harvesting).** The email spoofs a payment provider, fails
all authentication, uses urgency, and points to a lookalike login page with a
disguised HTML attachment.

**MITRE ATT&CK:** T1566.002 (Spearphishing Link), T1656 (Impersonation).

**Recommended actions:** block sender domains and IP, add URL to blocklist,
alert the user, and delete the message from any other affected mailboxes.
