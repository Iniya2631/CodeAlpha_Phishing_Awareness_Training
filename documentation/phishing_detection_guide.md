# Phishing Detection Guide

## 1. Email Sender Analysis
- Verify the complete sender email address.
- Check for lookalike domains and spelling variations.
- Inspect the Reply-To address for mismatches.
- Be cautious of unexpected messages from trusted brands.

## 2. URL Analysis
- Hover over links before clicking.
- Check for misspelled or suspicious domains.
- Identify URL shorteners and misleading subdomains.
- Avoid entering credentials on unverified websites.

## 3. Email Header Analysis
Review:
- From
- Reply-To
- Return-Path
- Received
- Authentication-Results

## 4. Email Authentication

### SPF
Sender Policy Framework checks whether a sending server is authorized to send email for a domain.

### DKIM
DomainKeys Identified Mail uses cryptographic signatures to verify message integrity and domain association.

### DMARC
Domain-based Message Authentication, Reporting and Conformance defines how receiving systems handle messages that fail SPF and DKIM alignment checks.

## 5. Security Tools

| Tool | Purpose |
|---|---|
| VirusTotal | Checks URLs, files and indicators against security engines |
| URLScan.io | Analyzes website behavior and page resources |
| Microsoft Defender SmartScreen | Helps identify malicious websites and downloads |
| SIEM | Correlates security events and supports investigation |
| Email Security Gateway | Filters suspicious and malicious emails |

## 6. Safe Investigation Workflow
1. Do not click suspicious links or open attachments.
2. Preserve the original email and headers.
3. Extract suspicious URLs and domains safely.
4. Analyze indicators using approved security tools.
5. Correlate findings with available security logs.
6. Report findings to the security team.

## Important
Never upload confidential emails, internal documents or sensitive attachments to public scanning services without organizational approval.
