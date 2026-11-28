# Methodology — How Each Email Is Analyzed

Every email in this lab is triaged with the same repeatable checklist. This is
the exact order a SOC analyst works through when a suspicious email lands.

## Step 1 — Sender authentication (the `Authentication-Results` header)

| Mechanism | What it proves | Fail means |
|-----------|----------------|-----------|
| **SPF**   | The sending IP is authorized to send for the envelope domain | Sender IP not approved — possible spoof |
| **DKIM**  | The message was cryptographically signed by the domain and not altered | Missing/invalid signature — tampering or spoof |
| **DMARC** | From-domain alignment + what to do on failure (`none`/`quarantine`/`reject`) | Fail with `p=none` — domain owner isn't enforcing |

All three **pass** → strong evidence the sender is genuine.
Any **fail**, especially SPF+DMARC → treat as suspicious.

## Step 2 — Address consistency

Compare three fields:
- `From:` — what the user sees
- `Return-Path:` — where bounces go (the real envelope sender)
- `Reply-To:` — where a reply actually goes

Legitimate mail: these align to the **same organizational domain**.
Phishing: they often **differ** (e.g. From a brand, Reply-To a random mailbox).

## Step 3 — The `Received` chain

Read it **bottom to top** (oldest hop first). Note the **originating IP** and
whether the sending infrastructure matches the claimed brand. Check the IP in
**AbuseIPDB**.

## Step 4 — Content & intent

Look for the classic phishing levers:
- **Urgency / fear** ("account suspended", "verify within 24 hours")
- **Authority** (pretends to be a bank, IT, a known brand)
- **A call to action** — a link or an attachment

## Step 5 — URLs and attachments

- **Defang** every URL first: `https://` → `hxxps://`, `.` → `[.]`
- Check the real destination domain — is it a **lookalike** (`paypa1`, extra words, odd TLD)?
- Submit to **VirusTotal** and **URLScan.io** — never click from a normal browser.
- Attachments: check the **real** extension (e.g. `invoice.pdf.html` is HTML, not PDF).

## Step 6 — Verdict, IOCs, and report

- Decide: **Benign**, **Spam**, or **Phishing/Malicious**.
- Extract IOCs (sender, IP, domains, URLs, hashes) into `iocs/`.
- Write the incident report (`report/`) with impact and remediation.

## Reference mapping

| Observation | MITRE ATT&CK |
|-------------|--------------|
| Phishing email with malicious link | **T1566.002** – Phishing: Spearphishing Link |
| Credential-harvesting landing page | **T1598** – Phishing for Information |
| Spoofed trusted sender | **T1656** – Impersonation |
