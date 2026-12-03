# Security policy — OJP AI Platform

OJP Applications Ltd takes security reports seriously. Please do not open a
public GitHub issue containing exploit details, customer data, credentials or
confidential documents.

## Reporting a vulnerability

Email **security@ojpapps.com** with:

- the affected version and platform;
- a clear description and reproduction steps;
- impact and any suggested mitigation;
- whether you wish to be credited.

If security@ is unavailable, use **hello@ojpapps.com** with the subject
`OJP AI Platform security report`. We will acknowledge reports as soon as
practicable and coordinate disclosure.

## Scope

This policy covers the OJP AI Platform desktop packages, the self-hosted
deployment materials and the OJP licensing service. It does not authorise
testing against customer deployments, OJP infrastructure, Stripe or third-party
services without written permission.

## Security model and limitations

- Desktop inference is strict-local; no external AI provider or cloud fallback
  is enabled in 0.9.1.
- Matter/ethical-wall features are disabled by default. Live confidential legal
  matter processing requires a documented security review and independent
  penetration testing.
- The macOS beta is signed but not notarized. Windows and Linux beta packages
  are unsigned.
- No SRA approval, ISO 27001 certification, penetration-test certification or
  GDPR certification is claimed.
- Packaging and code signing reduce tampering risk but do not make software
  impossible to inspect or reverse engineer.

## Credentials

Never include live Stripe keys, licence signing keys, API keys, customer
documents or personal data in a report. OJP will provide a secure transfer
method if sensitive material is required.
