# Reflected XSS with Iframe

- **Category:** Cross Site Scripting
- **Vulnerability:** Reflected XSS — iframe-assisted delivery
- **Source PDF page:** 9
- **Status:** Partial conceptual notes only

## Objective
Understand and safely reproduce the vulnerability in the assigned PortSwigger Web Security Academy lab.

## Scope
Only the dedicated PortSwigger Academy lab instance assigned to the learner. Do not use these techniques against unrelated systems.

## Prerequisites
- Active PortSwigger Web Security Academy lab instance.
- Burp Suite where interception, Repeater, or Intruder is relevant.
- Browser developer tools where relevant.
- Evidence directory; redact credentials, cookies, JWTs, personal data, and active lab identifiers before publication.

## Source notes / methodology
The PDF gives a high-level explanation of reflected input rendered in an iframe, but no complete lab-specific reproduction steps or verified result.

## Reproduction procedure
**Not complete in the supplied source.** Reproduce the official lab and record the exact observed request, payload, response, and success condition here. Do not infer missing steps.

1. Launch the assigned lab instance and record its URL privately.
2. Capture the relevant baseline request and response.
3. Follow the lab-specific methodology using only that lab instance.
4. Record the observed behavior and the condition demonstrating the vulnerability.
5. Reset the lab and confirm the result is reproducible.

## Evidence
- [ ] Baseline request/response captured.
- [ ] Validation or exploit request captured.
- [ ] Successful result captured.
- [ ] Screenshots redacted and committed under `screenshots/Cross-Site-Scripting/`.
- **Original PDF reference:** page 9.
- **Evidence status:** PDF page reference only; original screenshot file has not yet been copied into this repository.

## Impact and severity
Assess impact only after reproducing the behavior. Consider confidentiality, integrity, availability, required privileges, user interaction, and exploitability. Do not assign a definitive CVSS score without sufficient evidence.

## Remediation
Tailor remediation to the confirmed root cause. Relevant defensive controls may include parameterized SQL, context-aware output encoding, safe DOM APIs, robust server-side validation, strict JWT signature/algorithm validation, secure session design, and preventing secrets from entering version control.

## Verification record
- Reproduced by: Not recorded
- Date: Not recorded
- Environment: Not recorded
- Result: Not independently verified

## Reference
[PortSwigger Web Security Academy](https://portswigger.net/web-security)
