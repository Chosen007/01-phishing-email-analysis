
# Phishing Email Analysis Report: DETRAN Impersonation Campaign

**Report ID:** INC-2026-EMAIL-1000  
**Sample Analyzed:** `sample-1000.eml`  
**Verdict:** CONFIRMED PHISHING (High Confidence)  
**Analyst:** Adje-Boadi Emmanuel
**Environment:** Isolated Linux (Kali) Lab  

---

## 1. Executive Summary

A suspicious email sample (`sample-1000.eml`) impersonating Brazil's DETRAN (Department of Traffic) was analyzed using static email forensics. The email uses authority impersonation, urgency, fear, and a malicious URL to harvest credentials. 

Authentication failed completely (`spf=none`, `dkim=none`, `dmarc=none`), the sender domain is fabricated with no valid TLD, the sending IP belongs to a cloud VPS provider (Vultr), and the payload URL hides a Google Cloud Run application behind a spoofed `hotmail.com` username string. No MIME attachments were present; the attack vector is credential harvesting via embedded URL.

---

## 2. Sample Information

| Field | Value |
|---|---|
| Filename | `sample-1000.eml` |
| File Type | RFC 822 mail, ASCII text, CRLF line terminators |
| Date Header | 21 Sep 2026 06:43:52 +0000 |
| From | `Detran - Aviso Urgente <detran@sistemadeinfracao373552>` |
| Return-Path | `detran@sistemadeinfracao373552` |
| Subject | Comunicado Urgente: Infração não contestada vinculada à sua CNH. Processo: 808210547 |
| Message-ID | `<1789973032.3095438.929110@sistemadeinfracao373552>` |
| MIME Structure | `multipart/alternative` (text/plain + text/html) |

---

## 3. Header Analysis

### 3.1 Authentication Results
```text
Authentication-Results: spf=none (sender IP is 45.32.75.31)
 smtp.mailfrom=sistemadeinfracao373552;
 dkim=none (message not signed) header.d=none;
 dmarc=none action=none header.from=sistemadeinfracao373552;
```

- **SPF:** `none` — Domain does not designate any permitted sender hosts.
- **DKIM:** `none` — Message is not cryptographically signed.
- **DMARC:** `none` — No policy published for handling unauthenticated mail.

### 3.2 Received Chain Anomaly
```text
Received: from [127.0.1.1] (45.32.75.31) by
 MI3PEPF0000849C.mail.protection.outlook.com
```
The originating host claimed `[127.0.1.1]` (localhost) while the actual connecting IP was `45.32.75.31`. This mismatch indicates header manipulation or an attacker-controlled relay.

### 3.3 Domain and Identity Spoofing
- Display name: `Detran - Aviso Urgente` (impersonates Brazilian traffic authority).
- Actual domain: `sistemadeinfracao373552` — contains no valid TLD (not `.gov.br`, `.com.br`, etc.).
- WHOIS returned no creation record, confirming the domain is fabricated or unregistered.

---

## 4. Red Flag Matrix

| # | Red Flag | Severity | Category |
|---|---|---|---|
| 1 | SPF result is `none` | High | Authentication |
| 2 | DKIM result is `none` | High | Authentication |
| 3 | DMARC result is `none` | High | Authentication |
| 4 | Malformed sender domain (no TLD) | High | Domain |
| 5 | Government impersonation (DETRAN) | High | Social Engineering |
| 6 | Urgency and 48-hour deadline | High | Social Engineering |
| 7 | Sender IP is Vultr VPS (`45.32.75.31`) | High | Infrastructure |
| 8 | Received from localhost `127.0.1.1` | High | Header Manipulation |
| 9 | URL uses `@` trick and Cloud Run host | High | URL Obfuscation |
| 10 | No MIME attachment (credential phishing) | Medium | Attack Vector |

---

## 5. Body Analysis and Social Engineering

Keyword frequency in the body:

| Keyword | Count | Context |
|---|---|---|
| Suspensão / suspens | 10 | Driver's license suspension threats |
| Urgente | 2 | From display name and Subject |
| Prazo | 2 | 48-hour deadline (24/09/2026) |
| Block | 1 | Vehicle block threat |

Tactics identified:
- **Authority:** DETRAN branding, fake CNPJ, colored `gov.br` logo styling.
- **Urgency:** `PRAZO PARA REGULARIZAÇÃO: 24/09/2026`.
- **Fear:** `Suspensão imediata da CNH por até 12 meses`.
- **Financial threat:** Additional fines and vehicle seizure threats.

---

## 6. URL and Obfuscation Analysis

Extracted URL (defanged):
```text
hxxps://www[.]hotmail[.]com-pt-br784044166contapremium@dete1-489991573399[.]southamerica-east1[.]run[.]app
```

- The portion before `@` (`www.hotmail.com-pt-br...`) is treated by browsers as a username, not the host.
- The actual destination is `dete1-489991573399.southamerica-east1.run.app`, a Google Cloud Run application controlled by the attacker.
- The HTML body was Quoted-Printable encoded; decoded via CyberChef, confirming the same target URL.

---

## 7. Attachment Analysis

- Command: `munpack sample-1000.eml`
- Result: `Did not find anything to unpack`
- Diagnosis: The email is `multipart/alternative` containing only `text/plain` and `text/html`. There is no MIME attachment. The attack relies on user interaction with the embedded URL.

---

## 8. IOC Summary

| Type | Value | Notes |
|---|---|---|
| Sender IP | `45.32.75.31` | Vultr Holdings Corporation VPS |
| Sender Domain | `sistemadeinfracao373552` | No valid TLD, fabricated |
| Malicious URL | `hxxps://www[.]hotmail[.]com-pt-br...@dete1-489991573399[.]southamerica-east1[.]run[.]app` | Cloud Run phishing page |
| Message-ID | `<1789973032.3095438.929110@sistemadeinfracao373552>` | Fake domain |
| Sender Address | `detran@sistemadeinfracao373552` | DETRAN impersonation |

---

## 9. MITRE ATT&CK Mapping

| Tactic | Technique | ID |
|---|---|---|
| Initial Access | Spearphishing Link | T1566.002 |
| Resource Development | Acquire Infrastructure: Domains | T1583.001 |
| Resource Development | Acquire Infrastructure: Virtual Private Server | T1583.003 |
| Defense Evasion | Obfuscated Files or Information | T1027 |

---

## 10. Recommended Actions

1. Block sender IP `45.32.75.31` at email gateway and perimeter firewall.
2. Block sender domain `sistemadeinfracao373552` at DNS/proxy level.
3. Block the Cloud Run URL `dete1-489991573399.southamerica-east1.run.app` at web proxy.
4. Report the Vultr IP to `abuse@vultr.com`.
5. Quarantine any matching emails from user inboxes.
6. Notify recipients and advise password resets if the link was clicked.
7. Add SIEM detection for `spf=none` combined with non-`.gov.br` sender domains and Portuguese urgency keywords.

---

## 11. Tools Used

- `file`, `sed`, `grep`, `awk` for parsing and extraction
- `whois` for domain and IP attribution
- `munpack` for attachment verification
- CyberChef for Quoted-Printable/Base64/URL decoding and defanging
- VirusTotal and URLScan.io for enrichment (hash/URL based)

---

## 12. Conclusion

The combination of absent email authentication, a malformed sender domain, cloud VPS infrastructure, government impersonation, and a disguised Cloud Run URL provides high confidence that `sample-1000.eml` is malicious. No attachment is present; the vector is credential harvesting. Detection and blocking should focus on the sender IP, domain, and destination URL listed in the IOC table.
