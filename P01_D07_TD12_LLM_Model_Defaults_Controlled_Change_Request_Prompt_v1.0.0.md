# DEDICATED MASTER PROMPT
## P01 D07 / TD-12 Versioned Change Request + Limited P06/P07 Model-Catalogue Amendments

**Prompt ID:** `CR-P01-D07-TD12-001`  
**Prompt Version:** `1.0.0`  
**Project:** Universal AI Voice & Writing Assistant — Free Android Edition  
**Change Type:** Owner-authorized, narrowly scoped design/decision amendment  
**Current Approved G01 Baseline:** `Local_Voice_G01_Design_Foundation_v1.0.6.zip`  
**Target G01 Package:** `Local_Voice_G01_Design_Foundation_v1.1.0.zip`  
**Current 24-Prompt Baseline:** `Local_Voice_24_Prompt_Quality_Assured_v2.2.0.zip`  
**Target 24-Prompt Package:** `Local_Voice_24_Prompt_Quality_Assured_v2.2.1.zip`  
**Execution Model:** Original Sequential `G01 → G02 → G03 → G04 → G05 → G06 → G07 → G08 → G09`  
**Required Submission State:** `READY_FOR_INDEPENDENT_REVIEW` — never self-approved.

---

## 1. Assignment and exact objective

Make one controlled, traceable amendment to the already-approved G01 design so the project owner can change the three developer-selected default Local LLM packs through the existing signed model-catalogue process, without redesigning the software or requiring an application release for every compatible model-catalogue update.

The amendment must align the currently over-specific P01 `D07` / `TD-12` wording with requirements already present in the approved P06/P16 prompt baseline:

- exactly three configurable Local LLM slots;
- no more than one Local LLM resident in RAM at any time;
- owner-published model mapping;
- in-app download of approved model data;
- automatic verified registration/slot connection after installation;
- no API key required for downloaded local models.

This is a **policy and specification clarification**, not a new product feature or a new architecture.

Create a versioned P01 Change Request, update only the directly affected P01/P06/P07 design artefacts and the minimum downstream prompt clauses needed to implement the approved design, then submit a new G01 package for independent review.

## 2. Exact source inputs and provenance checks

Locate the exact source files in the uploaded workspace/Explorer. Do not use the abandoned Parallel Development packages or the parallel-era G01 v1.0.7 as inputs.

### Required current inputs

1. `Local_Voice_G01_Design_Foundation_v1.0.6.zip`  
   Expected SHA-256: `5a459459b56142bbd2df9eeed0c3d941be00966f21ae634d79aa7623682168f4`
2. `Local_Voice_24_Prompt_Quality_Assured_v2.2.0.zip`  
   Expected SHA-256: `3a9f0043779e15aebe7938d2027324bbb1d39c82ba128be09a0bbc0e4c045f7b`
3. Original Architecture v3.1.0, Original Master Operating Prompt v2.0.3, Original G01 Work Order v1.0.3 and Required Inputs Kit v1.0.1 as bundled/referenced by the approved G01 baseline. Verify their exact source hashes against the source registers/manifest before using them.

### Source authority

- `P01_OWNER_DECISION_REGISTER.md` remains the sole decision authority.
- `P01_TECHNICAL_DECISION_CANDIDATES.md` carries the TD-12 technical rationale.
- Architecture v3.1.0 remains the architecture baseline; it already defines the three slots and says exact model artifacts are selected in P01.
- Original Master Prompt v2.0.3 and G01 Work Order v1.0.3 remain the sequential execution authorities.
- Prompt Package v2.2.0 is the exact atomic-prompt baseline.
- Existing G01 v1.0.6 P06/P07 documents are the design baseline for the amendment.

If any required file/hash is missing or mismatched, stop the dependent work and report `BLOCKED`. Do not silently substitute a parallel-era package, an unapproved version or a newer unrelated source.

## 3. Owner-authorized decision to record in the Change Request

The project owner authorizes **only** the following policy change:

### D07-A — Fixed Slot and Runtime Lifecycle Contract

Retain as a locked invariant:

- exactly these three stable slot IDs: `ai_quick`, `ai_balanced`, `ai_advanced`;
- no more than one Local LLM model may be resident in RAM at any time;
- preserve the existing slot states and unload-before-load lifecycle;
- preserve the existing runtime `llama.cpp v1.2.0` for Release 1;
- preserve in-app user-initiated model download, verified installation and automatic slot registration/connection;
- downloaded local models never require an API key;
- model CDN payloads remain data/weights only; no executable code, plugins, scripts, `.so`, `.dex`, `.jar` or APK content.

Do not change `D06`, `TD-11`, the three slot IDs, the one-resident-RAM invariant or the existing download/install lifecycle semantics.

### D07-B — Owner-Managed Default Model Assignment Policy

Separate the **initial default model mapping** from the permanent slot contract.

The current three models remain the initial defaults exactly as recorded in approved G01 v1.0.6:

- `ai_quick` → `llm_quick_qwen25_05b_v1` (`Qwen2.5-0.5B-Instruct-Q4_K_M`);
- `ai_balanced` → `llm_balanced_qwen25_15b_v1` (`Qwen2.5-1.5B-Instruct-Q4_K_M`);
- `ai_advanced` → `llm_advanced_gemma2_2b_v1` (`Gemma-2-2B-it`).

These remain the **initial canonical defaults for the first release baseline**, but their model-family identities must no longer be treated as immutable forever.

The Developer/Project Owner may change any of the three default pack assignments by publishing a new **Owner-authorized, Ed25519-signed Model Catalogue** with a new monotonically increasing `catalogueVersion` and an explicit `slotDefaults` mapping. Every replacement pack must first pass the Model Pack Admission Checklist in §8 and the existing P14/P16/P21/P22 gates.

A routine compatible model-pack/default-map update does not require a new application binary or a new P01 decision each time, provided:

1. the installed application already supports the catalogue schema version;
2. the pinned runtime supports the model architecture, required operators, tokenizer and resolved chat template;
3. the behaviour profile is supported by the installed application;
4. the model passes licence, device, memory, quality, security and health checks;
5. the owner authorizes promotion through the existing P22 release gate and publishes the signed catalogue.

A new application release and a separate versioned decision/runtime review are required when a model needs a new schema capability, unsupported native architecture/operator, a runtime upgrade, a new native library or application code not already shipped in the app.

### Existing users and download safety

A new signed default mapping must **not** silently:

- download a model;
- replace or delete an installed model;
- change the user's explicit active-slot selection;
- unload/replace a currently resident model during inference;
- consume metered data without the existing explicit confirmation.

The app may display the newly owner-published default/recommended pack and its exact download size. The user must initiate the download under D10's Wi-Fi-only default/mobile-data confirmation rules. Once the pack is fully downloaded, signature/hash/format/licence/device/template/behaviour checks and health check pass, it is atomically installed and automatically registered/connected to its assigned slot without an API key. Preserve the old working pack until replacement health check and atomic switch succeed.

For a fresh installation, the signed `slotDefaults` mapping defines the three initial recommended/default packs. Do not introduce a new admin UI, web panel, user account, company inference proxy or automatic model-weight download.

## 4. P01 versioned Change Request and decision-register update

Create:

`CR-P01-D07-TD12-001_v1.0.0.md`

The Change Request must contain:

- exact current D07 and TD-12 wording;
- the inconsistency between locked model names and the already-approved P06/P16 statements that slots are configurable, not hardwired to a family, and use owner-published model mapping;
- owner-authorized proposed D07-A / D07-B split;
- exact initial default mapping (unchanged);
- new future owner-managed catalogue mapping policy;
- compatibility and release conditions for no-app-update versus app-update cases;
- security/licence/performance risks and mitigations;
- impacted files, prompts, schema, tests and release gates;
- explicit statement that no model is being changed in this CR;
- rollback and supersession rules.

Update the authoritative P01 D07 row and TD-12 entry in the next P01 document version. Use the next appropriate semantic version for a material decision change (target P01 authority revision `v1.1.0` unless the existing repository versioning rules establish a different next version; document the rule used).

Preserve the existing identifiers `D07` and `TD-12`. Do not create a new top-level decision ID or renumber any D/TD record. D07 may be presented internally as D07-A and D07-B subclauses while remaining one D07 decision record.

The new P01 status remains `LOCKED_WITH_VALIDATION_GATE`; the default-map policy is locked, while every individual future model promotion remains Owner-authorized through the existing P22 release gate.

Retain the existing Qwen2.5-3B restriction: it remains `EXCLUDED_FROM_DEFAULT_COMMERCIAL_CDN` unless the required commercial licence and a separate explicit owner-approved change are obtained. Retain all Gemma legal obligations for the current Gemma initial pack; apply future model licences individually rather than applying Gemma terms to all models.

Update the P01 decision changelog/source references only as necessary. Do not change unrelated D01–D15 or TD-01–TD-15 entries.

## 5. P06 Model Registry Schema — narrowly scoped versioned update

Update only the LLM catalogue payload schema. Preserve SpeechModelMetadata and CommonModelFields semantics except where a versioned compatibility field is explicitly required.

### 5.1 `chatTemplateFormat`

Retain existing values:

- `chatml`
- `gemma`
- `llama3`

Add:

- `gguf_embedded`

`gguf_embedded` means: resolve the default chat template from the verified GGUF model metadata (the `tokenizer.chat_template` metadata exposed by the pinned runtime) and use it only if the exact pinned runtime recognizes and supports the template through its built-in implementation.

**It does not mean arbitrary Jinja execution.** Do not add a generic Jinja interpreter, embedded script execution, downloaded template code, custom runtime plugin or arbitrary template evaluator. Treat template metadata as untrusted input even when it comes from a hash-verified model. Resolve it to a supported built-in handler; if missing, ambiguous, unknown or unsupported, reject the pack for production activation with a specific fail-closed error. Never silently fall back to `chatml` or another template.

Record exact template resolution evidence against `ggml-org/llama.cpp` tag `v1.2.0`:

- `llama_model_chat_template` metadata retrieval in `include/llama.h`;
- template detection and built-in handlers in `src/llama-chat.cpp`;
- the pinned release's actual supported handlers and system-role behaviour.

The pinned source shows a predefined handler/detection path rather than a general Jinja interpreter. Gemma's handler merges a system message into the first user message; it does not treat Gemma as having a native independent system role. Mistral/Phi acceptance is conditional on the exact model architecture/operator support and the exact embedded template being recognized by this pinned runtime. Do not claim every Phi or Mistral variant is compatible.

Official pinned-source references:
- https://github.com/ggml-org/llama.cpp/blob/v1.2.0/include/llama.h
- https://github.com/ggml-org/llama.cpp/blob/v1.2.0/src/llama-chat.cpp
- https://github.com/ggml-org/llama.cpp/wiki/Templates-supported-by-llama_chat_apply_template

### 5.2 Required `behaviorProfile` for LLM entries only

Add a required `behaviorProfile` object under `LLMModelMetadata` (never under SpeechModelMetadata). The profile must be closed (`additionalProperties: false`) and machine validated.

Required conceptual fields:

- `profileVersion` — versioned profile format;
- `systemInstructionMode` — one of `NATIVE_SYSTEM_ROLE`, `MERGE_INTO_FIRST_USER`, `UNSUPPORTED`;
- `stopTokens` — a typed object containing tokenizer-specific integer `tokenIds`; do not store arbitrary unvalidated textual token spellings as executable instructions;
- `samplingDefaults` — bounded numeric defaults supported by the pinned runtime, at minimum `temperature`, `topP`, `topK` and `repeatPenalty`.

Define explicit JSON Schema ranges based on the sampler capabilities in the pinned `llama.cpp v1.2.0` source and the app's safe limits. Use `additionalProperties: false`, required fields, numeric bounds, unique token IDs and clear validation errors. Do not invent model-specific values: derive the initial three profiles from the exact model/tokenizer artifacts and official model/runtime evidence, then test them.

`stopTokens.tokenIds` must be checked against the model tokenizer vocabulary and valid model termination semantics. An empty list is allowed only when the pinned runtime's verified native EOS/end-of-turn handling is sufficient and the evidence explains why. Reject out-of-vocabulary, duplicate or incompatible IDs.

`systemInstructionMode` semantics:

- `NATIVE_SYSTEM_ROLE`: the exact runtime/template handles the system role natively;
- `MERGE_INTO_FIRST_USER`: a deterministic, tested adapter/runtime path places the system instruction into the first user message without loss or duplication (use for the current Gemma profile as verified by pinned runtime behaviour);
- `UNSUPPORTED`: explicit fail-closed metadata. An `UNSUPPORTED` profile must not be promoted as an ACTIVE default for the app's writing modes unless an already-approved deterministic adapter is documented and tested. Do not invent such an adapter in this change.

Sampling precedence:

1. Any existing explicit Writing Mode/runtime-specific parameter has precedence.
2. `behaviorProfile.samplingDefaults` supplies model-specific defaults only where the existing mode/runtime configuration does not explicitly set a value.
3. App-level safe limits clamp the final values.

The profile must never override existing context-length, output-token, memory, thermal, cancellation or single-resident limits. Do not add sampling fields to CTR-09 or change CTR-06/CTR-07/CTR-09 contracts in this CR.

### 5.3 Signed `slotDefaults` map

Add a required `slotDefaults` object at the root of `ModelCataloguePayload`, inside the already signed `payloadBase64Url` payload. It must contain exactly:

- `ai_quick`: a `packId`;
- `ai_balanced`: a `packId`;
- `ai_advanced`: a `packId`.

No other keys, no missing slot and no null/empty values.

Add strict semantic validation (beyond basic JSON Schema) ensuring for each slot:

1. exactly one matching LLM entry exists for the referenced `packId`;
2. its `targetSlot` equals the slot key;
3. its `releaseStatus` is `ACTIVE` and it is eligible for the production channel;
4. its runtime/schema/app version, ABI, RAM and licence requirements are satisfied;
5. no pack is mapped to multiple slots unless the existing design explicitly permits that (default assumption: one pack maps to one slot);
6. all three slot mappings are complete and deterministic.

The initial mapping must reference the existing three initial pack IDs from approved G01 v1.0.6 without changing their artifacts, commits, byte sizes, SHA-256 digests, licences or template labels.

A catalogue default-map change must increment `catalogueVersion`, be signed by the existing Ed25519 publisher key held only in external KMS/CI, and pass rollback/revocation checks. The signature must cover the complete `slotDefaults`, `behaviorProfile` and all other payload fields.

### 5.4 Schema versioning and client compatibility

Bump the **ModelCataloguePayload schema** `$id` from `1.1.0` to `1.2.0`. Increment `minClientSchemaVersion` to the next supported integer (current baseline fixtures use `1`, so use `2` for this new client capability unless a verified source registry shows another established mapping). Define the matching client-supported schema constant required by P14.

Do **not** change `CTR-04 v1.1.0` envelope fields/version merely because the signed payload schema changed; the envelope format remains the same and signs the entire payload. Do not alter any CTR-01–CTR-10 schema in this change. Old clients that do not support the new payload schema must reject catalogues whose `minClientSchemaVersion` is higher than their supported version, with a clear compatibility error.

## 6. P06 document updates and Model Pack Admission Checklist

Make only the following directly related changes in existing P06 design files:

1. `P06_MODEL_REGISTRY_SCHEMA.json` — §5 schema update.
2. `P06_MODEL_CATALOGUE_AND_SIGNING.md` — signed `slotDefaults`, behaviour profile, schema/client compatibility and catalogue promotion rules.
3. `P06_RUNTIME_ABSTRACTION_AND_SLOT_RULES.md` — D07-A/D07-B split, three immutable slot IDs, one-resident lifecycle, initial defaults versus owner-managed mapping, and no-silent-replacement rules.
4. `P06_LOCAL_LLM_ARCHITECTURE.md` — runtime template resolution and behaviour-profile consumption; preserve `llama.cpp v1.2.0` and the current architecture.
5. `P06_MODEL_LICENCE_GOVERNANCE.md` — apply the same licence/attribution/admission rules to every future pack; retain all current Qwen/Gemma facts and restrictions.
6. `P06_DOWNLOAD_INSTALL_STATE_MACHINE.md` — clarify catalogue update, explicit user download, post-verification auto-registration, health-check, atomic switch and rollback. Do not alter D10 Wi-Fi/mobile-data consent or the existing install lifecycle.

Add a `Model Pack Admission Checklist` to the existing P06 catalogue/licence governance documents. Every candidate pack must have evidence for:

1. legal licence, commercial redistribution permission, attribution, notice and prohibited-use obligations;
2. immutable upstream repository revision/commit, exact artifact filename, format, byte size and SHA-256;
3. valid GGUF structure and data-only payload (no executable content);
4. architecture, tensor/operator and quantization compatibility with the pinned `llama.cpp v1.2.0` and supported device ABIs;
5. tokenizer identity/vocabulary and embedded template resolution;
6. `behaviorProfile` correctness: system instruction mode, stop-token IDs and sampling bounds;
7. minimum/peak RAM, context length, storage, thermal and device compatibility evidence (P09/P16 where applicable);
8. English, Bengali and Bengali-English/code-switch quality checks and the project's relevant writing-mode regression suite;
9. install/load/16-token health check, cancellation, unload-before-load, single-resident, rollback and existing-model preservation;
10. catalogue schema/client compatibility, Ed25519 signing, immutable release record and monotonic versioning;
11. P14 verification/download evidence, P16 runtime evidence, P21 QA evidence and explicit P22 owner-authorized promotion.

A pack cannot reach `PROMOTION_READY` or `ACTIVE` until all applicable gates pass. `ACTIVE` is required for production `slotDefaults`.

## 7. P07 security, privacy and release-gate updates

Update only the relevant existing P07 documents:

- `P07_THREAT_MODEL.md`;
- `P07_TEST_AND_DEVICE_MATRIX.md`;
- `P07_RELEASE_AND_MAINTENANCE_GATES.md`.

Extend existing threat coverage rather than creating a new security architecture:

- Extend the existing catalogue-signing threat (`THR-12`) to cover unauthorized/tampered `slotDefaults` and `behaviorProfile` fields. Verify the signed payload binds all fields and reject an invalid signature/rollback.
- Extend the existing executable/model-injection threat (`THR-13`) to cover malformed or unsupported GGUF template metadata and malicious/unexpected behaviour metadata. State explicitly that arbitrary Jinja is never executed and unsupported templates fail closed.
- Extend the existing LLM resource/OOM threat (`THR-16`) to cover extreme/out-of-range sampling settings, invalid stop-token IDs, excessive output/context limits and profile mismatch.
- Preserve all existing threat IDs, risk classifications and controls unless evidence requires a justified update. Do not weaken existing mitigations or disguise mandatory controls as residual risks.

Add uniquely numbered security/contract test cases using the next available IDs (do not renumber existing tests) for:

1. valid signed catalogue with all three slot defaults;
2. missing slot, unknown `packId`, wrong `targetSlot`, non-ACTIVE pack, duplicate assignment and incomplete mapping;
3. tampered `slotDefaults` or `behaviorProfile` signature rejection;
4. valid supported embedded template acceptance;
5. missing/unknown/unsupported embedded template rejection, with no `chatml` fallback and no Jinja/script execution;
6. model/template/runtime mismatch rejection;
7. invalid `systemInstructionMode` or mismatch with actual pinned handler;
8. invalid/out-of-vocabulary/duplicate stop-token IDs;
9. temperature/topP/topK/repeatPenalty outside schema/runtime bounds;
10. Gemma system instruction is merged once into the first user message under the pinned Gemma handler, with no lost/duplicated instruction;
11. catalogue default-map update does not silently download, delete, replace or auto-load a model and does not change the user's explicit active selection;
12. successful explicit user download still verifies, installs and automatically registers/connects the pack without an API key;
13. failed health check preserves the old installed/active pack and rolls back staging;
14. the one-resident-in-RAM invariant remains enforced through model switches.

Update release gates so every new default mapping/model pack has P14/P16/P21 evidence and P22 explicit owner promotion authorization. Existing P09 device evidence remains required wherever model RAM/architecture/device claims need it.

## 8. Minimal cross-document and prompt propagation

Search the current G01 documents for hard-coded claims that Gemma-2-2B-it is permanently the `ai_advanced` model. Rephrase only those statements that incorrectly describe it as immutable, distinguishing:

- Gemma-2-2B-it remains the **initial current default pack**;
- the `ai_advanced` slot itself is permanent;
- future default packs are owner-managed through the signed catalogue;
- Gemma-specific legal gates apply when the selected pack is Gemma, not to unrelated future packs.

At minimum inspect P00 RTM references, P03 screen/UX references, P06 slot/licence docs and P07 QA/release references. Do not remove current initial model evidence, artifact hashes, legal conditions or Qwen2.5-3B commercial exclusion.

Update only the affected atomic prompts in the 24-Prompt Package:

- `P06` — design/schema/admission requirements;
- `P07` — threat/test/release requirements;
- `P14` — signed catalogue `slotDefaults`, `behaviorProfile`, model-pack admission and publisher workflow;
- `P16` — embedded-template resolution, system-role adaptation, stop-token/sampling profile and runtime fail-closed behaviour;
- `P22` — owner-authorized catalogue/model promotion and release evidence.

Keep all 24 prompt IDs, sequence, group assignments, scope and ownership unchanged. All other 19 prompt files must remain byte-for-byte identical. Do not rewrite the prompts or add new prompts. Update only the prompt package README, changelog, index/manifest/checksums and targeted acceptance clauses. Target prompt package version: `v2.2.1`.

Do not change Architecture v3.1.0, Master Prompt v2.0.3, G01 Work Order v1.0.3, P08/P09 technical choices, CTR-01–CTR-10, D06/TD-11 runtime pin, or the original sequential G01–G09 approval order.

## 9. Required validation

Run real machine validation; do not rely on prose claims.

### Schema/contract tests

- Current three initial LLM entries validate with populated `behaviorProfile` and unchanged artifact identity.
- Speech model entries remain valid and do not acquire LLM-only fields.
- All LLM entries require `behaviorProfile`.
- `chatTemplateFormat` accepts only the original three values plus `gguf_embedded`.
- `slotDefaults` requires exactly the three known slot keys.
- Semantic cross-reference validation confirms every default points to one matching ACTIVE LLM entry for the same slot.
- Unknown fields are rejected.
- `CTR-04 v1.1.0` envelope tests remain unchanged and still sign/verify the entire payload.
- Old client schema version rejects a payload requiring schema version 2; new supported client version accepts valid schema 1.2.0 payload.

### Runtime-source and template tests

Use the exact pinned `llama.cpp v1.2.0` source/tag. Record commit SHA and exact source locations. Verify template retrieval, supported-template detection, unknown-template rejection and the Gemma system-message handling described above. Do not claim the runtime executes arbitrary Jinja. Provide positive and negative fixtures for ChatML, Gemma, Llama 3 and at least one supported `gguf_embedded` Mistral/Phi template only if the exact v1.2.0 source recognizes it. If a family/model is not supported by the pinned architecture/operator set, reject it and document why.

### Behaviour-profile tests

- Validate each initial model's actual stop token IDs against its exact tokenizer vocabulary and end-of-turn behavior.
- Verify the actual Gemma system-role mapping.
- Validate per-model sampling defaults and reject unsafe values.
- Verify model defaults do not override existing Writing Mode-specific behavior or app safety clamps.
- Verify context/output/RAM/thermal/cancellation caps remain unchanged.

### Model admission and lifecycle tests

- Verify the checklist covers licence, immutable revision, hash, size, architecture/operator, template, behaviour profile, RAM/device, quality, health, catalogue signature and Owner promotion.
- Verify in-app download remains user initiated and D10 compliant.
- Verify installed model auto-registration/connection needs no API key.
- Verify no model payload can contain executable content.
- Verify no silent update/replacement/download and old pack preservation.

### Cross-document tests

- P01 D07/TD-12, P06 schema/catalogue/runtime/licence, P07 threat/test/release, P03 UI references and P14/P16/P22 prompts agree.
- Initial model IDs, commits, exact sizes, SHA-256, quantization and licences are unchanged.
- P01 D06/TD-11 `llama.cpp v1.2.0` is unchanged.
- 19 modules M01–M19, 24 prompt IDs P00–P23 and nine sequential groups G01–G09 remain unchanged.
- No parallel execution wording or parallel DAG is introduced.
- All manifests, bundle files, SHA256SUMS and zip CRCs pass.

Record exact command, tool/runtime version, timestamp, exit code and raw output for each test. If a runtime/device test cannot run, record `NOT RUN` or `BLOCKED`; never fabricate a pass.

## 10. Required outputs

Produce:

1. `CR-P01-D07-TD12-001_v1.0.0.md` — complete, versioned decision change record and impact map.
2. Updated P01 decision register/TD-12 documents with a changelog entry and versioned D07-A/D07-B wording.
3. Updated P06/P07 design documents and required cross-references.
4. Updated 24-Prompt Package `Local_Voice_24_Prompt_Quality_Assured_v2.2.1.zip`, with only P06/P07/P14/P16/P22 prompt content changed; prove all other 19 prompt files are byte-identical.
5. `Local_Voice_G01_Design_Foundation_v1.1.0.zip` with rebuilt P07 final design baseline bundle, exact manifest and SHA256SUMS.
6. A file-by-file change register, preserved-invariants report, schema/fixture test report, template/runtime compatibility evidence, Model Pack Admission Checklist and final Completion Report.

Do not create any G02–G09 ZIP, implementation code, APK/AAB, new runtime or parallel launch package.

## 11. Hard preservation rules

The following must remain unchanged:

- 19 engineering modules M01–M19;
- 24 prompt IDs P00–P23 and their ownership/group allocation;
- nine sequential groups G01–G09 and their original predecessor/approval rules;
- Architecture v3.1.0 and Master Operating Prompt v2.0.3;
- all decisions other than the approved D07/TD-12 scope;
- three slot IDs and one-resident-RAM invariant;
- current three initial default packs and all immutable artifact details;
- `llama.cpp v1.2.0` and D06/TD-11;
- no API key for downloaded local models;
- in-app user-initiated download, verified automatic registration, D10 network confirmation, atomic rollback;
- Qwen2.5-3B non-commercial restriction and all current Gemma legal controls;
- all existing CTR-01–CTR-10 schemas and hashes;
- no new Module, Feature, service, admin UI, inference proxy, second runtime, dynamic executable download or arbitrary template interpreter.

Any additional change not listed above requires a separate Owner Change Request and is out of scope.

## 12. Completion and handoff

The Agent must not self-approve the changed G01 or prompt package. Submit them as `READY_FOR_INDEPENDENT_REVIEW` only after all required design/schema/package tests pass and all source/hash evidence is present.

If any required source, runtime evidence or owner-dependent item is missing, report `BLOCKED` with the exact reason. Do not mark the change complete by merely creating documents.

The next development group remains **G02 only after the new G01 v1.1.0 is independently approved**. G03–G09 remain blocked by the original sequential workflow until each immediate predecessor/group gate is independently approved.

**Start by verifying source ZIP hashes, reading the complete P01/P06/P07/Architecture/Prompt sources, and preparing the exact file-level change plan. Then execute only this Change Request.**
