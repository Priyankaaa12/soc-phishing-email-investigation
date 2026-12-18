# SOC Phishing Email Header & IOC Investigation (Blue Team Labs Online)

## Overview
A hands-on Tier-1 SOC defensive investigation (**Phishing Analysis 2** on Blue Team Labs Online) analyzing raw SMTP headers, Base64-encoded HTML payloads, Microsoft SafeLinks URL unwrapping, and Indicators of Compromise (IOCs) from a simulated credential-harvesting campaign.

## Tools & Techniques Used
- **Analysis Tools:** Text Editor, Base64 Decoder, URL2PNG
- **Core SOC Skills:** SMTP Header Triage, Sender Spoofing Detection, SafeLinks URL Unwrapping, Defanged IOC Extraction

---

## Investigation Findings & Extracted IOCs

### 1. Email Metadata & Spoofing Triage
- **Impersonated Brand:** Amazon
- **Subject Line:** `Your Account has been locked`
- **Spoofed Sending Address:** `amazon@zyevantoby[.]cn`

- **Target Recipient:** `saintington73@outlook[.]com`
- **Date & Timestamp:** `Wed, 14 Jul 2021 01:40:32 +0900`
- **Finding:** Although the email impersonated Amazon, the sender domain (`zyevantoby[.]cn`) confirmed external domain spoofing.

### 2. Payload Decoding & URL Analysis
- **Body Encoding:** Identified **`base64`** (`Content-Transfer-Encoding: base64`) used to obfuscate the HTML email body from basic spam keyword filters.
- **SafeLinks Unwrapping & Malicious URL:** Unwrapped the Microsoft Outlook SafeLinks wrapper (`lmen01.safelinks.protection.outlook[.]com`) to reveal the underlying phishing domain **`amazon.zzyuchengzhika[.]cn`**, which appended the victim's email parameter (`?mailto=saintington73@outlook[.]com`) to pre-populate a credential-harvesting form.
- **Safe Sandboxing:** Inspected the target URL via **URL2PNG**, confirming the infrastructure was taken offline (`"This web page could not be loaded"`).
- **Embedded Artifacts:** Separated the external logo asset (`images.squarespace-cdn[.]com`) from stray attacker template artifacts (embedded Facebook profile reference).

---

## Containment & Remediation Recommendations
1. **Block Malicious IOCs:** Block sender domain `zyevantoby[.]cn` and phishing domain `amazon.zzyuchengzhika[.]cn` across the Secure Email Gateway (SEG) and DNS/Web Proxy.
2. **Purge Delivered Emails:** Search enterprise mail logs for the subject line and sender domain to quarantine matching messages from user inboxes.
3. **Authentication Hardening:** Enforce strict `DMARC` (`p=reject`), `SPF`, and `DKIM` policies to block unauthorized brand spoofing.

---

## Lab Completion Verification
<img width="638" height="436" alt="blue team" src="https://github.com/user-attachments/assets/b0b5bb3d-1a00-45ef-a512-23fb556eb701" />

