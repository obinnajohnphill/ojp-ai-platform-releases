# Signing status — 0.9.1 public beta

| Platform | Signature | Notarization / reputation |
| --- | --- | --- |
| macOS arm64 | Developer ID Application: Obinna Johnphill (PXB5V7FW3K) | Not notarized or stapled |
| Windows x64 | Unsigned | SmartScreen reputation not established |
| Linux | Unsigned | Normal for AppImage/deb beta builds |

The macOS app and DMG are signed; `codesign --verify --deep --strict` passes.
Notarization requires Apple notary credentials that were not available in the
build environment. Do not describe the macOS build as notarized.

Windows code signing requires an authorised OJP code-signing certificate and a
Windows signing environment. Linux packages can be signed with an OJP
distribution key when one is available.

Checksums and the exact build status are recorded in `BUILD-INFO.txt` on each
release. Signing keys and credentials are never stored in this repository.
