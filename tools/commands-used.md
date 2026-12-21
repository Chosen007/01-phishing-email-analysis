# Commands Used — Email Analysis

## File Validation
file sample-1000.eml

## Header Extraction
sed -n '1,/^$/p' sample-1000.eml
grep -Ei "^(From|Reply-To|Return-Path|Received|Message-ID|Authentication-Results):" sample-1000.eml
grep -i "authentication-results" sample-1000.eml

## IOC Extraction
grep -Eo 'https?://[^"]+' sample-1000.eml | sort -u
grep -Eo '([0-9]{1,3}\.){3}[0-9]{1,3}' sample-1000.eml | sort -u
grep -Eo '[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-z]{2,}' sample-1000.eml | sort -u

## Body Analysis
awk '/Content-Type: text\/plain/,/^--/' sample-1000.eml | head -80
grep -inE "urgent|suspens|prazo|bloque|multa|regulariz" sample-1000.eml

## Attachment Analysis
sudo apt install mpack -y
munpack sample-1000.eml

## WHOIS Pivot
whois 45.32.75.31 | grep -iE "orgname|netname|country"
