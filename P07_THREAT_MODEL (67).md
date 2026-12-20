# P07 — Comprehensive Security Threat Model (`M01–M19`, `B08`)

**Authority:** Implements `P01` locked decisions (`D01–D15`, `TD-01..TD-15`) and `CTR-01..CTR-10` (including `CTR-04 v1.1.0` Protected Header Authentication).

## 1. Security Objectives
- **`OBJ-01` Explicit User Consent:** Zero background microphone recording, zero silent cloud AI fallback, zero autonomous Send/Submit/Purchase/Execute.
- **`OBJ-02` Confidentiality at Rest & in Transit:** Hardware-backed AES-256-GCM wrapping for BYOK secrets; zero audio/transcript/key persistence in backups, logs, telemetry, or crash reports; TLS 1.2+ for public endpoints with zero cross-origin credential redirects.
- **`OBJ-03` Password & Sensitive Field Isolation:** Zero dictation, AI rewrite, History logging, or snippet capture on password/PIN/OTP fields.
- **`OBJ-04` Data-Only Supply-Chain Integrity:** Model weights and catalogues verified fail-closed via Ed25519 Protected Header (`CTR-04 v1.1.0`), SHA-256, exact size, and executable magic-byte rejection.
- **`OBJ-05` Safe Host Text Mutation:** Every edit binds to `editorContextId` + SHA-256 `originalSelectionHash` with explicit Preview/Apply/Cancel/Undo (`CTR-08`).

## 2. Protected Assets
- **`AST-01`** Transient user raw PCM audio (`noBackupFilesDir/audio_tmp/*.pcm`)
- **`AST-02`** Spoken transcripts, host selected text, and rewritten drafts
- **`AST-03`** User-entered BYOK API keys and custom endpoint configs
- **`AST-04`** Opt-in History DB, Personal Dictionary, Snippets, Custom Modes (`M16, M17`)
- **`AST-05`** Microphone hardware & active `microphone` Foreground Service token
- **`AST-06`** Target application text buffer via Android `InputConnection`
- **`AST-07`** Ed25519 catalogue signing private keys (external KMS/CI only; never shipped)
- **`AST-08`** Downloaded Whisper & Local LLM weights (`noBackupFilesDir/models/`)
- **`AST-09`** User clipboard buffer (explicit manual Copy only)
- **`AST-10`** Signed APK/AAB toolchain & third-party dependencies (`M01, M19`)

## 3. Threat Actors
- **`ACT-01` Co-installed Malicious App:** Attempts background screenshot/clipboard sniffing, backup extraction, IPC tampering, or IME spoofing.
- **`ACT-02` Hostile / Buggy Target App (`InputConnection`):** Changes input context mid-decode or declares deceptive `EditorInfo` flags.
- **`ACT-03` Network Attacker / Compromised CDN / DNS Rebinding Server:** Attempts MitM downgrade, HTTP header smuggling, redirect credential capture, SSRF against local metadata/LAN, or feeding trojanized `.so`/`.bin`/`.gguf` models.
- **`ACT-04` Prompt-Injection / Untrusted Import Author:** Injects instruction overrides into dictated/selected text or crafts malicious `CTR-09` custom mode files.
- **`ACT-05` Supply-Chain / Rooted Device Adversary:** Compromises dynamic dependencies or inspects rooted user-space RAM.

## 4. Trust Boundaries
- **`TB-1`** Android `InputMethodService` (`LocalVoiceImeService`) <-> Caller App `InputConnection` / `EditorInfo`
- **`TB-2`** Android OS Audio Subsystem / Microphone Hardware <-> `M06` (`MicrophoneForegroundService` + `MicBridgeActivity`)
- **`TB-3`** Android App Private Sandbox (`noBackupFilesDir` / `AndroidKeyStore`) <-> Untrusted OS/ADB/External Storage
- **`TB-4`** Public CDN (`HTTPS`) <-> `M09` Catalogue Verifier & Staging Storage
- **`TB-5`** Device (`M14` BYOK Adapter) <-> External Cloud BYOK (`HTTPS`) or Local LAN (`ollama_lan`)
- **`TB-6`** OS Shared Boundaries (Clipboard, Backup Agent, Notification Shade, Intents)
- **`TB-7`** CI/CD Publisher KMS, Gradle Toolchain, & Play Signing Supply Chain

## 5. Attack Surfaces (Covering All 21 Security Domains)
1. Microphone capture & FGS lifecycle | 2. IME `InputConnection` & focus binding | 3. Sensitive/password fields | 4. Local Room/DataStore storage | 5. Keystore & BYOK secret protection | 6. Clipboard exposure | 7. Backup & restore (`allowBackup`) | 8. Runtime permission management & revocation | 9. Public HTTPS BYOK transport & redirects | 10. Custom HTTPS & LAN Ollama SSRF/DNS | 11. HTTP header ambiguity & response bounding | 12. Model catalogue Ed25519 envelope & rollback | 13. Model binary payload execution risk (`.so`/`.dex`/`.apk`) | 14. Resumable download & storage/swap atomicity | 15. AI prompt injection & irreversible actions | 16. Local LLM JNI memory/OOM/thermal DoS | 17. App logging & crash dump leaks | 18. Telemetry & diagnostics leakage | 19. Custom writing mode (`CTR-09`) JSON import | 20. Gradle dependencies & SBOM supply chain | 21. Rooted runtime RAM & third-party BYOK cloud retention.

## 6. ASCII Data Flow Diagrams & DFD-to-Threat Traceability

```text
[DFD-1: Dictation & IME Safe Edit]
User Mic ──(TB-2: AudioRecord)──▶ M06 FGS ──(noBackupFilesDir/audio_tmp/*.pcm)──▶ M11 Whisper
                                                                                         │
Target App InputConnection ◀──(TB-1: CTR-08 Preview/Apply)── M12/M15 ◀──(CTR-05)─────────┘
[Traces: THR-01, THR-02, THR-03, THR-08, THR-17]

[DFD-2: Signed Catalogue & Model Install]
External KMS (AST-07) ─▶ CDN (TB-4: HTTPS) ─▶ M09 Pre-Parse Verify (CTR-04 v1.1.0 + JCS + Ed25519)
                                                     │
                                                     ▼ (SHA-256 + Size + Magic Bytes, zero ELF/DEX)
                                      models_staging/*.part ─(Atomic Swap)─▶ noBackupFilesDir/models/
[Traces: THR-11, THR-12, THR-13, THR-14]

[DFD-3: AI Transform Routing (Local vs BYOK)]
CTR-06 (AI == ON) ─┬─(LOCAL_LLM)──▶ M13 Mutex (1 Resident Slot, llama.cpp v1.2.0) ──▶ CTR-07
                   └─(BYOK)───────▶ M04 Keystore Unwrap ─▶ M14 OkHttp (No Redirect, SSRF Check, TB-5) ─▶ Provider
[Traces: THR-09, THR-10, THR-11, THR-15, THR-16, THR-21]

[DFD-4: Secrets, History, Clipboard & Logs]
User Input ─┬─(Opt-In Only)──▶ Room History DB (M17, 30d purge)
            ├─(Explicit Copy)─▶ Android Clipboard (TB-6)
            ├─(CTR-09)────────▶ Schema Validator ─▶ Modes DB
            └─(Errors)────────▶ Secret/Content Redactor ─▶ Crash/Log Sink (Telemetry OFF default)
[Traces: THR-04, THR-05, THR-06, THR-07, THR-17, THR-18, THR-19, THR-20]
```

## 7. Complete Threat Matrix (15 Required Elements Across All 21 Security Surfaces)

| Threat ID | Area / DFD | Trust Boundary | Threat Scenario & Actor | Likelihood | Impact | Risk Rating | Mandatory Mitigation Controls | Residual Risk | Status & Rationale | Owner | Verification Evidence Target | Acceptance Criteria |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `THR-01` | Mic & FGS (`DFD-1`) | `TB-2` | Hidden background recording or auto-restart past 5m (`ACT-01/Bug`) | Low | Critical | High | `CTR-01` tap gate, visible `microphone` FGS notification, `MicBridgeActivity` fallback, hard `300s` stop (`INV-05`) | Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P13 (M06)` | `AUD-T01..T05`, `SEC-T01` | `0` auto-restarts; OS mic indicator stops at 300s |
| `THR-02` | IME `InputConnection` (`DFD-1`) | `TB-1` | Stale focus or spoofed target receives wrong text (`ACT-02`) | Med | High | High | Bind `CTR-08` to `editorContextId` + SHA-256 `originalSelectionHash`; revalidate on Apply (`M12`) | Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P12 (M12)` | `QA-01`, `SEC-T02` | Stale context returns `ERR_INPUT_CONNECTION_STALE` + safe Copy fallback |
| `THR-03` | Password Fields (`DFD-1`) | `TB-1` | Voice/AI/History captures passwords or OTPs (`ACT-02`) | Med | Critical | Critical | Check `EditorInfo` password/visible-password/web-password bits; block capture, History & Snippets | Very Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P12, P19, P20` | `QA-01`, `SEC-T03` | `100%` block on standard + custom password `EditorInfo` variations |
| `THR-04` | Local Storage (`DFD-4`) | `TB-3` | Plaintext temp audio or unopted History left on disk (`ACT-01`) | Med | High | High | Audio in `noBackupFilesDir/audio_tmp/` deleted in `finally` + startup sweep; History `OFF` default + 30d purge | Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P13, P20` | `AUD-T06`, `SEC-T04` | `0` leftover `.pcm` after stop/cancel/crash restart |
| `THR-05` | Keystore & Secrets (`DFD-4`) | `TB-3` | API keys extracted from `SharedPreferences` or storage (`ACT-01`) | Med | Critical | Critical | Keystore `AES/GCM/NoPadding` MasterKey wraps BYOK DEK (`M04`); zero plaintext disk keys (`TD-06`) | Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P11 (M04)` | `SEC-T05` | Decompiled storage inspection reveals `0` plaintext keys |
| `THR-06` | Clipboard Exposure (`DFD-4`) | `TB-6` | OS clipboard read by background app after Copy (`ACT-01`) | Med | Med | Med | Zero automatic clipboard write (`INV-11`); tag manual Copy with `ClipDescription.EXTRA_IS_SENSITIVE` on API 33+ | **Med** | **`OPEN_RESIDUAL_RISK`** *(Requires `SEC-T06` gate PASS first; post-control platform residual risk requires Owner acceptance — see §8)* | `P12, P18` | `SEC-T06` | `0` auto-copies; Android 13+ preview masks copied draft |
| `THR-07` | Backup & Restore (`DFD-4`) | `TB-6` | Cloud/ADB backup copies BYOK ciphertext, `.pcm`, or models (`ACT-01`) | Med | High | High | `android:allowBackup="false"`, explicit `<full-backup-content>` & `<data-extraction-rules>` exclusions, `noBackupFilesDir` | Very Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P08, P11` | `SEC-T07` | `bmgr backupnow` / restore test transfers `0` keys/models/audio |
| `THR-08` | Permission Revocation (`DFD-1`) | `TB-2` | Mid-recording `RECORD_AUDIO` revoke leaves dangling mic/PCM (`ACT-02`) | Low | High | Med | Immediate `SecurityException` handler stops `AudioRecord`, deletes `.pcm`, moves to `PERMISSION_REQUIRED` | Very Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P13 (M06)` | `AUD-T08`, `SEC-T08` | `< 100 ms` mic release & `0` `.pcm` remaining on revoke |
| `THR-09` | Network TLS & Redirects (`DFD-3`) | `TB-5` | `302` redirect or weak TLS steals Bearer/API key (`ACT-03`) | Med | Critical | Critical | Enforce TLS `1.2+` on all public BYOK; `followRedirects=false` & `followSslRedirects=false` (`M14`) | Very Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P17 (M14)` | `QA-04`, `SEC-T09` | Mock `302` drops connection with `ERR_HTTP_REDIRECT_BLOCKED` & zero auth resend |
| `THR-10` | SSRF & DNS Rebinding (`DFD-3`) | `TB-5` | `custom_https` hits `169.254.169.254` / LAN; `ollama_lan` hits public HTTP (`ACT-03`) | Med | High | High | Pre-connect DNS resolution IP classifier (`M14`) enforces inverse RFC 1918 vs public SSRF gates | Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P17 (M14)` | `QA-04`, `SEC-T10` | Private IP blocked on `custom_https`; public IP blocked on `http://` Ollama |
| `THR-11` | HTTP & JSON Ambiguity (`DFD-2/3`) | `TB-4/5` | Duplicate JSON keys or HTTP headers spoof `kid` / framing (`ACT-03`) | Med | High | High | Reject duplicate HTTP framing/security headers & duplicate JSON keys pre-parse (`TD-06`, `validate_contracts.py`) | Very Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P14, P17` | `SEC-T11` | Duplicate `"kid"` or duplicate `Content-Length` rejected 100% |
| `THR-12` | Catalogue Signing Bypass (`DFD-2`) | `TB-4` | `alg=none`/`HS256` swap, unauthenticated header edit, key rollback (`ACT-03`) | Med | Critical | Critical | `CTR-04 v1.1.0` signs `BASE64URL(JCS(protectedHeader)) + "." + BASE64URL(JCS(payload))`; `["ED25519"]` allowlist; post-verify revocation (`TD-06`) | Very Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P14 (M08/M09)` | `CTR-04` suite, `SEC-T12` | Any `alg`, `kid`, or `payload` bit flip fails Tink `verify()` pre-parse |
| `THR-13` | Executable Model Injection (`DFD-2`) | `TB-4` | Trojan `.so`/`.dex`/`.apk` shipped through model CDN (`ACT-03`) | Low | Critical | High | `P06_MODEL_REGISTRY_SCHEMA` enforces `.bin/.gguf`; `M09` rejects ELF/ZIP/DEX magic bytes & non-GGUF/GGML headers; no exec bits | Very Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P14 (M09)` | `QA-03`, `SEC-T13` | ELF/ZIP/DEX payload fails `VERIFYING` (`ERR_MODEL_EXECUTABLE_PAYLOAD`) |
| `THR-14` | Staging & Atomic Swap (`DFD-2`) | `TB-3` | Partial corrupt weight overwrites working slot (`ACT-03/Net`) | Med | Med | Med | Isolated staging `.part`, `2x + 150 MB` storage check, streaming SHA-256, `HEALTH_CHECK` before pointer swap | Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P14 (M09)` | `QA-03`, `SEC-T14` | Corrupted download preserves prior `ACTIVE` model unharmed |
| `THR-15` | Prompt Injection & Auto-Send (`DFD-3`) | `TB-1` | Crafted selected text triggers autonomous send/action (`ACT-04`) | High | High | High | Text-only `CTR-07 -> CTR-08`; zero tools/executors/UI automation; `requiresUserConfirm = true` constant | Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P12, P18` | `QA-05`, `SEC-T15` | Zero autonomous `performEditorAction(SEND)` or intent launches |
| `THR-16` | LLM Memory / OOM DoS (`DFD-3`) | `TB-3` | Dual slot load or huge prompt crashes IME process (`ACT-04`) | Med | High | High | Mutex 1-resident-LLM (`INV-08`), pre-load `availMem` check, `< 6 GB` Whisper unload, bounded `n_ctx`/timeout | Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P16 (M13)` | `QA-04`, `SEC-T16` | Switching slots keeps native heap bounded; insufficient RAM refuses cleanly |
| `THR-17` | Logs & Crash Reports (`DFD-4`) | `TB-3` | API keys, audio paths, or user transcripts hit `Logcat`/crash dump (`ACT-01`) | Med | Critical | Critical | Custom Log/Error redactor (`M04/M14/M18`); OkHttp logs headers redacted; crash handler strips text/env | Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P11, P17, P20` | `QA-05`, `SEC-T17` | Automated secret/canary-text grep over release logs = `0` hits |
| `THR-18` | Telemetry Egress (`DFD-4`) | `TB-3` | Opt-out telemetry leaks transcripts or activates silently (`ACT-05`) | Low | Critical | High | `telemetryEnabled = false` immutable default; `CTR-10` live status; schema whitelist excludes all text/audio/keys | Very Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P20 (M17)` | `QA-05`, `SEC-T18` | Network capture with default settings shows `0` analytics packets |
| `THR-19` | Custom Mode Import (`DFD-4`) | `TB-3` | Imported mode JSON contains script/webhook keys (`ACT-04`) | Med | Med | Med | Strict `CTR-09` closed schema (`additionalProperties: false`), `2000` char bound, text-only fields | Very Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P19 (M16)` | `CTR-09` suite, `SEC-T19` | Import with `webhookUrl` fails `ERR_MODE_SCHEMA_REJECTED` |
| `THR-20` | Build Supply Chain (`TB-7`) | `TB-7` | Compromised `+` dynamic version or malicious Gradle plugin (`ACT-05`) | Low | Critical | High | Version catalog pinned (`TD-02`), zero `+` deps, CycloneDX SBOM, `16 KB` ELF check, reproducible `P23` manifest | Low | **`DESIGN_MITIGATED_PENDING_TEST`** | `P08, P22, P23` | `QA-06`, `SEC-T20` | Gradle scan confirms `0` `+` ranges & `0` Critical CVEs |
| `THR-21` *(Parent Group -> `THR-21A` + `THR-21B`)* | Root RAM & External BYOK (`DFD-3`) | `TB-3/5` | Grouped parent surface decomposing strictly into `THR-21A` (kernel RAM) & `THR-21B` (external vendor retention) — **NOT double-counted** | Low–Med | High | Med | See §8 sub-IDs `THR-21A` & `THR-21B` for mandatory controls & gates | **Med** | **`PARENT_GROUP -> THR-21A + THR-21B`** *(Exact active `OPEN_RESIDUAL_RISK` count across P07 = `3`: `THR-06`, `THR-21A`, `THR-21B`)* | `P07, P20` | `SEC-T21A, SEC-T21B` | Verified disclosure visible before enabling BYOK; native buffers wiped on finish |

## 8. Detailed Governance for `OPEN_RESIDUAL_RISK` Items (`THR-06`, `THR-21A`, `THR-21B`)

> **Defect vs. Residual Risk & Parent/Child Traceability Rule (`ISS-025`):**
> 1. Unimplemented or failing software controls (`auto-copy disabled`, `EXTRA_IS_SENSITIVE`, `native buffer zeroization`, `pre-BYOK disclosure`) are **Mandatory Pre-Release Control Gates**, NEVER disguised as residual risks.
> 2. Rows in §7 marked `DESIGN_MITIGATED_PENDING_TEST` indicate complete design specification in G01 whose Android runtime tests (`SEC-T01..SEC-T20`) are **`NOT_RUN`** in container and execute in `G02–G08` (never falsely claimed as runtime-mitigated).
> 3. Parent ID **`THR-21`** is solely a grouping header decomposing into **`THR-21A`** and **`THR-21B`**, preventing double counting (`3` total active `OPEN_RESIDUAL_RISK` entries: `THR-06`, `THR-21A`, `THR-21B`).

| Threat ID | Risk Description | Severity | Likelihood | Impact | Required Mitigation | Residual Exposure | Owner | Acceptance Authority | Downstream Agent / Stage | Required Test | Release Blocking Rule |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **`THR-06`** | User-triggered manual OS `Copy` places transcript/rewrite text onto system `ClipboardManager`, visible to foreground target apps (`API 29+`) or background apps on legacy `API 26–28`. | Medium | Medium *(manual Copy only)* | Unintended draft exposure via shared clipboard or keyboard history. | 1. Zero auto-clipboard writes (`INV-11`).<br>2. Set `EXTRA_IS_SENSITIVE = true` (`API 33+`).<br>3. Prefer `InputConnection` `commitText` (`CTR-08`). | Once user intentionally taps manual OS Copy, OS platform architecture allows focused-app read & legacy `API 26–28` clipboard listeners. | `P12 (M12)` & `P18 (M15)` | **Product Owner + Independent Security Reviewer** *(Never self-accepted by G01)* | `G04 (P12)`, `G07 (P18)`, `G08 (P21)` | `SEC-T06` *(currently `NOT_RUN`)* | **BLOCKS RELEASE IF:** (a) any automatic clipboard write occurs, (b) `EXTRA_IS_SENSITIVE` omitted on `API 33+`, OR (c) Owner declines legacy `API 26–28` residual sign-off. |
| **`THR-21A`** *(Child of `THR-21`)* | Rooted / bootloader-unlocked OS kernel (`uid=0`, `/proc/pid/mem`, Frida) inspects user-space RAM or `llama.cpp` JNI KV-cache during active session. | High | Low *(rooted/debug device)* | Transient recovery of active session draft or unwrapped BYOK key string during execution. | 1. `debuggable=false`, `allowBackup=false`.<br>2. Hardware Keystore (`TEE/StrongBox`) key wrapping.<br>3. Immediate `.pcm` purge; History/Telemetry `OFF` default.<br>4. Zeroize `CharArray`/JNI buffers post-call. | Compromised Linux kernel (`uid=0`) bypasses Android user-space cryptography & JNI isolation during live computation. | `P11 (M04)`, `P16 (M13)`, `P17 (M14)` | **Product Owner + Independent Release Reviewer** | `G02 (P08)`, `G03 (P11)`, `G06 (P16, P17)`, `G08 (P21)` | `SEC-T21A`, `SEC-T05` *(currently `NOT_RUN`)* | **BLOCKS RELEASE IF:** (a) release APK ships `debuggable=true` or plaintext key on disk, (b) transient secret/prompt buffers remain un-cleared post-call, OR (c) Owner declines residual acceptance. |
| **`THR-21B`** *(Child of `THR-21`)* | User configures cloud BYOK (`OpenAI`, `Anthropic`, `Gemini`, `DeepSeek`, `Alibaba`, `OpenRouter`, `custom_https`) and turns `AI == ON`, sending prompt text directly to third-party servers. | High *(privacy)* | Medium *(user-initiated BYOK)* | Selected text under `CTR-06` is processed/logged per user's external vendor contract. | 1. Offline local LLM default; zero company inference proxy.<br>2. `AI OFF` executes `0` network calls (`INV-07`).<br>3. Mandatory pre-save vendor disclosure (`SCR-08`).<br>4. Sensitive/password fields blocked pre-`CTR-06`. | Client TLS/Keystore controls cannot govern third-party SaaS vendor server logging/retention after decryption. | `P17 (M14)` & `P20 (M17)` | **Product Owner + Legal/Privacy Owner (`PREREQ-03`)** | `G06 (P17)`, `G07 (P20)`, `G08 (P21)`, `G09 (P22)` | `SEC-T21B`, `SEC-T03`, `QA-04` *(currently `NOT_RUN`)* | **BLOCKS RELEASE IF:** (a) BYOK sends payload with `AI == OFF`, (b) `SCR-08` disclosure absent/bypassable, (c) Privacy Policy (`PREREQ-03`) omits BYOK notice, OR (d) Owner declines sign-off. |

## CR-P01-D07-TD12-001 Amendment (v1.1.0)

- THR-12 now covers tampering of signed `slotDefaults` and `behaviorProfile`; the signature and JCS payload bind the complete catalogue.
- THR-13 now covers malformed/unsupported GGUF template metadata and malicious behavior metadata. llama.cpp v1.2.0 uses predefined handlers, never a Jinja interpreter; unknown templates fail closed.
- THR-16 now covers out-of-range sampling, invalid stop IDs, excessive output/context limits and behavior-profile mismatch. The existing one-resident and RAM limits remain mandatory.
- Add test vectors for signed map completeness/cross-reference, tamper rejection, embedded-template acceptance/rejection, Gemma system merge, stop-ID validity, sampling bounds, no-silent catalogue update and atomic health-check rollback.
- No default map or model may be promoted without P14/P16/P21 evidence and explicit P22 owner authorization.

