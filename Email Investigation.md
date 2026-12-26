# The Planet's Prestige — Email Investigation

## Findings

1. **Email service used by the malicious actor:** `mk.cz`
   - Identified as the fake mailer web service used to send the email.

2. **Reply-To email address:** Address under the `pastor.com` domain
   - The `Reply-To` header did not match the spoofed `From` domain `microapple.com`.
   - The exact local-part should be verified against the original `.eml` file.

3. **Filetype of the received attachment:** ZIP archive
   - The attachment appeared as `puzzle to ca.pdf`.
   - File-signature analysis identified the ZIP magic bytes `50 4B 03 04`.

4. **Name of the malicious actor:** **Pasto Nea**
   - Identified from the `Author` metadata field using ExifTool.

5. **Location of the attacker in this universe:** **The Martian Colony**
   - Identified by decoding Base64 text hidden using white formatting on Sheet 3 of `money.xlsx`.

6. **Probable C&C domain:** `pure.com`
   - This was identified as the answer during the lab walkthrough.
   - Earlier email-header analysis referenced `pastor.com` in the `Reply-To` field, so the exact C&C domain should be verified against the original `.eml` artifact.

---

## Investigation Summary

A suspicious email targeting an Army Major was analysed as part of the **Blue Team Labs Online — The Planet's Prestige** phishing investigation.

The email impersonated `billjobs@microapple.com` and contained several suspicious indicators, including a mismatch between the `From` and `Reply-To` addresses, failed SPF validation, Base64-encoded content, and an attachment masquerading as a PDF document.

File-signature analysis confirmed that the attachment was actually a ZIP archive. Further analysis of the extracted contents identified an Excel workbook containing hidden Base64-encoded text.

Metadata analysis using ExifTool identified **Pasto Nea** as the document author, while decoding the hidden spreadsheet content revealed **The Martian Colony** as the attacker's location within the fictional scenario.

The investigation combined email-header analysis, Base64 decoding, file-signature validation, spreadsheet inspection, and metadata analysis to determine the findings.

---

## Who, What, When, Where, Why, How

- **Who** — The target was an Army Major on Earth using `themajoronearth@gmail.com`. The malicious actor was identified as **Pasto Nea**, while the email impersonated `billjobs@microapple.com`.

- **What** — A spoofed phishing/extortion email containing Base64-encoded content and a disguised attachment was delivered to the target.

- **When** — The email `Date` header recorded the activity as **January 26, 2021 at 14:11:18 EST**. Email timestamps can potentially be manipulated, and the available evidence does not confirm whether the activity was ongoing.

- **Where** — The email was delivered to the target's mailbox. Within the fictional scenario, the attacker's location was identified as **The Martian Colony**.

- **Why** — The email was framed as a ransom demand relating to abducted citizens. Hidden content within `money.xlsx` also referenced the beginning of a war with the Candians.

- **How** — The malicious actor used several techniques to disguise or conceal the activity:
  - Fake mailer service: `mk.cz`
  - Failed SPF validation associated with `93.99.104.210`
  - `From` and `Reply-To` mismatch
  - Base64-encoded email content
  - File-extension masquerading
  - ZIP archive disguised as a PDF
  - Hidden files
  - White-on-white spreadsheet text
  - Base64-encoded spreadsheet content
  - Document metadata exposing the author's identity

---

## Tools Used

- Notepad++
- CyberChef
- Gary Kessler's File Signatures
- HxD
- SquareX
- ExifTool

---

## Investigation & Evidence

### 1. Email Header Analysis

The raw `.eml` file was reviewed to identify information relating to the sender, mail infrastructure, authentication results, and message routing.

The following suspicious indicators were identified:

- Sender: `billjobs@microapple.com`
- `Reply-To`: Address under the `pastor.com` domain
- Sending IP: `93.99.104.210`
- Mailer service: `mk.cz`
- SPF result: Failed

The mismatch between the apparent sender and `Reply-To` address increased the likelihood that the email was attempting to impersonate another identity.

<!-- Replace the image path below with your actual screenshot filename -->

![Email Header Analysis](images/email-header-analysis.png)

*Ref 1: Raw `.eml` headers showing the sender, Reply-To address, SPF result, and sending infrastructure.*

---

### 2. Email Content Decoding

The email body contained Base64-encoded content.

CyberChef was used to decode the content and recover the readable message for further analysis.

Base64 encoding itself is not inherently malicious. However, in this case it formed part of a wider pattern of obfuscation used throughout the email and its associated files.

![Base64 Email Decoding](images/email-base64-decoding.png)

*Ref 2: Base64-encoded email content decoded using CyberChef.*

---

### 3. Attachment File-Type Analysis

The email contained an attachment named:

`puzzle to ca.pdf`

Although the `.pdf` extension suggested that the file was a PDF document, inspection of the file header using HxD identified the following magic bytes:

`50 4B 03 04`

This file signature corresponds to a ZIP archive.

The attachment was therefore masquerading as a PDF while actually containing ZIP-formatted data.

![File Signature Analysis](images/file-signature-analysis.png)

*Ref 3: HxD showing ZIP magic bytes `50 4B 03 04` despite the attachment using a `.pdf` extension.*

---

### 4. Spreadsheet Analysis

The extracted archive contained an Excel workbook named:

`money.xlsx`

Inspection of the workbook identified hidden text on **Sheet 3**.

The text was formatted in white, making it difficult to identify against the spreadsheet background.

The hidden text contained Base64-encoded data. After decoding the value, the following location was identified:

`The Martian Colony`

![Hidden Spreadsheet Content](images/hidden-spreadsheet-content.png)

*Ref 4: Hidden white-on-white Base64 content identified within Sheet 3 of `money.xlsx`.*

![Decoded Attacker Location](images/decoded-attacker-location.png)

*Ref 5: CyberChef output decoding the hidden Base64 content to `The Martian Colony`.*

---

### 5. Metadata Analysis

ExifTool was used to inspect document metadata.

The following value was identified in the `Author` field:

`Pasto Nea`

This information was used to identify the malicious actor within the context of the investigation.

![ExifTool Metadata](images/exiftool-metadata.png)

*Ref 6: ExifTool output identifying `Pasto Nea` within the Author metadata field.*

---

### 6. Indicators Identified

| Indicator | Type | Context |
|---|---|---|
| `mk.cz` | Domain | Fake mailer service |
| `93.99.104.210` | IP Address | Sending infrastructure associated with failed SPF |
| `microapple.com` | Domain | Spoofed sender domain |
| `pastor.com` | Domain | Observed in the `Reply-To` header |
| `pure.com` | Domain | Probable C&C domain identified by the lab |
| `puzzle to ca.pdf` | Filename | ZIP archive masquerading as a PDF |
| `money.xlsx` | Filename | Spreadsheet containing hidden encoded content |
| `Pasto Nea` | Metadata | Author identity identified through ExifTool |

> **Note:** Indicators identified in lab environments should not automatically be treated as real-world malicious indicators or added to production blocklists.

---

### MITRE ATT&CK Mapping

| Technique | Name | Evidence |
|---|---|---|
| **T1566.001** | Phishing: Spearphishing Attachment | Disguised attachment delivered through email |
| **T1036.008** | Masquerading: Masquerade File Type | ZIP archive presented using a `.pdf` filename |
| **T1027** | Obfuscated Files or Information | Base64 encoding and hidden spreadsheet content |

---

## Recommendations

- Verify the exact `Reply-To` email address against the original `.eml` artifact.
- Verify whether `pure.com` or `pastor.com` is the correct domain associated with the probable C&C infrastructure.
- Enforce appropriate SPF, DKIM, and DMARC policies to reduce email spoofing.
- Monitor for inconsistencies between `From`, `Reply-To`, and `Return-Path` addresses.
- Validate attachments using file signatures or MIME information rather than relying solely on file extensions.
- Inspect compressed archives and their extracted contents before allowing delivery to users.
- Detect files where the extension does not match the underlying file format.
- Analyse suspicious attachments using an isolated VM or sandbox.
- Inspect Office documents for hidden content, encoded strings, macros, external links, and unusual metadata.
- Enrich suspicious IP addresses, domains, URLs, and hashes using threat intelligence sources.
- Search the email environment for other messages containing matching senders, infrastructure, filenames, or indicators.
- Remove or quarantine matching malicious emails where identified.
- Review email-security controls for opportunities to detect similar phishing and file-masquerading techniques.

---

> **Note:** This investigation was completed within a simulated lab environment. The indicators, identities, domains, IP addresses, and scenario details documented above relate to the training exercise and should not be treated as production threat intelligence without independent validation.
