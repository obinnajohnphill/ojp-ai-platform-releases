# Verifying an OJP AI Platform release

1. Download the asset and `SHA256SUMS` from the same GitHub Release.
2. Run `shasum -a 256 -c SHA256SUMS` (macOS/Linux) or compare `Get-FileHash` on
   Windows.
3. Read `BUILD-INFO.txt` for the exact signing/notarization status. A signed
   package is not necessarily notarized.
4. Verify the macOS app signature:

```bash
codesign --verify --deep --strict "OJP AI Platform.app"
codesign -dv --verbose=2 "OJP AI Platform.app"
spctl -a -vvv -t install "OJP AI Platform.app"
```

`spctl` will reject an unnotarized Developer ID build with
`source=Unnotarized Developer ID`; this is expected for the current beta.

5. Never disable Gatekeeper or SmartScreen globally. Use the per-app Open
   control only after verifying the checksum and source.
