# Indicators of Compromise (IOCs)

Extracted from Case 2 (phishing sample). Case 1 (Kling) was benign — no IOCs.

> All URLs/domains are **defanged** for safety. Re-fang only inside a sandbox.

## Email indicators

| Type | Indicator |
|------|-----------|
| From (spoofed) | `no-reply@global-pay-services[.]com` |
| Return-Path | `billing@secure-account-verify[.]com` |
| Reply-To | `recover-team@mail-inbox-support[.]ru` |
| Subject | `[Action Required] Your account has been temporarily suspended - verify within 24 hours` |

## Network indicators

| Type | Indicator |
|------|-----------|
| Sender IP | `45.133.1.200` |
| Malicious URL | `hxxps://global-pay-services.account-verify-secure[.]com/login?id=8831ad92` |
| Attacker domain | `account-verify-secure[.]com` |
| Sender domains | `secure-account-verify[.]com`, `mail-inbox-support[.]ru` |

## File indicators

| Type | Indicator |
|------|-----------|
| Attachment name | `Account_Statement_Nov2026.pdf.html` (double extension) |
| SHA-256 | N/A — attachment named in email but file not included in this sample
## Recommended blocklist actions

- Block the three sender domains at the mail gateway.
- Block/sinkhole `account-verify-secure[.]com`.
- Block outbound traffic to IP `45.133.1.200`.
- Add the malicious URL to the web proxy blocklist.
