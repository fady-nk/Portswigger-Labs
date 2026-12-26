# DOM XSS via an alternative prototype pollution vector

- **Category:** Prototype Pollution
- **Vulnerability:** Client-side prototype pollution leading to DOM XSS
- **Source PDF page:** 2
- **Status:** Documented from supplied PDF; independently unverified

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
The notes identify a prototype-pollution source, an eval() sink in searchLoggerAlternative.js, and a manager.sequence property. The source records a payload variant that solved the lab; reproduce only in your own active PortSwigger instance.

## Reproduction procedure
The supplied PDF contains a high-level procedure. Re-run the official lab from a fresh instance and expand this section with your own exact, reproducible steps. These notes are a transcription summary, not an independently validated procedure.

1. Launch the assigned lab instance and record its URL privately.
2. Capture the relevant baseline request and response.
3. Follow the lab-specific methodology using only that lab instance.
4. Record the observed behavior and the condition demonstrating the vulnerability.
5. Reset the lab and confirm the result is reproducible.

## Evidence
- [ ] Baseline request/response captured.
- [ ] Validation or exploit request captured.
- [ ] Successful result captured.
- [ ] Screenshots redacted and committed under `screenshots/Prototype-Pollution/`.
- **Original PDF reference:** page 2.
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
