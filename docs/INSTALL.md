# Installing OJP AI Platform 0.9.1

## macOS (Apple Silicon)

1. Download `OJP-AI-Platform-0.9.1-arm64.dmg`.
2. Open the DMG and drag **OJP AI Platform** to Applications.
3. Launch it. Because the beta is Developer ID signed but not notarized,
   Gatekeeper may require right-click → Open the first time.
4. The app starts its own loopback-only service and opens the workspace.
5. Install Ollama/OJP AI Engine and the approved model for answer generation.

Data is stored in `~/Library/Application Support/OJP AI Platform`. The local API
key is generated on first run with owner-only permissions. Removing the app does
not remove the data directory.

## Windows x64

1. Download `OJP-AI-Platform-Setup-0.9.1-x64.exe`.
2. Run the installer. The beta installer is unsigned, so Windows SmartScreen may
   display a warning. Verify the SHA-256 checksum before choosing to continue.
3. Launch OJP AI Platform from the Start menu.
4. Install Ollama/OJP AI Engine and the approved model.

## Linux x86_64

### AppImage

```bash
chmod +x OJP-AI-Platform-0.9.1-x86_64.AppImage
./OJP-AI-Platform-0.9.1-x86_64.AppImage
```

### Debian/Ubuntu

```bash
sudo apt install ./OJP-AI-Platform-0.9.1-amd64.deb
ojp-ai-platform-desktop
```

The Linux packages are unsigned. Install Ollama/OJP AI Engine separately and
ensure it listens only on a private interface.

## Verify the download

```bash
shasum -a 256 -c SHA256SUMS
```

The release also publishes `BUILD-INFO.txt` with the exact signing status,
checksums and known limitations.

## Local AI engine

The desktop app does not bundle a multi-gigabyte model. Install Ollama, obtain
the approved OJP AI model, and keep the engine on loopback or a private network.
Poppler is used for PDF extraction; Tesseract is optional for OCR.
