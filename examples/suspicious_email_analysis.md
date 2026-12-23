# Suspicious Email Analysis

## Scenario
A fictional employee receives an email claiming that their corporate account will be suspended unless they verify their credentials immediately.

## Sample Suspicious Email

**From:** security-alert@micros0ft-example.com  
**Subject:** URGENT: Account Suspension Warning

Dear User,

Your corporate account will be disabled within 24 hours.

Verify your account immediately using the link below:

https://example.invalid/verify-account

Failure to complete verification may result in account suspension.

## Indicators of Compromise

| Indicator | Observation | Risk |
|---|---|---|
| Sender domain | Lookalike domain | High |
| Urgency | Threat of account suspension | High |
| URL | Unverified destination | High |
| Credential request | Requests account verification | High |
| Generic greeting | No employee identification | Medium |

## Analysis

1. The sender domain uses a character substitution to imitate a trusted brand.
2. The message creates urgency to influence the recipient.
3. The destination URL is not an independently verified corporate domain.
4. The request may lead to credential theft.

## Recommended Actions

- Do not click the link.
- Do not enter credentials.
- Preserve the original email and headers.
- Report the email to the security team.
- Analyze the URL using approved security tools.
- Block confirmed malicious indicators.

## Final Assessment

**Classification:** Suspected Phishing

**Potential Impact:** Credential theft and unauthorized account access.

**Recommended Response:** Report, investigate, contain and monitor.

## Disclaimer
This is a fictional educational example. The domain uses the reserved `.invalid` extension and is not intended for real-world interaction.
