# OJP AI Platform 1.2.0 — OJP Vision, optional OJP Reranker and registry 2026.12.26.2

Released 26 December 2026 by OJP Applications Ltd.

## Highlights

- **OJP Vision 0.1.0 integration:** `/vision/analyze` HTTP endpoint and OpenAI-compatible inline `data:image/...` chat content route through OJP Auto to the verified local `ojp-vision:0.1.0` model (OJP-distributed Qwen3-VL-2B-Instruct, Apache-2.0). Remote image URLs are rejected, images are capped at 8 MiB, and unavailable vision fails safely with no external fallback. Verified live against chart, UI, webpage and table images on macOS arm64.
- **Optional OJP Reranker 0.1.0:** explicit `OJP_RERANK_URL` + `OJP_RERANK_MODEL=ojp-reranker:0.1.0` enables the BAAI bge-reranker-v2-m3 Q4_K_M cross-encoder. Measured on 12 queries / 25 passages it was slower (0.629 s vs 0.036 s) and lower on Recall@3 (0.5625 vs 0.6458) and nDCG@5 (0.8391 vs 0.8754), so the deterministic hybrid strategy remains the default and fallback.
- **Signed registry 2026.12.26.2:** adds OJP Vision 0.1.0, OJP Reranker 0.1.0, experimental OJP Mobile 0.6B/1.7B distributions and Linux x86_64 native 30B IQ2_M CPU evidence. Capability roles never fall back to text-only models.
- **Corrected Windows NSIS installer:** built with electron-builder unified NSIS 1.2.1 toolset; the 1.1.0 macOS-cross-built NSIS installer crashed on native Windows (`0xC0000005`). Linux/macOS unchanged in signing requirements. Desktop passes `OJP_ALLOWED_MODELS` including `ojp-vision:0.1.0`.
- Existing evidence-grounded Q&A, citations, tenant isolation, permissions, document ACLs, six-stage wizard and local-only defaults preserved.

## Verification

- 201 backend tests passed (4 optional live-integration tests skipped in unit run; prior release also executed live Ollama/PostgreSQL/pgvector/ClamAV tests and those test modules remain). Live 1.2.0 tests: HTTP `/vision/analyze` routed to OJP Vision via real Ollama and returned the correct chart answer; optional reranker run via llama.cpp returned cited answer with `ojp-reranker-cross-encoder-v1`; invalid image rejected 400.
- Packaged macOS 1.2.0 app launched with isolated profile; bundled backend `/health` version 1.2.0, `STRICT_LOCAL`, OJP Auto default, external disabled, registry 2026.12.26.2, `/vision/analyze` 200 via bundled backend.
- Windows native validation passed (run 52023589773): 1.0.7 → 1.2.0 upgrade preserved config/database, app/backend 1.2.0 `STRICT_LOCAL` `ojp-auto`, registry 2026.12.26.2, vision approved, default reranker hybrid, Defender custom scan 0 threats, uninstall exit 0. 1.2.0 has no automatic updater; upgrades are manual. Live `arm64.dmg` SHA-256 matched `9505374c4b6819711d5d278cc79cc88206d9b534f6e5a22615a05620c19f7fb1`.
- Disclosed limits: no OJP-managed hosted inference; no image-input UI in renderer; OJP Vision verified macOS arm64 only; mobile apps do not yet embed an on-device runtime; physical-device testing pending.

## Downloads

See the v1.2.0 GitHub release assets, SHA256SUMS.txt / SHA256SUMS-linux.txt(.asc), sbom.cdx.json and embedded model cards/licences.
