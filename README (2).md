# Local Voice — Agent Group `G01` Design Foundation (`v1.1.3`)

- **Package ID:** `LV-GROUP-01-DESIGN-FOUNDATION`
- **Package Version:** `1.1.3` (Prompt Package v2.2.2 reference; Architecture v3.1.0)
- **Status:** `READY_FOR_INDEPENDENT_REVIEW` *(not approved; awaiting external independent review)*
- **Runtime Policy (`ISS-028`, `ISS-032`):** `OPTION_A_EXACT_PIN` — Required Python `3.11.2` (`.python-version`) + Node.js `22.24.0` (`.nvmrc`); zero env/CLI spoofing overrides permitted
- **Included Prompts:** `P00, P01, P02, P03, P04, P05, P06, P07`

## Key Artifacts
- `.python-version`, `.nvmrc`, `evidence/RUNTIME_POLICY.json` — Enforced Option A Exact Runtime Pin manifests.
- `docs/P00/`..`docs/P07/` — Authoritative specification deliverables (`docs/P00/P00_DECISION_AND_CONFLICT_REGISTER.md` §3 `HISTORICAL_SUPERSEDED` record; `docs/P02/contracts/` sole canonical JSON Schemas; `docs/P04/` 289-rule audit & dual-layer Protected Token specification; `docs/P06/` 6-region Alibaba Discovery vs Generation matrix).
- `P07_FINAL_DESIGN_BASELINE_BUNDLE/` — Atomic deterministic byte-identical mirror (`64` files).
- `evidence/third_party/ibus-avro/` — Vendored pinned `sarim/ibus-avro` (`dd521a139af0b4bb64eaeeca44fef03f5fb770cf`, `MPL-2.0`).
- `evidence/` — `STAGE_EXECUTION_LEDGER.json`, `STAGE_STATUS.json`, `REMEDIATION_ISSUE_REGISTER.json`, `GROUP_PACKAGING_STATUS.json`, `RUNTIME_POLICY.json`, final machine-readable test results, `official-source-research/OFFICIAL_SOURCES_FETCH_LOG.txt`, and `document-validation/` validation scripts, reports, and logs.
- `REMEDIATION_CHANGELOG.md`, `COMPLETION_REPORT.md`, `PACKAGE_MANIFEST.json`, `SHA256SUMS`.
