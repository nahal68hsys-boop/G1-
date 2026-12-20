# G01 STEP 01 — TD-02 / D03 DECISION DOCUMENTATION AMENDMENT

## Goal
Update only the canonical P01 decision documents to implement the Owner-selected toolchain decision in `TD-02_Kotlin_AGP_Gradle_Compatibility_Decision_Amendment_v1.0.1.md`.

## Mandatory authoritative inputs
- `00_AUTHORITY/AGENT_GROUP_G01_DESIGN_FOUNDATION_WORK_ORDER_v1.0.3.md`
- `00_AUTHORITY/Local_Voice_Agent_Operating_Master_Prompt_v2.0.3.md`
- `00_AUTHORITY/EXTRACTED_REQUIRED_INPUTS/Local_Voice_Agent_01_Required_Inputs_v1.0.1/architecture/Universal_AI_Voice_Writing_Assistant_Free_Android_Master_Architecture_v3.1.0.md`
- `00_AUTHORITY/EXTRACTED_REQUIRED_INPUTS/Local_Voice_Agent_01_Required_Inputs_v1.0.1/prompts/Local_Voice_24_Prompt_Quality_Assured_v2.2.0.zip`
- `00_AUTHORITY/P01_D07_TD12_LLM_Model_Defaults_Controlled_Change_Request_Prompt_v1.0.0.md`
- `04_STEP_PLAN/TD-02_Kotlin_AGP_Gradle_Compatibility_Decision_Amendment_v1.0.1.md`
- Current source tree: `01_CURRENT_G01/EXTRACTED_RELEASE/Local_Voice_G01_Design_Foundation_v1.1.3/`

## Owner-selected decision (binding)
- Kotlin/KGP: 2.5.0
- AGP: 9.4.0 (replace active 9.5.0 selection)
- Gradle Wrapper: 9.6.0
- JDK: 17
- Android SDK Build Tools: 36.0.0
- NDK: 28.2.13676358
- Compose Compiler Gradle Plugin: 2.5.0
- Compose BOM: 2026.12.00 (unchanged)
- AGP built-in Kotlin stays enabled; do not apply `org.jetbrains.kotlin.android` / `kotlin-android`.

## Critical KGP alignment rule
For AGP 9.0–9.5, AGP's built-in Kotlin runtime default is KGP 2.2.10. Google's current guidance explicitly says that if the root `plugins {}` block declares another Kotlin Gradle plugin such as `org.jetbrains.kotlin.plugin.compose` at version >=2.2.10, Gradle aligns KGP to that version. Thus declare Compose plugin 2.5.0 in the root `plugins {}` block. Do NOT add a second buildscript KGP classpath in parallel; it is an alternative mechanism for projects that do not declare another Kotlin plugin in the root plugins block.

## Scope
Update only:
- `docs/P01/P01_OWNER_DECISION_REGISTER.md` (D03)
- `docs/P01/P01_TECHNICAL_DECISION_CANDIDATES.md` (TD-02)
- Add a versioned TD-02 amendment v1.0.1 under P01 evidence/docs as consistent with existing conventions.

Keep all unrelated decisions, requirements, prompt ownership, statuses, and P08 validation gate unchanged. Do not edit Architecture v3.1.0 or prompt package files.

## Explicit exclusions
- No Gradle project/build files.
- No Android source code, APK, AAB.
- No changes to P02–P07 in this step.
- No fixture repair or test rerun in this step.
- No rebuilding the release ZIP in this step.
- No G02 deliverables.

## Validation and output
Check D03 and TD-02 agree on every version; verify no active D03/TD-02 pin remains AGP 9.5.0; include official references and distinguish design decision from future build validation. Record before/after hashes for every changed file. Stop after this step and report `COMPLETE`, `PARTIALLY_COMPLETE`, or `BLOCKED`. Do not begin Step 02 without independent approval.
