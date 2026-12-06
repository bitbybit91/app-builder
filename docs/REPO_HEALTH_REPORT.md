# Repository health report

**Repository:** [bitbybit91/app-builder](https://github.com/bitbybit91/app-builder)
**Default branch inspected:** `main` at `744c56a` (2026-04-25)
**Report date:** 2026-12-06
**Verdict:** STOP. No release build, signing, CI rewrite, tests, or privacy policy were produced.

This repository cannot be taken to a signed Play-ready Android release until the owner resolves the license and chooses which product is canonical. Those are owner decisions. They are not bug fixes.

## Stop conditions (work halted here)

All three license stop conditions apply, plus an architectural split and missing third-party services.

### 1. License is missing, AGPL, GPL-2.0, and mutually inconsistent

| Tree | License file | What the text says |
| --- | --- | --- |
| `main` (default, what GitHub serves) | none | README is the title `app-builder` and the single word `magoradesk`. No copyright grant. |
| `cursor/scaffold-capitalmonero-app-41c5` (open draft PR #27, largest Flutter tree, 184 files, last commit 2026-05-29) | none (`LICENSE` is a TODO) | `README.md` says `AGPL-3.0-or-later`. `.fdroid.yml` says `License: AGPL-3.0-or-later`. |
| `copilot/remove-firebase-dependencies-fdroid` | `LICENSE` | GNU GPL version 2. |
| `copilot/update-intl-dependency` | `LICENSE` | GNU GPL version 2. Commit `1a52fda` (2026-04-20, author `bitbybit91`) adds that license. |
| `copilot/update-release-apk-workflow` | `LICENSE` | GNU GPL version 2. |
| `copilot/update-workflow-for-flutter` | `LICENSE` | GNU GPL version 2. |
| `copilot/fix-ci-build-failures` | `LICENSE` | MIT, Copyright (c) 2026 CapitalMonero Contributors. |
| `copilot/scaffold-capitalmonero-project` | `LICENSE` | MIT, same copyright line. |
| `copilot/audit-and-fix-repository-branches` (Kotlin/Compose) | none | README calls the app "free and open-source" and does not name a license. |
| `copilot/create-capitalmonero-app`, `copilot/rewrite-p2p-exchange-app`, `copilot/create-p2p-exchange-structure`, `copilot/add-github-actions-release-apk`, `copilot/prepare-codemagic-apk-delivery`, `copilot/copilotscaffold-capitalmonero-project`, `copilot/add-meta-fixer-script` | none found | No `LICENSE` / `COPYING` in the tree. |

Commercial use and modification:

- MIT (two branches only) allows use, modification, and sale if the copyright and permission notice are kept.
- GPL-2.0 (four branches) allows modification and commercial sale only under GPL-2.0 copyleft, including source disclosure when binaries are distributed.
- AGPL-3.0-or-later is the license the newest Flutter app names for itself. AGPL adds a network-use source obligation on top of GPL-style copyleft. The file that would grant those terms was never added (`See LICENSE (TODO)`).
- `main` grants nothing.

These statements describe different bodies of code that were never merged to one line of history. Nothing on `main` is under MIT, and the newest app text names AGPL. Relicensing, or picking one tree and deleting the others, is the owner's decision. This task stops rather than choosing a license or copying GPL/AGPL code onto a release branch.

### 2. Architectural decision required before any fix

`main` does not contain an Android project. Its only workflow (`.github/workflows/build.yml`) runs `flutter pub get` and `flutter build apk --debug` in a tree that has no `pubspec.yaml`, no `android/`, and no Dart sources. A release build of `main` cannot succeed by fixing Gradle.

Unmerged branches contain several different products that share the CapitalMonero name:

| Branch | Last commit | Files | What it is |
| --- | --- | --- | --- |
| `main` | 2026-04-25 | 2 | CI stub plus a two-line README. |
| `cursor/scaffold-capitalmonero-app-41c5` | 2026-05-29 | 184 | Flutter P2P exchange (XMR/BTC), BLoC, flavors `production` / `staging` / `fdroid`. Open draft PR #27 into `main`. |
| `copilot/fix-ci-build-failures` | 2026-04-25 | 123 | Older Flutter CapitalMonero scaffold, MIT, has Gradle wrapper and launcher PNGs. Open draft PR #26 into `main`. |
| `copilot/remove-firebase-dependencies-fdroid` | 2026-04-20 | 180 | Flutter CapitalMonero, GPL-2.0. Only two PRs in the repo were ever merged, and both merged into this branch, not into `main`. |
| `copilot/audit-and-fix-repository-branches` | 2026-05-21 | 38 | Different app: Kotlin + Jetpack Compose "Monero utility", `minSdk` 26, no Firebase. Not the P2P exchange. |
| `copilot/rewrite-p2p-exchange-app` | 2026-04-06 | 31 | Flask + SQLite website. Not an Android app. |
| `copilot/create-p2p-exchange-structure` | 2026-04-06 | (Flask package) | Earlier Flask P2P exchange. Open draft PR #18 into `main`. |

Closed draft PRs also describe a Laravel/PHP deployment script (`fix_capitalmonero.py`), a PHP site for capitalmonero.com, a Tor hidden service for "Magoradesk" APK hosting, and a "4% admin fee" Magoradesk trading app. None of those branches are on `main`. The default README's only product word is `magoradesk`, while every Android tree calls itself CapitalMonero.

The owner has to name one product and one branch. Merging any of them is a product choice, not a build fix.

### 3. Third-party accounts, keys, and services that are not in the repo

Required before a production Play build of the Flutter exchange (the largest tree):

1. **API backend.** `lib/core/network/api_endpoints.dart` on PR #27 hardcodes `https://api.capitalmonero.app/v1` for auth, offers, trades, wallet, messaging, notifications, and admin. On 2026-12-06 that hostname did not resolve (`Could not resolve host: api.capitalmonero.app`). No server implementation of that API is on `main`. The Flutter README says repositories also ship in-memory data sources so the UI can boot without a backend; shipping that as production would change the data path, which this task is not allowed to do. The Flask branches talk to a Monero wallet RPC (`monero_rpc.py`) and CoinGecko, which is a different backend.
2. **Firebase / Google project.** `pubspec.yaml` depends on `firebase_core: ^3.9.0` and `firebase_messaging: ^15.1.6`. `android/build.gradle` applies `com.google.gms:google-services:4.4.2`. Production and staging flavors set `ENABLE_FIREBASE` true. No `google-services.json` (or `GoogleService-Info.plist`) is committed. F-Droid metadata says that flavor strips Firebase. Turning Firebase off for the Play flavor would be a product change.
3. **Google Play Console** developer account for the package the owner actually wants to publish. No Play app id is configured.
4. **Release signing secrets.** No keystore is in git (correct). Current Gradle reads `android/key.properties` (`storePassword`, `keyPassword`, `keyAlias`, `storeFile`) and, on the newest tree, falls back to the debug signing config when that file is absent. `android/key.properties.example` contains the placeholder passwords `changeMeStrong`. A Play release needs a real upload key supplied out of band. This task did not generate one, because release work is stopped.
5. **iOS distribution, if that target is in scope.** PR #27 contains `ios/fastlane/Matchfile` and App Store lanes. Match needs an Apple team, certificates, and a private match repo. Those are not in this repo. iOS was not built.
6. **F-Droid identity.** `.fdroid.yml` points `SourceCode` and `Repo` at `https://github.com/capitalmonero/capitalmonero`, which is not this GitHub repository.

The Kotlin utility branch avoids Firebase. It still has no license and is not the exchange the other trees implement.

## Framework and language

**On `main`:** no application language. The workflow assumes Flutter (Dart) and Java 17, and checks out a tree where `flutter pub get` has nothing to resolve.

**On the unmerged Flutter trees:** Dart / Flutter. `pubspec.yaml` on PR #27 names package `capitalmonero`, SDK `>=3.4.0 <4.0.0`, Flutter `>=3.22.0`. Android Gradle is the legacy Groovy `apply plugin` form (AGP 8.3.0, Kotlin 1.9.24, Gradle 8.4). `MainActivity` is Kotlin. iOS Swift runner files and a web `index.html` are present. No `linux/`, `windows/`, or `macos/` desktop runners.

**On `copilot/audit-and-fix-repository-branches`:** Kotlin, Jetpack Compose, Material3, version catalog, AGP 8.4.2, Kotlin 1.9.24, Gradle 8.8, JDK 17. This tree includes `gradlew` and `gradle/wrapper/gradle-wrapper.jar`.

**On the Flask branches:** Python 3, Flask 3.0.0, gunicorn 22.0.0, SQLite. Not an Android target.

## Dependency audit

`main` has no dependency manifest and no lockfile. Findings below are from unmerged trees. None of the Flutter branches commit `pubspec.lock`, so Pub resolution is not reproducible and a CVE scan cannot name the exact transitive set.

### Declared versions vs current Play requirement

Google Play, as of 31 August 2026, requires new apps and updates to target **Android 16 (API 36)**. The extension date published by Google was 1 November 2026. Both dates are before this report. Every Android tree in this repo sets **compileSdk 34 and targetSdk 34**.

| Component | Newest Flutter tree (PR #27) | Kotlin tree | Play / current expectation on 2026-12-06 |
| --- | --- | --- | --- |
| compileSdk / targetSdk | 34 | 34 | 36 for a new Play submission |
| minSdk | 21 | 26 | Play does not force a higher minSdk. 21 is Android 5.0. |
| Android Gradle Plugin | 8.3.0 | 8.4.2 | API 36 builds need a much newer AGP (8.9+ / 9.x line). |
| Gradle | 8.4 (`gradle-wrapper.properties` only) | 8.8 (wrapper jar + `gradlew` present) | Must match the AGP that targets API 36. |
| Kotlin | 1.9.24 | 1.9.24 | Current Kotlin is the 2.x line. |
| Compose BOM | not used | `2024.06.00` | 2024 catalog, two years behind. |
| Java | 17 | 17 | 17 still builds current AGP; newer AGP may require 17 or 21. |
| Flutter Gradle integration | `apply from: flutter.gradle` plus `GradleException` | n/a | Current Flutter uses the declarative Gradle plugin. `dexOptions` in the Flutter `build.gradle` was removed from AGP 8. |

### Direct Flutter dependencies (PR #27 `pubspec.yaml`, caret ranges, no lock)

`flutter_bloc ^8.1.6`, `equatable ^2.0.7`, `go_router ^14.8.1`, `dio ^5.7.0`, `drift ^2.23.0`, `shared_preferences ^2.3.4`, `flutter_secure_storage ^9.2.3`, `path_provider ^2.1.5`, `sqlite3_flutter_libs ^0.5.24`, `pointycastle ^3.9.1`, `bip39 ^1.0.6`, `crypto ^3.0.5`, `qr_flutter ^4.1.0`, `mobile_scanner ^6.0.2`, `local_auth ^2.3.0`, `firebase_core ^3.9.0`, `firebase_messaging ^15.1.6`, `intl ^0.20.2`, `json_annotation ^4.9.0`, `freezed_annotation ^3.0.0`, `get_it ^8.0.3`, `injectable ^2.5.0`, `url_launcher ^6.3.1`, `dartz ^0.10.1`, `uuid ^4.5.1`, `collection ^1.19.1`.

Dev: `build_runner ^2.4.14`, `freezed ^3.0.0`, `json_serializable ^6.9.0`, `drift_dev ^2.23.0`, `injectable_generator ^2.7.0`, `bloc_test ^9.1.7`, `mocktail ^1.0.4`, `flutter_lints ^5.0.0`.

The MIT branch `copilot/fix-ci-build-failures` still constrains `intl: ^0.19.0` while depending on `flutter_localizations`. That conflict is the subject of merged PR #24, which landed only on the GPL-2.0 branch and bumped `intl` to `^0.20.0`. PR #27 already uses `intl: ^0.20.2`. The MIT branch's `freezed` / `freezed_annotation` stay on the 2.x line; PR #27 moved annotations to `^3.0.0`.

### OSV results (queried 2026-12-06 against the versions named above)

No OSV advisories for these exact Pub versions: `dio` 5.7.0, `flutter_secure_storage` 9.2.3, `firebase_core` 3.9.0, `firebase_messaging` 15.1.6, `pointycastle` 3.9.1, `shared_preferences` 2.3.4, `intl` 0.20.2, `go_router` 14.8.1, `bip39` 1.0.6, `crypto` 3.0.5.

`flutter_secure_storage` 9.x still ships AES/CBC/PKCS7Padding for older Android storage ciphers (padding-oracle class of issue, discussed in the project issues, fixed by default only in the 10.x/11.x line). That did not come back as an OSV id for 9.2.3. The Pub ecosystem does list historical issues for `dio` 4.0.0 (CRLF in the HTTP method, GHSA-9324-jv53-9cc8) and for `dio_http2_adapter` (GHSA-cr65-55v9-xhvv / CVE-2026-103030). PR #27 does not declare `dio_http2_adapter`. Without a lockfile, a future `flutter pub get` could still pull a vulnerable transitive.

OSV matches that do apply to pinned Python versions on `copilot/rewrite-p2p-exchange-app` (`p2p-exchange/requirements.txt`):

- `requests==2.31.0`: GHSA-9hjg-9r4m-mvj7 and PYSEC-2026-1872 (`.netrc` credential leak), GHSA-9wx4-h78v-vm56 and PYSEC-2026-1873 (session stops verifying TLS after `verify=False`), GHSA-gc5v-m9x4-r6x2 and PYSEC-2026-2275 (temp-file reuse in `extract_zipped_paths`).
- `Flask==3.0.0`: GHSA-68rp-wp8r-4726 and PYSEC-2026-2151 (session cookie missing `Vary: Cookie` in some access paths).
- `gunicorn==22.0.0`: no OSV match. An earlier commit on that line bumped gunicorn 21.2.0 to 22.0.0 for an HTTP request-smuggling fix.
- `cryptography==46.0.5` on `copilot/create-capitalmonero-app` (a bump that commit message describes as a CVE fix) still matches OSV: GHSA-537c-gmf6-5ccf (OpenSSL bundled in wheels), GHSA-g6cj-pr64-35w5 / PYSEC-2026-3552 (PKCS#7 Bleichenbacher oracle), GHSA-jwv3-5hgf-82ww, GHSA-m2h6-j472-rp4c, GHSA-m959-cc7f-wv43, GHSA-p423-j2cm-9vmq, plus PYSEC-2026-35 and PYSEC-2026-36.

Maven `androidx.core:core-ktx` 1.13.1: no OSV match. That catalog is still two years old relative to API 36.

### Deprecated or removed APIs visible in the newest Flutter Gradle file

- `compileSdkVersion` / `minSdkVersion` / `targetSdkVersion` (superseded by the unversioned properties).
- `dexOptions { javaMaxHeapSize }` (removed in AGP 8; this project applies AGP 8.3.0, so the block is dead or a configuration error).
- `throw new GradleException(...)` (deprecated Gradle API).
- `USE_FINGERPRINT` permission next to `USE_BIOMETRIC` in `AndroidManifest.xml`.
- Release signing falls back to `signingConfigs.debug` when `key.properties` is absent, so a "release" APK can be signed with the public debug key.
- Manifest requires `@mipmap/ic_launcher`. PR #27 has no `mipmap-*` resources. `copilot/fix-ci-build-failures` does have launcher PNGs. The Kotlin tree has adaptive XML icons only.

## Supported vs missing build targets

| Target | `main` | Newest Flutter tree | Kotlin tree |
| --- | --- | --- | --- |
| Android debug APK | Workflow claims it; sources are absent | Project files present; `android/gradlew` and `gradle-wrapper.jar` are absent; launcher mipmap is absent | `gradlew` present, targetSdk 34 |
| Android release APK | absent | Gradle flavor + R8 rules present; signing reads a gitignored properties file and otherwise uses debug | Release type present; signing reads `keys.properties` |
| Android App Bundle (AAB) | absent | No CI lane produces an AAB | No AAB lane found |
| Unit tests | absent | 8 Dart test files under `test/` | `app/src/test` and `androidTest` |
| iOS | absent | Runner, Podfile, Fastlane match lane | absent |
| Web | absent | `web/` with a 512×512 icon | absent |
| Desktop (linux/windows/macos) | absent | absent | absent |
| Play-signed release from GitHub secrets | absent | not wired (file-based `key.properties`) | file-based `keys.properties` |

Tags `v1.0.0` (`c4d432d`, the initial empty commit), `v1.0.1`, and `v1.0.2` (both `8cc16ab`, a workflow-only commit) are not Android releases.

## Activity

- Last commit on `main`: **2026-04-25** (`744c56a`, "Add GitHub Actions workflow to build Android APK"). About seven months before this report.
- Last commit anywhere inspected: **2026-05-29** on `cursor/scaffold-capitalmonero-app-41c5`.
- Open pull requests: **10**, every one of them a draft. None merged to `main`.
- Pull requests actually merged: **2** (#23 and #24), both into `copilot/remove-firebase-dependencies-fdroid` on 2026-04-20.
- Standalone GitHub issues: **0** (the issues list is the same 27 pull requests).
- Closed unmerged drafts include Magoradesk, Laravel, PHP, and Tor packaging attempts from 2026-03-28 through 2026-04-06.

**Status: abandoned scaffold.** Copilot and one later agent generated competing apps. The default branch never received one. No human follow-up is visible after 2026-05-29.

Open drafts that still target `main`:

- #27 CapitalMonero Flutter scaffold (`cursor/scaffold-capitalmonero-app-41c5`)
- #26 CI fix (`copilot/fix-ci-build-failures`)
- #25 Flutter skeleton (`copilot/scaffold-capitalmonero-project`)
- #18 gunicorn bump, which also brings the Flask tree (`copilot/create-p2p-exchange-structure`)
- #17 README replacement (`copilot/create-capitalmonero-app`)
- #6 `meta_fixer.py` / Laravel deploy script (`copilot/add-meta-fixer-script`)

## Build feasibility score

**2 / 10** for producing a signed Play release from this repository.

`main` scores 1 on its own: the workflow cannot configure a project that is not there. The score is 2 because unmerged trees contain real Gradle and Flutter sources, some tests, and a wrapper on the Kotlin and MIT Flutter branches. Those trees still fail the license stop, target API 34, and (for the exchange) call a hostname that does not resolve and a Firebase project that was never checked in.

## What production would still take, after the owner unblocks it

This is the component list, not a schedule, and it is not authorization to start. Order is the decision order:

1. Owner selects one branch as the product and deletes or archives the others, and commits a single license that is acceptable for the distribution they want. AGPL/GPL keeps this task stopped. A missing license also keeps it stopped.
2. Owner provides the production API (a resolving `api.capitalmonero.app` or a replacement base URL they choose) and states whether in-memory data sources are allowed to ship. That choice changes behavior, so it is not a bug fix.
3. Owner provides a Firebase Android app config for `com.capitalmonero.app`, or explicitly drops Firebase from the Play flavor.
4. Raise `compileSdk` and `targetSdk` from 34 to 36, and move AGP, Gradle, Kotlin, and the Flutter Gradle plugin to versions that can compile API 36. Replace `dexOptions` and the deprecated `GradleException`.
5. Add the missing Gradle wrapper scripts and jar on the Flutter tree that lacks them, and add `@mipmap/ic_launcher` resources the manifest already references.
6. Lock Pub dependencies (`pubspec.lock`) and re-run OSV against the resolved set. Bump `flutter_secure_storage` off the 9.x cipher default when the owner accepts that dependency bump.
7. Point release signing at environment variables only (`KEYSTORE_PATH`, `KEY_ALIAS`, `KEYSTORE_PASSWORD`, `KEY_PASSWORD`), with no passwords in Gradle, logs, or git. Keep the debug-signing fallback out of the release build type.
8. Add a workflow that lints, tests, builds APK and AAB, signs from GitHub Actions secrets (`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`), and uploads both artifacts.
9. Run the existing Dart tests (`test/core/security/mnemonic_service_test.dart`, `totp_service_test.dart`, `input_validators_test.dart`, `test/features/auth/auth_bloc_test.dart`, notifications, offers, trade repository, wallet bloc) and fix only compile and test failures.
10. Play listing assets and a privacy policy derived from the real permission set. Not written in this change, because the app that would be published is not chosen and is AGPL-declared.

## Store listing inventory

There is no app name or application id on `main`.

On the unmerged CapitalMonero Android trees the identity is:

| Field | Value |
| --- | --- |
| App name | CapitalMonero |
| Android application id | `com.capitalmonero.app` |
| iOS bundle id (Flutter tree) | `com.capitalmonero.app` |
| Version name on those trees | 1.0.0 (versionCode 1) |
| Flavor suffixes on the Flutter tree | `.staging`, `.fdroid`, and `.debug` on the debug build type |

Store assets on PR #27 (`fastlane/metadata/android/en-US/`):

| Asset | Play requirement | Present? |
| --- | --- | --- |
| High-res icon | 512×512 PNG | A 512×512 PNG exists at `web/icons/Icon-512.png` (8,252 bytes, Flutter web icon). It is not in the Play metadata directory, and the Android manifest's `@mipmap/ic_launcher` files are missing on this branch. Treat the Play icon as still missing. |
| Feature graphic | 1024×500 | Missing on every branch. |
| Screenshots | at least 2 phone screenshots | Missing on every branch. |
| Short description | ≤ 80 characters | Present on this branch only: "Peer-to-peer Monero and Bitcoin exchange with escrow and PGP chat." (66 characters). |
| Full description | ≤ 4000 characters | Present on this branch only, 646 characters. |

`main` has none of these texts or images.

## What this change contains

`docs/REPO_HEALTH_REPORT.md` only. No application source, Gradle files, workflows, keystores, privacy policy, APK, or AAB were added. Tests were not run. The release build was not attempted, because the stop conditions above were met on inspection of `main` and of the branches that actually contain code.
