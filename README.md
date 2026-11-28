# Phishing Email Analysis & Incident Response Lab

A hands-on SOC lab that analyzes suspicious emails end to end: header analysis,
SPF/DKIM/DMARC verification, URL and attachment inspection, IOC extraction, and
a full incident response write-up following the NIST lifecycle.

The lab works **two real cases side by side** — because a SOC analyst's job is
not only to catch phishing, but to *correctly clear* legitimate mail and avoid
false positives:

| Case | Email | Verdict |
|------|-------|---------|
| 1 | Marketing newsletter ("Kling Image 4.0 Is Now Live") | **Benign** — correctly cleared |
| 2 | "Account temporarily suspended – verify within 24 hours" | **Phishing** — flagged and reported |

## What this demonstrates

- Reading raw email headers and the `Received` chain
- Verifying sender authentication: **SPF, DKIM, DMARC**
- Spotting sender spoofing (From vs Return-Path vs Reply-To mismatch)
- Identifying lookalike domains and malicious URLs (defanged)
- Extracting and documenting **IOCs** (indicators of compromise)
- Writing a professional **incident report** mapped to **MITRE ATT&CK** and the
  **NIST IR lifecycle**

## Repo structure

```
phishing-email-analysis-ir-lab/
├── README.md
├── samples/        # the .eml files analyzed
├── analysis/       # step-by-step analysis of each email
│   ├── 00-methodology.md
│   ├── 01-kling-benign-triage.md
│   └── 02-phishing-sample-analysis.md
├── iocs/           # extracted indicators
│   ├── iocs.md
│   └── iocs.csv
└── report/
    └── incident-report.md
```

## Tools used

- **Email header analysis:** MxToolbox Email Header Analyzer, Google Admin Toolbox Messageheader
- **Reputation / sandbox:** VirusTotal, URLScan.io, AbuseIPDB
- **Decoding / IOC work:** CyberChef
- **Reference frameworks:** MITRE ATT&CK, NIST SP 800-61 (IR lifecycle)

## How to reproduce

1. Open any `.eml` in a plain text editor to read the headers.
2. Paste the header block into MxToolbox Email Header Analyzer.
3. Check the `Authentication-Results` line for SPF / DKIM / DMARC.
4. Compare `From`, `Return-Path`, and `Reply-To`.
5. Defang and check every URL in VirusTotal / URLScan before visiting.
6. Record findings in `analysis/`, indicators in `iocs/`, and the conclusion in `report/`.

> **Safety note:** The phishing sample in `samples/` is a **synthetic training
> artifact**. All malicious URLs are **defanged** (`hxxp`, `[.]`) and the domains
> do not resolve. Never visit a live phishing URL from a normal browser.

---
*Author: Ebad Mughal — Junior SOC Analyst portfolio project.*
