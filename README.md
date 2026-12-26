# OJP AI Platform Releases

Public distribution repository for OJP Applications Ltd desktop releases.

## Latest release: OJP AI Platform 1.2.0 (26 December 2026)

OJP AI Platform 1.2.0 adds OJP Vision 0.1.0 routing, optional OJP Reranker
0.1.0 and signed registry `2026.12.26.2`: **Powered by OJP Model. OJP Models by
default. External models by choice.** OJP Auto is the default selection and
routes only to verified local OJP Model-family deployments; optional external
providers require explicit deployment opt-in and per-request selection and are
never auto-selected or used as fallback. OJP Vision is verified on macOS arm64;
remote image URLs are rejected and unavailable vision fails safely. The
optional OJP Reranker requires explicit configuration; deterministic hybrid
retrieval remains default after a measured evaluation showed it was faster and
more accurate. macOS arm64 is Developer ID signed, notarized and stapled;
Linux AppImage/deb are OpenPGP signed and verified; Windows x64 NSIS is unsigned
(founder-approved), rebuilt with unified NSIS 1.2.1 to fix the 1.1.0 installer
crash and **validated natively on Windows**.

Native Windows validation (run
<https://github.com/obinnajohnphill/ojp-work-releases/actions/runs/52023589773>,
Windows Server 2025 build 26100): upgrade 1.0.7 → 1.2.0 preserved database and
config; version `1.2.0.0`; bundled backend selftest 1.2.0; `/health` `1.2.0`
`STRICT_LOCAL`; registry `2026.12.26.2`; `/admin/ai/config` `ojp-auto`,
external providers disabled, vision capability available and approved, default
reranker `ojp-embedding-lexical-v1`; embedded Python 3.12.7; Defender custom
scan 0 threats (runner antivirus enabled, real-time protection disabled by the
hosted runner); uninstall exit 0.

- Live signed registry: SHA-256 `b6e59df591516f6c892ff7d1fb8a4d9017305219369cb60b27b9c3abd2359039`, `.sig` verified.
- Live `OJP-AI-Platform-1.2.0-arm64.dmg` fetched and SHA-256 matched `9505374c4b6819711d5d278cc79cc88206d9b534f6e5a22615a05620c19f7fb1` (203,121,234 bytes).
- No automatic updater in 1.2.0; upgrades are manual and preserve database/config.
- Limits: no OJP-managed hosted inference; no image-input UI in the desktop renderer; OJP Vision verified macOS arm64 only; mobile apps do not yet embed an on-device runtime.

See the v1.2.0 GitHub release assets, BUILD-INFO.txt, SHA256SUMS.txt,
SHA256SUMS-linux.txt(.asc) and sbom.cdx.json.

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
| Linux x86_64 | `.AppImage` and `.deb` | OpenPGP signed and verified (key fingerprint ECD39471972E02C97FA953C9795F4FCD02840395) |

The desktop app bundles its own local backend and starts a loopback-only
service. Python, Node.js and a repository checkout are not required. See
[docs/INSTALL.md](docs/INSTALL.md).

## Runtime requirements

- macOS 12+, Windows 10/11 or a modern x86_64 Linux distribution.
- Ollama / OJP AI Engine and the approved OJP AI model for answer generation.
- Poppler for PDF extraction and Tesseract for OCR (optional; install through
  your operating system or deployment).
- A local or private OJP AI Engine endpoint. The 1.2.0 release defaults to `STRICT_LOCAL` and OJP Auto;
  external providers are disabled unless a deployment explicitly opts in with
  `AI_ALLOW_EXTERNAL_PROVIDERS=1` and selects them per request.

## Licensing and subscriptions

OJP AI Platform is licensed, not sold. Professional and Team subscriptions can
be purchased self-serve through the OJP account checkout at
https://ojpapps.com/account/. Business and Enterprise plans require a written
OJP agreement. Subscriptions renew automatically through Stripe until cancelled.
The 1.2.0 desktop app includes licence activation under Settings → Licence and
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
- Windows x64 packages are unsigned under founder-approved policy (SmartScreen
  may warn). Linux packages are OpenPGP signed with key fingerprint
  `ECD39471972E02C97FA953C9795F4FCD02840395`; verify `.asc` signatures and
  `SHA256SUMS-linux.txt`.
- No SRA approval, ISO 27001 certification, penetration-test certification or
  GDPR certification is claimed.
- Matter and ethical-wall features are disabled by default and require a
  documented security review and independent penetration testing before live
  confidential legal work.
- No telemetry is included in the desktop release.

## Third-party notices

See [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). Required third-party
licences are also included in the application packages.
