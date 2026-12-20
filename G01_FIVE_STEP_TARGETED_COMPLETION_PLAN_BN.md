# G01 — Five-Step Targeted Completion Plan

## Purpose
This repository is a compact, preserved working set for closing the remaining G01 acceptance blockers. It is not a new G01 design project. Do not recreate P00–P07 or repeat completed work.

## Authority order
1. Architecture v3.1.0 and Prompt Package v2.2.0 in `00_AUTHORITY/EXTRACTED_REQUIRED_INPUTS/` are the original architecture/task-scope baselines.
2. G01 Work Order v1.0.3 and Operating Master Prompt v2.0.3 govern G01 execution and acceptance.
3. Owner-authorized D07/TD-12 change request and Prompt Package v2.2.2 govern that approved prompt amendment.
4. `01_CURRENT_G01/EXTRACTED_RELEASE/...` is the current editable G01 v1.1.3 baseline. The adjacent release ZIP is immutable reference and must not be overwritten.
5. Prompt 01–05 checkpoint archives and reports under `02_PROMPT_EVIDENCE/` are historical evidence. They are not automatically authoritative when they conflict with actual package contents.
6. Reviewer reference files are advisory only; do not apply candidate patches without reviewing them against current source.

## Five serial correction steps

### Step 1 — TD-02 / D03 decision documentation
Apply only the Owner-selected Kotlin/KGP 2.5.0 + AGP 9.4.0 + Gradle 9.6.0 + JDK 17 decision to canonical P01 documents. Use the Step 1 prompt. Do not modify application code or Gradle project files. Stop for independent review.

### Step 2 — Isolated negative fixture repair
Inspect `evidence/document-validation/test_audit_cross_documents.py`, fixture definitions and audit implementation in the editable G01 source tree. Repair only the five currently reported fixture isolation failures: AUD-FIX-04, AUD-FIX-05, AUD-FIX-08, AUD-FIX-12, AUD-FIX-20. Preserve each fixture's intended single target failure; do not hide or globally suppress AUD-17 or other checks. Provide before/after tests and negative controls. Stop for independent review.

### Step 3 — Exact pinned runtime validation
Only after Step 2 approval, execute the required validation on Python 3.11.2 and Node.js 22.24.0 exactly as pinned in the project. Run the full required suite without skip flags or selective bypasses, including full cross-document audit, all 27 fixtures, runtime policy, contract validation, bundle generator tests, and other Work Order required gates. Capture actual commands, versions, timestamps, environment, exit codes and raw logs. If the exact runtime is unavailable, BLOCK; do not substitute versions. Stop for independent review.

### Step 4 — Evidence reconciliation
Only after Step 3 approval, regenerate/reconcile all reports from the actual current execution results: FINAL_TEST_RESULTS, CROSS_DOCUMENT_AUDIT_REPORT, fixture report/results, FINAL_QUALITY_AUDIT_REPORT, readiness report, Changed Files Register, source verification, handoff and all manifests. Do not manually claim PASS. Ensure every status and count agrees with raw logs and test outputs. Stop for independent review.

### Step 5 — Final packaging
Only after Step 4 approval, regenerate the 64-file P07 bundle if and only if a source document changed; verify source-copy identity; regenerate PACKAGE_MANIFEST and SHA256SUMS; produce one final G01 release ZIP and final checkpoint. Verify exact embedded release identity, archive CRC, every checksum and every required acceptance criterion. Submit as `SUBMITTED`, not `APPROVED`. Stop; independent reviewer makes the approval decision.

## Global non-negotiable rules
- Execute one step at a time; do not start the next step without explicit Owner/reviewer approval.
- Preserve all original source files and checkpoint archives. Do not overwrite immutable references.
- Do not rerun completed stages unless a specific gate requires it; do not change unrelated content.
- Do not modify the original Architecture v3.1.0 or original Prompt Package v2.2.0.
- No Android application source, Gradle project, APK/AAB, model weights, credentials, secrets or real user data in G01.
- Never use `--skip-*`, `--no-verify`, or other bypass flags for acceptance validation.
- Never rewrite Git history or force-push.
- G01 is not approved and G02 is not authorized until the independent reviewer records formal approval and release hash.
