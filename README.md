# Phishing Email Analysis: DETRAN Impersonation Campaign

## Overview
Analyzed a real-world phishing email (`sample-1000.eml`) impersonating Brazil's DETRAN traffic authority. The email uses government impersonation, urgency, and a malicious URL to harvest credentials.

## Verdict
CONFIRMED PHISHING — 10 independent red flags across authentication, domain reputation, social engineering, and infrastructure.

## Skills Demonstrated
- Email header forensics (SPF, DKIM, DMARC)
- IOC extraction and enrichment
- WHOIS pivoting (domain to IP)
- CyberChef decoding (Base64 and URL encoding)
- MITRE ATT&CK mapping
- Incident reporting

## Deliverables
- [Full Report](reports/phishing-analysis-report.md)
- [Header Analysis](analysis/header-analysis.md)
- [Body Analysis](analysis/body-analysis.md)
- [IOC Extraction](analysis/ioc-extraction.md)
- [Attachment Analysis](analysis/attachment-analysis.md)
- [IOC List](iocs/iocs.csv)
- [Commands Used](tools/commands-used.md)

## Tools Used
grep, sed, awk, whois, munpack, CyberChef, VirusTotal, URLScan.io

## MITRE ATT&CK Mapping
- T1566.002 Spearphishing Link
- T1583.001 Acquire Infrastructure: Domains
- T1583.003 Acquire Infrastructure: Virtual Private Server
- T1027 Obfuscated Files or Information

## Screenshots
screenshots/01-email-body.png
screenshots/02-header-extract.png
screenshots/3.png
screenshots/4.png
screenshots/5.png
screenshots/6.png
screenshots/7.png
screenshots/8.png
screenshots/9.png
screenshots/10.png
screenshots/11.png
screenshots/12.png
screenshots/14.png
