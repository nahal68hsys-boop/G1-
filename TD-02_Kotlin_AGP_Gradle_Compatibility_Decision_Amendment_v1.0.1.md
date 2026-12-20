# TD-02 — Kotlin / Android Gradle Plugin / Gradle Compatibility Decision
## Controlled Technical Decision Amendment v1.0.1

**Project:** Universal AI Voice & Writing Assistant — Free Android Edition  
**Applies to:** G01 P01 — D03 and TD-02  
**Decision status:** SELECTED — implementation/build validation remains a downstream gate  
**Authority:** Project Owner requested independent technical decision  
**Date:** 2026-12-20  
**Supersedes:** TD-02 Amendment v1.0.0 for the KGP-selection mechanism only.

---

## 1. Selected compatibility set

| Component | Selected pin |
|---|---:|
| Kotlin Gradle Plugin (KGP) / Kotlin compiler | **2.5.0** |
| Android Gradle Plugin (AGP) | **9.4.0** |
| Gradle Wrapper | **9.6.0** |
| Gradle runtime JDK | **17 LTS** |
| Android SDK Build Tools | **36.0.0** |
| Android NDK | **28.2.13676358** |
| Compose Compiler Gradle Plugin | **2.5.0** |
| Compose BOM | **2026.12.00** (unchanged project pin) |

AGP 9.5.0 is replaced by 9.4.0. Kotlin/KGP 2.5.0 and Gradle 9.6.0 remain unchanged.

## 2. Official compatibility evidence

JetBrains' KGP compatibility table lists KGP 2.5.0 as fully supported with AGP 8.8.2–9.4.1 and Gradle 8.14–9.8.1. Thus AGP 9.4.0 and Gradle 9.6.0 are both inside the fully supported ranges.

Google's AGP 9.4.0 release notes specify Gradle 9.6.0, JDK 17, SDK Build Tools 36.0.0, and default NDK revision 28.2.13676358.

## 3. Correct KGP 2.5.0 selection mechanism for AGP 9.4

AGP 9.4 is within the AGP 9.0–9.5 family. With built-in Kotlin enabled, AGP 9.0–9.5 brings KGP 2.2.10 at runtime by default. Google's current built-in Kotlin guidance states that when the top-level `plugins {}` block already declares another Kotlin Gradle plugin—explicit examples include `org.jetbrains.kotlin.plugin.compose`—at version 2.2.10 or higher, Gradle aligns KGP to that declared version automatically.

Therefore the selected and sufficient version-selection mechanism for this project is to declare the Compose Compiler Gradle Plugin at version 2.5.0 in the root `plugins {}` block. This selects/alines KGP 2.5.0 while retaining AGP built-in Kotlin.

**Do not add a second `buildscript` KGP classpath declaration in this configuration.** Google's `buildscript`-classpath route is an alternative for projects that do not use the Android settings plugin or another Kotlin Gradle plugin in the top-level `plugins {}` block. This project already declares the Compose plugin, so that alternative is unnecessary and would create a second version-control mechanism.

## 4. Required build-script pattern (future implementation only)

Root `build.gradle.kts`:

```kotlin
plugins {
    id("com.android.application") version "9.4.0" apply false
    id("com.android.library") version "9.4.0" apply false
    id("org.jetbrains.kotlin.plugin.compose") version "2.5.0" apply false
}
```

For each Android module that uses Compose:

```kotlin
plugins {
    id("com.android.application") // or com.android.library
    id("org.jetbrains.kotlin.plugin.compose")
}
```

Do not apply `org.jetbrains.kotlin.android` / `kotlin-android`; AGP built-in Kotlin is enabled by default. Do not set `android.builtInKotlin=false`. Do not introduce a separate KGP `buildscript` classpath alongside this Compose-plugin alignment mechanism.

Gradle wrapper:

```properties
distributionUrl=https\://services.gradle.org/distributions/gradle-9.6.0-bin.zip
```

This is a future implementation pattern, not a claim that an Android project or build has already been created or run.

## 5. Required P01 documentation amendment

D03 in `P01_OWNER_DECISION_REGISTER.md` must state Kotlin/KGP 2.5.0, AGP 9.4.0, Gradle 9.6.0, JDK 17, Build Tools 36.0.0, Compose Compiler plugin 2.5.0, Compose BOM 2026.12.00, and NDK 28.2.13676358. Existing unrelated dependencies and D03 downstream validation gate must remain unchanged.

TD-02 in `P01_TECHNICAL_DECISION_CANDIDATES.md` must explain the KGP alignment mechanism above and cite the official source. Remove AGP 9.5.0 as an active selected version. Historical mention may remain only in a superseded/rejected rationale.

Keep decision status `LOCKED_WITH_VALIDATION_GATE`. The future P08 clean reproducible-build gate remains mandatory. This amendment does not authorize Android code, Gradle project creation, APK/AAB production, or G02.

## 6. Later implementation validation (not completed by this decision)

The later implementation stage must demonstrate:

1. `./gradlew --version` reports Gradle 9.6.0 and runs on JDK 17.
2. Dependency resolution selects KGP 2.5.0, not the AGP 9.4 default runtime KGP 2.2.10.
3. The root plugins block declares `org.jetbrains.kotlin.plugin.compose` 2.5.0.
4. Compose modules apply the Compose compiler plugin; non-Compose modules do not need it.
5. No Android module applies `org.jetbrains.kotlin.android` / `kotlin-android`.
6. No duplicate/conflicting KGP version declaration or dynamic version is present.
7. A clean build passes with the locked SDK/API settings and the existing 16 KB ELF alignment gate.
8. KSP plugin version and compatibility with the selected AGP/KGP must be explicitly pinned and validated where Room/KSP is used; this decision does not invent or silently select a KSP version.

## 7. Official primary sources

1. JetBrains, Configure a Gradle project (KGP fully-supported compatibility table): https://kotlinlang.org/docs/gradle-configure-project.html
2. Google, AGP 9.4.0 release notes (Gradle/JDK/Build Tools/NDK requirements): https://developer.android.com/build/releases/agp-9-4-0-release-notes
3. Google, Migrate to built-in Kotlin (KGP selection for AGP 9.0–9.5; Compose plugin alignment): https://developer.android.com/build/migrate-to-built-in-kotlin
4. Google, AGP 9.0 release notes (runtime KGP dependency): https://developer.android.com/build/releases/agp-9-0-0-release-notes
5. JetBrains, Compose compiler migration guide: https://kotlinlang.org/docs/compose-compiler-migration-guide.html
6. Google, Compose Compiler Gradle Plugin setup: https://developer.android.com/develop/ui/compose/setup-compose-dependencies-and-compiler

---

**Decision:** `Kotlin/KGP 2.5.0 + AGP 9.4.0 + Gradle 9.6.0 + JDK 17` is the selected documented compatibility configuration. Build validation remains a future engineering gate.
