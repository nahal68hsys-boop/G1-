# AGENT GROUP G01 — DESIGN FOUNDATION AND PRODUCT BASELINE

**Work Order Version:** `1.0.3`

**Project:** Universal AI Voice & Writing Assistant — Free Android Edition  
**Group ID:** `G01`  
**Package ID:** `LV-GROUP-01-DESIGN-FOUNDATION`
**Package type:** DESIGN / SPECIFICATION ONLY  
**Included atomic prompts:** `P00 → P01 → P02 → P03 → P04 → P05 → P06 → P07`  
**Output count:** Exactly ONE final ZIP; a PARTIAL handoff ZIP is allowed only for resumable interruption  
**Upstream Agent Group ZIPs:** None  
**Required Owner attachment:** `Local_Voice_Agent_01_Launch_Package_v1.0.3.zip`  
**Embedded source Input Kit:** `Local_Voice_Agent_01_Required_Inputs_v1.0.1.zip`  
**Embedded shared instruction:** `Local_Voice_Agent_Operating_Master_Prompt_v2.0.3.md`

---

## 1. Mission

Execute the eight design/specification work orders P00–P07 as one coordinated, sequential design programme. Produce one complete, internally consistent and implementation-ready design foundation for the Free Android Edition. This is the only design foundation that G02–G09 will consume.

The group exists to avoid eight separate handoffs and eight independently attached design ZIPs. Preserve every requirement and acceptance criterion from the corresponding P00–P07 prompts in the current v2.2.0 prompt source archive, but consolidate all stage deliverables into **one G01 ZIP**.

**Delivery override:** Architecture v3.1.0 and the v2.2.0 prompt archive contain atomic P00–P23 work-order identifiers. For the operational delivery model, this Work Order and Global Master Prompt v2.0.3 group those atomic work orders into nine execution groups and one ZIP per group. This changes delivery grouping only; all product requirements, atomic task detail, module responsibilities, contracts and single-owner production paths remain in force.

This group must not create Android application code, a Gradle project, production cloud service code, downloadable model weights, or a runnable product prototype.

## 2. Required Owner-provided launch package — one ZIP

The Owner supplies **one** attachment:

`Local_Voice_Agent_01_Launch_Package_v1.0.3.zip`

The launch ZIP must contain exactly these four root-level files:
1. `Local_Voice_Agent_Operating_Master_Prompt_v2.0.3.md`
2. `AGENT_GROUP_G01_DESIGN_FOUNDATION_WORK_ORDER_v1.0.3.md`
3. `Local_Voice_Agent_01_Required_Inputs_v1.0.1.zip`
4. `LAUNCH_SHA256SUMS`

Before reading or using the three payload files, verify the launch ZIP CRC, then verify every payload hash listed in `LAUNCH_SHA256SUMS`. The checksum file covers the three payload files and intentionally does not hash itself. After extraction, verify the nested Input Kit CRC and its own `SHA256SUMS`/`INPUTS_MANIFEST.json` before reading the two substantive source files.

Do not request the three payloads as separate additional attachments when the exact launch ZIP has been supplied. Do not request any additional source/reference document beyond this launch ZIP and the two substantive source files already inside its Input Kit.

**Mandatory G01 execution capabilities (preflight):**
- Working web access to current official primary-source documentation needed for P01 research (not merely a search-result snippet).
- Python 3 available to run and test the deterministic bundle-generation script.
- SHA-256 calculation capability through `sha256sum`, `shasum -a 256`, Python `hashlib`, or an equivalent verifiable tool. The exact command/tool and version/runtime must be recorded in the preflight evidence.

If any mandatory capability is unavailable, mark the dependent work `BLOCKED`; do not claim that an unrun check passed. `sha256sum` itself is not mandatory when an equivalent SHA-256 implementation is available.

## 3. Minimal Input Kit inventory and source authority

The Input Kit contains exactly **two substantive source files**. Its README, JSON manifest and SHA-256 list are package metadata, not additional reading/reference documents.

| Source file | Purpose | Authority |
|---|---|---|
| `Universal_AI_Voice_Writing_Assistant_Free_Android_Master_Architecture_v3.1.0.md` | Current product/system architecture | Canonical Owner-authorized architecture source |
| `Local_Voice_24_Prompt_Quality_Assured_v2.2.0.zip` | Current quality-assured P00–P23 prompt set, indexes, module map, package rules and source checksums | Canonical atomic task scope and prompt-specific requirements |

**Deliberately excluded to reduce duplicate reading and token use:** duplicate DOCX rendering of the current Architecture, superseded architecture versions, superseded prompt packages, old Agent Kits, prior Input Matrices, old ZIP reconstruction documents, supplementary assistant-generated decision drafts, scorecards and unrelated templates. Do not ask the Owner for these files.

### Source precedence and conflict rules

1. Current explicit Owner-approved instructions and decisions.
2. Architecture v3.1.0 Markdown as the single canonical product/system architecture source.
3. Quality-Assured Prompt Package v2.2.0 for all P00–P23 atomic task requirements, binding corrections, dependency details and package rules.
4. Exact approved predecessor Agent Group ZIPs and their manifests/contracts, within their declared authority.
5. No other document, unapproved assistant-generated draft or inferred note has authority unless the Owner explicitly provides and approves it for a defined purpose.

If two current authoritative sources conflict, do not silently choose one. Record `SOURCE_CONFLICT` with exact file/section/hash, impact, recommended resolution and affected stages. Stop only the dependent stage.

### §3A Reference Normalization (binding)

This section is a narrow, mandatory operational correction for G01. It does not alter product scope or rewrite the historical text inside the supplied v2.2.0 ZIP.

1. In any G01 Input Kit prompt/document that describes required inputs, current source baselines, authority or hash targets—including P00–P07 prompts, `DECISION_AND_PACKAGE_RULES.md`, `SOURCE_BASELINE_REGISTER.md`, `FINAL_CONSISTENCY_AUDIT.md` and `README_BN.md`—a reference to Architecture v3.0.0 Markdown/DOCX or the original v2.0.0 prompt ZIP **as a required/current input** resolves to these two current sources only:
   - `Universal_AI_Voice_Writing_Assistant_Free_Android_Master_Architecture_v3.1.0.md`
   - `Local_Voice_24_Prompt_Quality_Assured_v2.2.0.zip`
   Do not request, search for, compare, hash, attach or depend on Architecture v3.0.0, any Architecture DOCX, or the original v2.0.0 prompt ZIP. The current DOCX is also unnecessary because the v3.1.0 Markdown is the canonical source. Statements that merely describe historical version history are historical facts and are not rewritten.
2. Apply the same current-only interpretation to the P00/P01 source-input rows in Architecture v3.1.0 §13.1 and to the historical-input search instruction in Architecture §15.3. For G01 source attachments and input precedence, this Work Order §§2–3A governs over the legacy input rows in Architecture §13.1, the legacy-source search wording in §15.3, and the precedence table in the supplied `DECISION_AND_PACKAGE_RULES.md`. For G01, the only accepted source set is Architecture v3.1.0 Markdown plus Prompt Package v2.2.0; do not request or search for omitted historical packages. Architecture §13.1 continues to define downstream atomic dependency relationships except where this Work Order explicitly defines G01's grouped delivery and current-source input override. The identifier handling implied by Architecture §15.3 is clarified by §3A.9 below.
3. The stale references covered by this normalization are **not** `SOURCE_CONFLICT` items. P00 must record them once, as a consolidated entry in `P00_DECISION_AND_CONFLICT_REGISTER.md`, with status `RESOLVED_BY_WORK_ORDER` and list the affected file/section locations. Do not create separate conflict records for each repeated occurrence.
4. P00 must audit and hash-verify only the two current source files listed above, along with the Input Kit manifest/SHA list and the current prompt ZIP's own internal manifest/checksums. It must inspect all 24 standalone prompts and relevant package-control documents, but must not treat stale historical input references as authorization to request absent files.
5. P00 must trace the full current Prompt Package v2.2.0 scope against Architecture v3.1.0 and preserve stable IDs. Record which requirements are covered, expanded, duplicated, missing from the Architecture, or delegated to a named decision owner, implementation group, validation gate or Owner-only prerequisite. Record any genuine unresolved conflict separately with exact locators and impact.
6. P01 is the sole owner of the final product/technical Decision Register. Its **prompt-scope delta ledger** must compare Prompt Package v2.2.0 against Architecture v3.1.0—not against v3.0.0. Use the classifications `COVERED`, `EXPANDED`, `DUPLICATED`, `MISSING_FROM_ARCHITECTURE`, and `DELEGATED`; also include a separate `conflictStatus` field where a real conflict exists. Each row must identify the prompt/requirement ID, source locator, architecture locator (or state absent), classification, decision/implementation owner, resolution and validation evidence/gate. No v3.0.0 comparison is required.
7. P01 must resolve researchable decisions using current official primary sources. Preserve v3.1.0 Owner-approved product rules; do not rely on any unprovided supplementary decision register, amendment, input matrix or assistant-generated draft. Genuine owner-only data (account access, legal identity/contact, public URLs, credentials, signing material, domain ownership and final release authorization) remain external prerequisites and must never be fabricated.
8. **Architecture §9.3/§9.4 cross-reference correction:** In Architecture v3.1.0, the opening numbered invariant 13 points the fourteen built-in Writing Modes to Section 9.3, and the M15 scope bullet also points to Section 9.3. Those two pointers are incorrect: Section 9.3 is Endpoint and Credential Security; the authoritative fourteen-mode list is under `## 9.4 Fourteen built-in modes`. For all G01 outputs, refer to Section 9.4 for the fourteen modes and Section 9.3 for endpoint/credential security. P00 must record these two typo-level cross-reference defects once in its decision/conflict register as `RESOLVED_BY_WORK_ORDER` (or an explicitly equivalent source-clarification status), not as a product-scope `SOURCE_CONFLICT`. Do not edit the supplied Architecture file in place.
9. **AOD/F/S/TDR range handling:** Search only the accepted current sources listed in §§2–3: Architecture v3.1.0 Markdown and Prompt Package v2.2.0 (including all prompt and package-control files). Distinguish a generic range mention from a substantively defined individual record. The current accepted source set contains generic references to `AOD-01–AOD-10`, `F01–F50`, `S01–S20` and `TDR-01`, but does not provide individual record definitions for those ranges. Therefore:
   - P00 records the source finding and exact searched-source evidence.
   - P01 creates a compact range-level status mapping with one row for each undefined identifier family/reference (`AOD-01–AOD-10`, `F01–F50`, `S01–S20`, and `TDR-01`), status `NOT_APPLICABLE`, `mappingType=RANGE` for AOD/F/S or `mappingType=STANDALONE_ID` for TDR-01, and reason `No individually defined record exists in the accepted current source set; historical source packages are excluded by this Work Order`.
   - Include `searchedSources`, exact locators, search/evidence method, `individualDefinitionCount=0`, and inclusive `rangeCardinality` (10 for AOD, 50 for F, 20 for S, 1 for TDR-01) for each row. Each range/reference-level row is an exhaustive compact mapping of every identifier token covered by that exact range/reference; it is not an omission. Do not expand a generic range reference into 10, 50 or 20 invented per-ID records.
   - If an actual individual record is discovered in the accepted current sources, preserve and map that record individually; for partially defined ranges, represent only genuinely absent contiguous subranges as `mappingType=RANGE` `NOT_APPLICABLE` rows and record the cardinality of each subrange; use `mappingType=STANDALONE_ID` for an undefined singleton such as `TDR-01`. Do not use range-level `NOT_APPLICABLE` to erase a defined or Owner-approved individual record.
   - `D01–D15`, `M01–M19` and `P00–P23` are not covered by this exception; preserve their individually defined records/identities as required.
10. **P02 non-circular input rule:** P02 may use Architecture v3.1.0, Prompt Package v2.2.0, and the completed/validated P00 and P01 internal outputs. P02 MUST NOT require, import, or depend on any P02 output (including its own schemas, catalogue, API contracts, module map or dependency graph) as a prerequisite to create another P02 output. Create the canonical P02 contracts from P00/P01 requirements; validate them with fixtures/tests created as part of P02, then make them available to P03–P07 and downstream groups. No P02 output may be listed as a precondition for P02 itself.

## 4. Execution sequence and internal gates

Execute all eight stages in this exact order. Each stage must create its required artefacts in the working directory and pass its internal checklist before the next stage begins. These internal checks do not constitute independent Owner approval; the whole G01 ZIP will receive one external review.

Before P00 begins, create `evidence/STAGE_STATUS.json` with one entry each for P00–P07, all initially `NOT_RUN`, empty `files`/`sha256` arrays and `timestamp: null`. After each stage, write its own deliverables to disk and update the matching entry using the schema and checkpoint rules in Global Master Prompt v2.0.3. `files[]` and `sha256[]` must align exactly and list only deliverables owned by that atomic stage. Do not start the next stage until the current stage is `COMPLETE`. If execution is interrupted, preserve completed stages and follow the PARTIAL resume protocol; never condense unfinished requirements to fit capacity.

Create a separate `evidence/GROUP_PACKAGING_STATUS.json` before P00 begins with `packagingStatus: NOT_RUN`. Group-level derived artefacts (especially `P07_FINAL_DESIGN_BASELINE_BUNDLE/`) are **not P07 stage files**, must not appear in P07 `files[]`/`sha256[]`, and are generated only after P00–P07 are all `COMPLETE`. Update the group-packaging ledger independently after the final bundle generation and verification. P07 stage completion does not wait for the bundle; G01 group/package completion does.

### Stage 1 — P00: Architecture Understanding and Source Baseline Audit

Use the P00 task-specific objective, requirements, deliverables and acceptance criteria in the current v2.2.0 prompt archive, subject to this Work Order’s current-only input bridge. Where P00 includes non-current source-input instructions, this Work Order supersedes only those input instructions.

Required results:
- Verify the two substantive Input Kit source files and their SHA-256 hashes, plus the Input Kit manifest and ZIP CRC. Treat Architecture v3.1.0 Markdown as canonical.
- Audit all 24 standalone P00–P23 prompts in v2.2.0, the combined prompt, prompt index/map, source manifest and internal checksums. Confirm each prompt exists exactly once and combined content mirrors standalone sources.
- Compare the complete current v2.2.0 prompt scope against Architecture v3.1.0 and trace all requirements, expansions, omissions, duplications, conflicts, owners and dependencies.
- Inventory all product requirements, user journeys, constraints, modules M01–M19, requirement owners, dependencies, duplicated/uncovered scope, conflicts, validation gates and deployment prerequisites.
- Record the old input-version references identified by §3A once as `RESOLVED_BY_WORK_ORDER` in the P00 decision/conflict register; they are not source conflicts. Preserve stable IDs.
- Record the two incorrect Architecture v3.1.0 built-in-mode cross-references (opening invariant 13 and M15 scope bullet) once as `RESOLVED_BY_WORK_ORDER`; identify Section 9.4 as the actual built-in mode list and Section 9.3 as endpoint/credential security. Do not modify the supplied Architecture.
- Search the accepted current sources for AOD/F/S/TDR. Distinguish range mentions from real individual definitions. Report the defined/undefined range evidence exactly; do not fabricate individual records. Apply the range-level mapping rule in §3A to P01.

Required P00 files:
- `P00_ARCHITECTURE_UNDERSTANDING_REPORT.md`
- `P00_REQUIREMENT_INVENTORY.md`
- `P00_DECISION_AND_CONFLICT_REGISTER.md` (including one consolidated `RESOLVED_BY_WORK_ORDER` reference-normalization record)
- `P00_DEPENDENCY_AND_RISK_MAP.md`

### Stage 2 — P01: Product Decisions and Product Foundation

Use P01's complete current v2.2.0 task-specific requirements and binding corrections, updated by this Work Order's current-source input bridge.

P01 is the sole owner of the final product/technical Decision Register. It must:
- Preserve the product scope and all explicit Owner-approved rules in Architecture v3.1.0.
- Resolve every researchable engineering decision that Architecture v3.1.0 explicitly delegates to P01, using current official primary sources (Android Developers, Google Play, Kotlin/Gradle/AGP, model/runtime owners, provider documentation, cloud vendor docs, security standards and exact model licences as appropriate).
- Record selected option, rejected alternatives, official URL, access date, exact version/revision, compatibility evidence, rationale, risk, validation gate, affected modules/prompts and migration consequence.
- Distinguish `LOCKED`, `LOCKED_WITH_VALIDATION_GATE`, `DEPLOYMENT_PREREQUISITE`, `OWNER_AUTHORIZATION_REQUIRED`, `NOT_APPLICABLE` and `SUPERSEDED`.
- Keep true owner-only inputs (real account access, legal identity/contact, public URLs, credentials, signing material, domain ownership, final release authorization) external. Never fabricate them.
- Do not mark technical choices `OPEN`/`TBD` merely because no owner-specific input is available. Do not invent an app identity or public contact.
- Record a versioned Change Request instead of silently changing a v3.1.0 rule if current official evidence reveals incompatibility or a material issue.
- Apply §3A's range-level `NOT_APPLICABLE` mapping for undefined AOD/F/S/TDR ranges. Do not expand generic range mentions into fabricated individual records; preserve any individually defined records if found in the accepted current sources.

Required P01 files:
- `P01_PRODUCT_FOUNDATION.md`
- `P01_OWNER_DECISION_REGISTER.md`
- `P01_PRODUCT_INVARIANTS_AND_FEATURES.md`
- `P01_TECHNICAL_DECISION_CANDIDATES.md`
- `P01_SOURCE_REFERENCE_REGISTER.md`
- `P01_PROMPT_SCOPE_DELTA_LEDGER.md` (v2.2.0 prompt scope versus Architecture v3.1.0; no v3.0.0 comparison)

### Stage 3 — P02: Domain Architecture, Module Boundaries and Contracts

Use the P02 task-specific requirements from v2.2.0 and P00/P01 internal outputs.

**Non-circular input gate:** P02 inputs are limited to the accepted source baseline plus completed P00/P01 outputs. P02 must not depend on, import, or require any P02 output to create another P02 output. Its own schemas/contracts are outputs, validated with P02-created fixtures, and only then become inputs for later stages. See §3A.

Define the implementation-facing architecture for all M01–M19 modules: cohesive Gradle project map, allowed dependency direction, public APIs, DTOs, events, state machines, data contracts, error model, versioning, persistence boundary, thread/lifecycle rules, test fixtures, production path ownership and exact dependency DAG. Ensure every production path has one owner. Preserve the dedicated P08, P09, P14, P21, P22 and P23 boundaries.

Required P02 files include the full domain/module architecture, module responsibility matrix, public API/contract catalogue, machine-readable schemas/OpenAPI or equivalent where applicable, path-ownership registry, dependency DAG, integration contribution format and compatibility/versioning rules. Create exactly one canonical JSON Schema file for each public JSON payload contract, with stable contract ID/version and an explicit `$schema` dialect. Store canonical schemas under `docs/P02/contracts/`. A Markdown catalogue may describe purpose, producer, consumer, version, path and hash, but must reference the canonical schema and must not copy/restate its field definitions. For non-JSON or transport-level contracts, use the appropriate single canonical machine-readable definition (for example OpenAPI, AsyncAPI or Protocol Buffers) and reference it from the catalogue; do not create competing schema copies. No root-level duplicate `contracts/` directory is permitted.

### Stage 4 — P03: Application UX, Navigation, Compose Design System and Onboarding

Use P03's full current v2.2.0 requirements plus approved P00–P02 internal outputs.

Specify user journeys, app navigation, screen inventory, wireframe/layout descriptions, Compose design tokens/components, responsive/adaptive behaviour, states/loading/empty/error/permission flows, onboarding, keyboard setup, model onboarding/download, AI settings, privacy controls, accessibility semantics, English/Bengali UI language behaviour and screen-to-module/contract mapping. Do not create implementation code or visual mock-up binaries unless the atomic prompt explicitly requires a machine-readable specification.

### Stage 5 — P04: Android IME Keyboard, Bengali Phonetic and Safe Text Insertion

Use P04's full current v2.2.0 requirements plus P00–P03 internal outputs.

Specify Android `InputMethodService` integration, English QWERTY, deterministic Bengali Phonetic/Avro-compatible mapping, mapping table and test corpus requirements, composing/commit/backspace/cursor/selection semantics, editor action/input-type behaviour, password/sensitive field protection, clipboard/emoji/symbol/number pages, language/layout switching, keyboard preferences, mic action handoff to P13 and safe text insertion/preview/apply/cancel/undo contracts. Do not copy proprietary implementation code or invent an unreviewed transliteration table.

### Stage 6 — P05: Audio Capture, Hardware Capability, Whisper Packs and Speech Pipeline

Use P05's full current v2.2.0 requirements plus P00–P04 internal outputs.

Specify user-visible microphone permission and recording lifecycle, foreground-service and Android/OEM constraints, five-minute hard segment limit, explicit Continue/no auto-restart, interruptions/process death/cancellation/recovery, temporary audio lifecycle, hardware capability inputs (never screen resolution as model suitability), Whisper speech-pack metadata, language/profile matrix, Bengali/English/code-switch acceptance metrics and P13-to-P15 audio handoff contract. Keep plans separate from measured evidence.

### Stage 7 — P06: Local LLM Runtime, Model Registry, Downloads and BYOK Providers

Use P06's full current v2.2.0 requirements plus P00–P05 internal outputs.

Specify three Local LLM slots, one-resident-model memory lifecycle, local runtime decision and validation gate, model registry/download/verification/activation state, signed catalogue contract, separate Speech/LLM metadata, conditional quantization, BYOK provider/protocol matrix, discovery host versus generation base URL distinctions, custom/LAN endpoint safety, API-key/Keystore policy, direct device-to-provider routing, model licensing and release-record schema. Model CDN payload is model data/weights only. No model weights are to be included in G01 ZIP.

### Stage 8 — P07: Security, Privacy, Threat Model, Test Strategy and Release Acceptance

Use P07's full current v2.2.0 requirements plus all P00–P06 internal outputs.

Deliver an implementation-ready threat model, data-flow/trust-boundary analysis, privacy lifecycle, cryptographic/key lifecycle decisions, endpoint/network security rules, supply-chain/dependency policy, accessibility/device/performance/thermal/memory budgets, complete test matrix, release/maintenance gates, deployment prerequisites and final implementation-readiness report. Preserve P01 decisions; do not create an independent competing decision register. P07 must also author and test the deterministic group-bundle generator described in §5. The P07 stage is `COMPLETE` when its own required P07 documents and generator/test deliverables exist and pass their stage checklist. The final bundle is a **Group Packaging Artifact**, not a P07 stage deliverable; it is generated only after all P00–P07 stages are `COMPLETE` and is tracked in `evidence/GROUP_PACKAGING_STATUS.json`.

Required P07 stage files:
- `P07_THREAT_MODEL.md`
- `P07_PRIVACY_DATA_LIFECYCLE.md`
- `P07_CRYPTOGRAPHY_AND_KEY_LIFECYCLE.md`
- `P07_ENDPOINT_AND_NETWORK_SECURITY.md`
- `P07_TEST_AND_DEVICE_MATRIX.md`
- `P07_PERFORMANCE_ACCESSIBILITY_COMPATIBILITY_BUDGETS.md`
- `P07_RELEASE_AND_MAINTENANCE_GATES.md`
- `P07_IMPLEMENTATION_READINESS_REPORT.md`
- `evidence/document-validation/build_bundle.py` (the deterministic group-packaging generator, authored and tested during P07)
- `evidence/document-validation/BUNDLE_GENERATOR_TEST_REPORT.md` (tests against controlled fixture trees; not the final generated bundle report)

The following is **not** a P07 stage file and MUST NOT appear in P07 `files[]`/`sha256[]`: `P07_FINAL_DESIGN_BASELINE_BUNDLE/`. It is generated later as a Group Packaging Artifact under §5.

## 5. Group-level deliverable layout — one ZIP only

Create exactly one ZIP named:

`Local_Voice_G01_Design_Foundation_v1.0.3.zip`

Its internal structure must be:

```text
Local_Voice_G01_Design_Foundation_v1.0.3/
  README.md
  PACKAGE_MANIFEST.json
  COMPLETION_REPORT.md
  docs/
    P00/...
    P01/...
    P02/contracts/...
    P02/...
    P03/...
    P04/...
    P05/...
    P06/...
    P07/...
  P07_FINAL_DESIGN_BASELINE_BUNDLE/       # Group Packaging Artifact, generated after P00–P07 COMPLETE
    P00/...
    P01/...
    P02/contracts/...
    P02/...
    P03/...
    P04/...
    P05/...
    P06/...
    P07/...
  evidence/
    STAGE_STATUS.json
    GROUP_PACKAGING_STATUS.json
    source-verification/
    document-validation/
      build_bundle.py
      BUNDLE_GENERATOR_TEST_REPORT.md
      BUNDLE_BUILD_REPORT.md              # generated during group packaging
    official-source-research/
    NOT_RUN_AND_LIMITATIONS.md (only if applicable)
  SHA256SUMS
```

Do not put application source code, Gradle project files, downloaded model weights, API keys, test credentials, private keys, real audio or real user content in this design package. Do not create eight nested ZIPs.

**Single-source and generated-bundle rule:** `docs/P00/` through `docs/P07/` are the only editable source-of-truth locations for G01 design documents and schemas. Put P02 canonical schemas under `docs/P02/contracts/`; do not create a second root-level contracts copy. The bundle is a **Group Packaging Artifact**, not a P07 stage deliverable. The P07 stage must not require the bundle to become `COMPLETE`, and the bundle must not be included in the P07 stage's `files[]` or `sha256[]` arrays.

Before P00 starts, initialize `evidence/GROUP_PACKAGING_STATUS.json` as follows:

```json
{
  "schemaVersion": "1.0.0",
  "groupId": "G01",
  "packagingStatus": "NOT_RUN",
  "steps": [
    {
      "step": "BUILD_P07_FINAL_DESIGN_BASELINE_BUNDLE",
      "status": "NOT_RUN",
      "inputs": [],
      "outputs": [],
      "bundleFileCount": 0,
      "timestamp": null
    }
  ]
}
```

After and only after P00–P07 are all `COMPLETE`, run `evidence/document-validation/build_bundle.py` as the final design-baseline packaging operation. It must copy the complete `docs/P00/`–`docs/P07/` tree byte-for-byte into the root-level `P07_FINAL_DESIGN_BASELINE_BUNDLE/`, preserve relative paths (including `P02/contracts/`), calculate and verify SHA-256 for each source/copy pair, and write a `bundleFileMap` mapping of `bundlePath`, `sourcePath` and `sha256` for every bundled file into `PACKAGE_MANIFEST.json`. The script must not copy `STAGE_STATUS.json`, `GROUP_PACKAGING_STATUS.json`, `PACKAGE_MANIFEST.json` or `SHA256SUMS` into the bundle. The bundle is derived output: never hand-edit it. If any source document changes, rerun the script and verify all hashes. Store the final reproducible `BUNDLE_BUILD_REPORT.md`; then mark the group-packaging ledger `COMPLETE`, finalize the package manifest and `SHA256SUMS`, and verify the final package. The script must be safe to rerun and must fail on missing stage directories, duplicate paths or hash mismatch.

`STAGE_STATUS.json` records only atomic-stage deliverables. `GROUP_PACKAGING_STATUS.json` records the derived bundle step separately. Neither status file, `PACKAGE_MANIFEST.json` nor `SHA256SUMS` may appear in a stage's `files[]`/`sha256[]`; this avoids self-referential hashes and circular stage completion. The G01 group/package is complete only when P00–P07 are all `COMPLETE` and `GROUP_PACKAGING_STATUS.json` is `COMPLETE` with a successful bundle build report and matching manifest hashes.

`PACKAGE_MANIFEST.json` must include:
- `packageId=LV-GROUP-01-DESIGN-FOUNDATION`
- `groupId=G01`
- `includedPromptIds=[P00,P01,P02,P03,P04,P05,P06,P07]`
- `packageVersion=1.0.3`
- `sourceArchitectureVersion=3.1.0`
- `currentPromptPackageVersion=2.2.0`
- exact source filenames and SHA-256 values;
- all output files, schemas/contracts and SHA-256 values;
- `bundleFileMap` entries for every file copied into `P07_FINAL_DESIGN_BASELINE_BUNDLE/`, each with `bundlePath`, `sourcePath` and SHA-256;
- decision IDs, module IDs, requirement coverage, validation gates and owner-only deployment prerequisites;
- list of official references with access dates;
- all internal stage statuses, group-packaging status and evidence paths.

`SHA256SUMS` must cover every file except itself. Validate JSON parsing, internal file hashes, UTF-8, Markdown links/references/tables, JSON schemas, ZIP CRC and all source traceability before submission.

## 6. Acceptance criteria

G01 is ready for independent review only when all conditions hold:
1. All eight sub-stages P00–P07 are present and `COMPLETE`; all atomic prompt-specific acceptance criteria are satisfied. Any `BLOCKED`/`NOT RUN` stage prevents final G01 acceptance and must be reported with evidence/reason. The separate group-packaging step must also be `COMPLETE`.
2. P00's source audit is traceable to the two supplied current source files, hashes, headings/sections and prompt IDs; it verifies current Architecture v3.1.0 against current Prompt Package v2.2.0 only, and records legacy input-version references once as `RESOLVED_BY_WORK_ORDER`, not `SOURCE_CONFLICT`.
3. P01 is the only final Decision Register authority; its prompt-scope delta ledger compares v2.2.0 prompts against v3.1.0 Architecture using the required classifications; no researchable technical/product-engineering decision remains OPEN/TBD; genuine owner-only prerequisites are separately tracked.
4. P02 contracts, schema IDs, module boundaries, dependency graph and production path ownership are complete, internally consistent and collision-free; each public JSON contract has one canonical schema under docs/P02/contracts/ with no duplicated schema definitions in prose or alternate folders.
5. P03–P06 deliver sufficient detail for implementation agents without requiring them to infer core UX, keyboard, audio, speech, model, provider or security behaviour.
6. P07 threat/privacy/test/release gates cover the entire scope and incorporate P01/P02/P03/P04/P05/P06 decisions consistently.
7. After and only after all P00–P07 stage statuses are `COMPLETE`, the separate Group Packaging step generates `P07_FINAL_DESIGN_BASELINE_BUNDLE/` using the reproducible script; the bundle is excluded from P07 `files[]`/`sha256[]`, all copies are byte-identical, every source/copy SHA-256 matches, `PACKAGE_MANIFEST.json` contains the bundle-path/source-path/hash map, and `GROUP_PACKAGING_STATUS.json` is `COMPLETE`. The bundle is the single implementation-facing design input from G01.
8. All 19 engineering modules M01–M19 are mapped. All P00–P23 work orders have exactly one execution-group owner in the nine-group model (G01 owns P00–P07; remaining groups are defined in the Global Master Prompt).
9. No contradictory duplicate decision, API contract, model metadata schema, path owner, module dependency, privacy default or release rule remains unresolved inside G01.
10. ZIP package integrity and SHA-256 verification pass. No application code or prohibited secret/user data is present.

## 7. Stop conditions

Mark the affected stage `BLOCKED` and report the exact evidence if:
- any Input Kit file is missing, corrupt or hash-mismatched;
- the current Architecture v3.1.0 Markdown or current Prompt Package v2.2.0 source cannot be verified;
- a material conflict between Owner-approved v3.1.0 and a current v2.2.0 requirement has no safe, evidence-backed resolution;
- an essential official technical source cannot be verified;
- a mandatory G01 execution capability declared in §2 (official-source web access, Python 3, or an equivalent SHA-256 tool) is unavailable;
- the group-bundle generator fails or any source/copy hash differs during final packaging;
- the decision would require fabricating owner identity, credentials, legal text, URL, account access or authorization;
- required scope is absent from the supplied prompt archive.

Do not ask the Owner to re-upload files already in the Input Kit. Do not request superseded source archives, duplicate DOCX files, legacy Agent Kits or assistant-generated supplementary drafts as authority.

## 8. Submission instruction

Submit one final ZIP: `Local_Voice_G01_Design_Foundation_v1.0.3.zip`. If execution is interrupted and the workspace cannot be resumed directly, a clearly labelled PARTIAL handoff ZIP may be submitted under the Global Master Prompt checkpoint protocol; it is not the final G01 deliverable and does not permit G02 to start. The report must state `SUBMITTED`, not `APPROVED`. Include exact commands run, source hashes verified, official sources accessed, stage completion statuses, limitations and the next group's required handoff. G02 must not start until G01 receives independent `APPROVED` status and its ZIP hash is recorded.
