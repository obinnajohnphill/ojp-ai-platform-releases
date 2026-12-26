# OJP AI Platform Releases

Public distribution repository for OJP Applications Ltd desktop releases.

## Latest release: OJP AI Platform 1.1.0 (26 December 2026)

OJP AI Platform 1.1.0 implements the OJP Sovereign AI Ecosystem: **Powered by
OJP Model. OJP Models by default. External models by choice.** OJP Auto is the
default selection, the signed OJP Model registry (2026.12.26.1) is verified and
refreshable, and automatic routing/fallback uses only verified local OJP
Model-family deployments. Optional external providers require explicit
deployment opt-in and per-request selection; they are never auto-selected or
used as fallback. macOS arm64 is Developer ID signed, notarized and stapled;
Linux AppImage/deb are OpenPGP signed; Windows x64 NSIS is unsigned
(founder-approved). See the v1.1.0 GitHub release assets, BUILD-INFO.txt,
SHA256SUMS.txt, SHA256SUMS-linux.txt(.asc) and sbom.cdx.json.

# OJP AI Platform — official releases

Public installation packages and licence information for **OJP AI Platform**, a
proprietary, private, evidence-grounded knowledge platform from
[OJP Applications Ltd](https://ojpapps.com).

- **Product page:** https://ojpapps.com/ojp-ai-platform
- **Latest release:** https://github.com/obinnajohnphill/ojp-ai-platform-releases/releases
- **Support:** hello@ojpapps.com
- **Security reports:** see [SECURITY.md](SECURITY.md)

This repository contains **only compiled installation packages, release notes,
checksums, public documentation and required third-party notices**. It does not
contain OJP source code. OJP AI Platform is not open-source software. See
[EULA.txt](EULA.txt).

## Download and verify

Download the package for your platform from the latest GitHub Release. Every
release includes `SHA256SUMS`; verify it before installing:

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS
```

Windows users can compare the SHA-256 value in `BUILD-INFO.txt` with
`Get-FileHash <installer>.exe -Algorithm SHA256`.

## Supported packages

| Platform | Package | Status |
| --- | --- | --- |
| macOS 12+ Apple Silicon | `.dmg` and `.zip` | Developer ID signed and notarized by Apple |
| Windows 10/11 x64 | NSIS `.exe` | Unsigned; SmartScreen may warn |
| Linux x86_64 | `.AppImage` and `.deb` | Unsigned |

The desktop app bundles its own local backend and starts a loopback-only
service. Python, Node.js and a repository checkout are not required. See
[docs/INSTALL.md](docs/INSTALL.md).

## Runtime requirements

- macOS 12+, Windows 10/11 or a modern x86_64 Linux distribution.
- Ollama / OJP AI Engine and the approved OJP AI model for answer generation.
- Poppler for PDF extraction and Tesseract for OCR (optional; install through
  your operating system or deployment).
- A local or private OJP AI Engine endpoint. The 1.0.0 release is strict-local and
  does not enable external AI providers or cloud fallback.

## Licensing and subscriptions

OJP AI Platform is licensed, not sold. Professional and Team subscriptions can
be purchased self-serve through the OJP account checkout at
https://ojpapps.com/account/. Business and Enterprise plans require a written
OJP agreement. Subscriptions renew automatically through Stripe until cancelled.
The 1.0.0 desktop app includes licence activation under Settings → Licence and
first-run entitlement enforcement for new installations. Existing 0.9.1
profiles keep their previous enforcement setting. Do not enter payment details
into an unverified page. See [EULA.txt](EULA.txt) and
[docs/LICENSING.md](docs/LICENSING.md).

Your subscription does not override tenant isolation, role-based access,
document ACLs or ethical walls. OJP subscription fees do not include
third-party AI inference charges.

## Security and limitations

- The macOS app and DMG are Developer ID signed, notarized by Apple and
  stapled. Every nested executable and library is signed with the hardened
  runtime and a secure timestamp.
- The Windows and Linux packages are **unsigned** unless a release note
  explicitly says otherwise.
- No SRA approval, ISO 27001 certification, penetration-test certification or
  GDPR certification is claimed.
- Matter and ethical-wall features are disabled by default and require a
  documented security review and independent penetration testing before live
  confidential legal work.
- No telemetry is included in the desktop release.

## Third-party notices

See [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). Required third-party
licences are also included in the application packages.
