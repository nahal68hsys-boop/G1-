# TD-02 — Kotlin / Android Gradle Plugin / Gradle Compatibility Decision
## Controlled Technical Decision Amendment v1.0.0

**Project:** Universal AI Voice & Writing Assistant — Free Android Edition  
**Applies to:** G01 P01 — TD-02 and D03 toolchain summary  
**Decision status:** SELECTED — implementation/build validation remains a downstream gate  
**Authority:** Project Owner's explicit instruction in the current review to independently verify and decide TD-02  
**Decision date:** 2026-12-20

---

## 1. Final selected configuration

The following exact versions are selected as the G01 design baseline:

| Component | Final pin | Decision |
|---|---:|---|
| Kotlin Gradle Plugin (KGP) / Kotlin compiler | **2.5.0** | KEEP |
| Android Gradle Plugin (AGP) | **9.4.0** | CHANGE from 9.5.0 |
| Gradle Wrapper | **9.6.0** | KEEP |
| Gradle runtime JDK | **17 LTS** | KEEP |
| Android SDK Build Tools | **36.0.0** | KEEP |
| Android NDK | **28.2.13676358 (r28)** | Pin this exact revision; retain r28 family |
| Jetpack Compose Compiler Gradle Plugin | **2.5.0** | Must match Kotlin/KGP |
| Compose BOM | **2026.12.00** | Unchanged; independently controls Compose library versions |

Do not use dynamic versions (`+`, `latest.release`, version ranges) for any of these components.

## 2. Why this is the compatible intersection

### 2.1 Kotlin 2.5.0's fully supported range

JetBrains' current Kotlin Gradle Plugin compatibility table lists Kotlin/KGP 2.5.0 as fully supported with:

- Gradle **8.14–9.8.1**
- AGP **8.8.2–9.4.1**

Therefore AGP 9.5.0 is outside KGP 2.5.0's documented fully supported AGP range. The previous combination `Kotlin 2.5.0 + AGP 9.5.0 + Gradle 9.6.0` must not remain the locked baseline merely because each version separately appears in its own release notes.

### 2.2 AGP 9.4.0 requirements

Google's AGP 9.4.0 release notes state:

- Minimum/default Gradle: **9.6.0**
- JDK: **17**
- SDK Build Tools: **36.0.0**
- Default NDK revision: **28.2.13676358**
- Maximum supported Android API: **37**

The selected Gradle 9.6.0 is exactly AGP 9.4.0's required minimum and is also inside Kotlin 2.5.0's fully supported Gradle range. AGP 9.4.0 is inside Kotlin 2.5.0's fully supported AGP range. JDK and Build Tools also match the AGP 9.4.0 official requirements.

### 2.3 Built-in Kotlin integration

AGP 9.0 and later enable built-in Kotlin support by default. Do not apply `org.jetbrains.kotlin.android` / `kotlin-android` in Android modules.

For AGP 9.0 through 9.5, Google documents that AGP brings KGP 2.2.10 at runtime. Google also documents that when the top-level `plugins` block declares another Kotlin Gradle plugin—explicitly including `org.jetbrains.kotlin.plugin.compose`—at version 2.2.10 or higher, Gradle aligns KGP to that declared version. Therefore, declare the Compose compiler plugin at version 2.5.0 in the root `plugins` block and apply it to Compose modules. This selects KGP 2.5.0 while retaining AGP built-in Kotlin. Do not add a separate `org.jetbrains.kotlin.android` plugin or disable built-in Kotlin.

Kotlin 2.5.0 documentation also deprecates direct Kotlin-Android-plugin integration with AGP and recommends AGP 9.0+ built-in Kotlin support instead.

### 2.4 Compose compiler alignment

The Compose compiler has shipped with Kotlin since Kotlin 2.0.0. The Compose Compiler Gradle Plugin version must match the Kotlin version. Therefore use `org.jetbrains.kotlin.plugin.compose` **2.5.0** for every module that uses Jetpack Compose. Keep Compose BOM `2026.12.00` unchanged; it is not the Compose compiler version.

## 3. Required Gradle configuration pattern

The root `build.gradle.kts` must declare the Compose compiler plugin at the same Kotlin version. On AGP 9.0–9.5, Google's built-in Kotlin guidance says this top-level Kotlin Gradle plugin declaration aligns the KGP runtime to the declared version:

```kotlin
plugins {
    id("com.android.application") version "9.4.0" apply false
    id("com.android.library") version "9.4.0" apply false
    id("org.jetbrains.kotlin.plugin.compose") version "2.5.0" apply false
}
```

Android application module example:

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.plugin.compose")
}
```

Android library module example when it contains Compose sources:

```kotlin
plugins {
    id("com.android.library")
    id("org.jetbrains.kotlin.plugin.compose")
}
```

The Gradle wrapper must use:

```properties
distributionUrl=https\://services.gradle.org/distributions/gradle-9.6.0-bin.zip
```

Additional configuration rules:

- Do not apply `org.jetbrains.kotlin.android` or `kotlin-android` to Android modules.
- Do not set `android.builtInKotlin=false`.
- Do not add a second, conflicting KGP `buildscript` classpath or plugin alias; the root Compose compiler plugin declaration is the selected KGP version-alignment mechanism.
- Apply the Compose compiler plugin only to modules that use Compose.
- Any future change to KGP, AGP, or Gradle must re-check the complete compatibility intersection, not each release independently.

## 4. Rejected configurations

| Candidate | Decision | Reason |
|---|---|---|
| Kotlin 2.5.0 + AGP 9.5.0 + Gradle 9.6.0 | REJECT | AGP 9.5.0 is above Kotlin 2.5.0's fully supported AGP maximum (9.4.1). |
| Kotlin 2.5.0 + AGP 9.6.x + Gradle 9.9.3 | REJECT for this baseline | AGP 9.6.0's documented Gradle minimum is 9.9.3, while Kotlin 2.5.0's documented fully supported Gradle maximum is 9.8.1. Do not create a new cross-toolchain exception when a clean fully supported intersection exists. |
| AGP 8.x | REJECT | Unnecessary downgrade; AGP 9.4.0 provides built-in Kotlin and remains within Kotlin 2.5.0's supported AGP range. |
| Dynamic plugin versions | REJECT | Non-reproducible builds and uncontrolled version drift. |

## 5. Exact amendment to D03

Replace the current D03 toolchain text with:

> Pinned toolchain: Kotlin/KGP `2.5.0`, Android Gradle Plugin `9.4.0`, Gradle Wrapper `9.6.0`, JDK `17` LTS, Android SDK Build Tools `36.0.0`, Jetpack Compose Compiler Gradle Plugin `2.5.0`, Compose BOM `2026.12.00`, Android NDK `28.2.13676358` (`r28`), Room `2.8.1` (KSP), DataStore `1.2.0`, WorkManager `2.10.2`, OkHttp `5.3.2`, and Tink Java `1.24.0`. AGP built-in Kotlin support is enabled; KGP `2.5.0` is explicitly selected using the documented higher-KGP mechanism; the legacy `org.jetbrains.kotlin.android` plugin is not applied.

Keep D03's existing status `LOCKED_WITH_VALIDATION_GATE`, owner/downstream mapping, and P08 clean reproducible-build / 16 KB ELF validation gate unchanged.

## 6. Required changes to TD-02 row

Replace TD-02 with:

| Decision ID | Domain | Selected Option & Pinned Version | Rejected Alternatives | Rationale & Official Evidence |
|---|---|---|---|---|
| `TD-02` | Kotlin, AGP, Gradle & JDK | Kotlin/KGP `2.5.0`; AGP `9.4.0`; Gradle `9.6.0`; JDK `17` LTS; Build Tools `36.0.0`; NDK `28.2.13676358`; built-in Kotlin enabled; Compose Compiler Gradle Plugin `2.5.0`. | AGP `9.5.0` with KGP `2.5.0` (outside KGP's fully supported AGP range); AGP `9.6.x` with Gradle `9.9.3` (outside KGP 2.5.0's fully supported Gradle range); legacy Kotlin Android plugin; dynamic versions. | Joint compatibility intersection: Kotlin 2.5.0 supports AGP `8.8.2–9.4.1` and Gradle `8.14–9.8.1`; AGP 9.4.0 requires Gradle `9.6.0`, JDK `17`, Build Tools `36.0.0` and provides built-in Kotlin. KGP 2.5.0 is explicitly selected through Google's documented higher-KGP mechanism. Compose compiler plugin matches Kotlin 2.5.0. |

Keep TD-02's decision status `LOCKED_WITH_VALIDATION_GATE`. The downstream P08 clean reproducible build remains mandatory.

## 7. Validation required later (not claimed as completed here)

P08 / implementation must prove all of the following in the exact pinned environment:

1. `./gradlew --version` reports Gradle 9.6.0 and runs on JDK 17.
2. Gradle dependency resolution selects KGP 2.5.0, not AGP's default KGP 2.2.10.
3. No Android module applies `org.jetbrains.kotlin.android` / `kotlin-android`.
4. Every Compose module resolves `org.jetbrains.kotlin.plugin.compose` 2.5.0.
5. No dynamic versions or conflicting KGP declarations exist.
6. Clean reproducible Android build succeeds with compileSdk/targetSdk 36 and minSdk 26.
7. The existing native NDK / 16 KB ELF alignment gate remains satisfied.
8. Any KSP plugin used with Room 2.8.1 is independently pinned and verified compatible with the selected KGP and AGP; this amendment does not claim that KSP build validation has already run.

This amendment is a design-level technical decision. It does not claim that an Android build has been executed or that G01 has been approved.

## 8. Official primary sources

1. JetBrains — Configure a Gradle project / KGP compatibility matrix: https://kotlinlang.org/docs/gradle-configure-project.html
2. JetBrains — What's new in Kotlin 2.5.0 (AGP integration guidance): https://kotlinlang.org/docs/whatsnew25.html
3. Google — Android Gradle Plugin 9.4.0 release notes: https://developer.android.com/build/releases/agp-9-4-0-release-notes
4. Google — AGP built-in Kotlin / higher KGP selection guidance: https://github.com/android/skills/blob/main/build-system/agp/agp-9-upgrade/references/android/build/migrate-to-built-in-kotlin.md
5. JetBrains — Compose compiler migration guide: https://kotlinlang.org/docs/compose-compiler-migration-guide.html
6. Google — Compose Compiler Gradle Plugin setup: https://developer.android.com/develop/ui/compose/setup-compose-dependencies-and-compiler
7. Google — Android Gradle Plugin 9.0 release notes (higher KGP classpath mechanism): https://developer.android.com/build/releases/agp-9-0-0-release-notes

---

**Decision:** `Kotlin/KGP 2.5.0 + AGP 9.4.0 + Gradle 9.6.0 + JDK 17` is the selected, documented compatibility intersection for TD-02. Build validation remains a later engineering gate.
