# G01 Five-Step Repair Repository v1.0.0

**Purpose:** Minimal working repository for completing only the remaining G01 acceptance corrections. This repository is not an approved G01 release and does not authorize G02.

## Start here
1. Read `04_STEP_PLAN/G01_FIVE_STEP_TARGETED_COMPLETION_PLAN_BN.md`.
2. Read the original Work Order and Operating Master Prompt in `00_AUTHORITY/`.
3. Read `04_STEP_PLAN/TD-02_Kotlin_AGP_Gradle_Compatibility_Decision_Amendment_v1.0.1.md`.
4. Execute only `04_STEP_PLAN/STEP_01_TD02_DECISION_UPDATE_PROMPT_v1.0.1.md` for the first step. Stop for independent review.

## Current baseline
- Editable source: `01_CURRENT_G01/EXTRACTED_RELEASE/Local_Voice_G01_Design_Foundation_v1.1.3/`
- Immutable release ZIP: `01_CURRENT_G01/Local_Voice_G01_Design_Foundation_v1.1.3.zip`
- Latest Prompt 05 checkpoint: `02_PROMPT_EVIDENCE/PROMPT_05/G01_PROMPT_05_FINAL_ACCEPTANCE_CHECKPOINT_v1.0.1.zip`
- Earlier Prompt 02/03/04 checkpoints are preserved under `02_PROMPT_EVIDENCE/` for provenance.

## Important TD-02 clarification
The previous reviewer amendment v1.0.0 is retained under `03_REVIEWER_REFERENCE/` for historical traceability. The controlling clarification is v1.0.1 in `04_STEP_PLAN/`.

For AGP 9.0–9.5, Google's current built-in Kotlin documentation says that declaring another Kotlin Gradle plugin (such as `org.jetbrains.kotlin.plugin.compose`) in the root `plugins {}` block at version 2.2.10 or higher automatically aligns KGP to that version. For this selected AGP 9.4.0 + KGP 2.5.0 combination, declare the Compose plugin at 2.5.0 in the root plugins block. Do not add a separate KGP `buildscript` classpath alongside this. See the amendment's official source links.

## What was intentionally removed
To keep this repository small, the following were excluded:
- duplicate `working/` copies of the same G01 package across correction folders;
- old intermediate releases and superseded checkpoints already represented in the preserved history archive;
- large previous sequential-finalization and one-time correction kits not needed for the five targeted corrections;
- unrelated source ZIPs and duplicate root repository snapshots;
- temporary `.new` candidate release files and duplicate archives.

The Prompt 01 historical archive (229 files), the original Required Inputs Kit, current release, latest checkpoints and source baselines are retained because they preserve provenance and critical scope/evidence.

## Integrity
See `REPOSITORY_CONTENT_MANIFEST.json` and `SHA256SUMS.txt` for file-by-file SHA-256 and size. The manifest records source origins and why each file is retained. Nested checkpoint and source ZIPs were CRC-checked before inclusion.

**Status:** G01 NOT APPROVED. G02 NOT AUTHORIZED. All five correction steps must be completed sequentially and independently reviewed.
