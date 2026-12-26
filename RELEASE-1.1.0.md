# OJP AI Platform 1.1.0 — OJP Sovereign AI Ecosystem

OJP AI Platform 1.1.0 defaults to OJP Auto, verifies the signed OJP ecosystem
registry (2026.12.26.1) and routes only to verified local OJP Model-family
deployments on the private OJP AI Engine. Optional OpenAI-compatible external
providers require explicit deployment opt-in and per-request selection; they are
never selected by OJP Auto or used as fallback.

## Highlights
- OJP Auto default routing (OJP AI Model 0.8.0 general/fast; experimental OJP Model v0.3.2-rc1 when installed/eligible; OJP Embedding 0.1.0 for retrieval).
- Signed registry verification/refresh; deterministic hybrid lexical+embedding reranking; routing provenance in health/config/catalogue.
- Retains cited-only source selection, citation repair, identity/greeting handling, desktop upload safety scanner, bundled CA certs and six-stage setup wizard.
- macOS Developer ID signed/notarized/stapled; Linux AppImage/deb OpenPGP signed; Windows NSIS unsigned founder-approved.
- No verified OJP vision model, dedicated reranker or hosted inference service is claimed.

## Verification
198 backend tests passed (4 skipped tests resolved and run: live Ollama health/chat/embeddings, PostgreSQL/pgvector integration, live ClamAV EICAR). Desktop setup unit tests 9 passed. Packaged macOS 1.1.0 app launched its bundled backend: /health version 1.1.0, OJP Auto default, STRICT_LOCAL, external providers disabled, approved OJP models only, and /ask responded via local OJP Engine.
