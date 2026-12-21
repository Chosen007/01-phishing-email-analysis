# Header Analysis — sample-1000.eml

## Authentication Results
Authentication-Results: spf=none (sender IP is 45.32.75.31)
smtp.mailfrom=sistemadeinfracao373552;
dkim=none (message not signed) header.d=none;
dmarc=none action=none header.from=sistemadeinfracao373552;

## Findings
- SPF none: domain does not authorize any sender.
- DKIM none: message not signed.
- DMARC none: no policy published.

## Received Chain
Received: from [127.0.1.1] (45.32.75.31) by MI3PEPF0000849C.mail.protection.outlook.com

## Sender Identity
From: Detran - Aviso Urgente <detran@sistemadeinfracao373552>
Return-Path: detran@sistemadeinfracao373552
Message-ID: <1789973032.3095438.929110@sistemadeinfracao373552>
