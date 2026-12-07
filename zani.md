# Mobile App — zani.md

Project memory maintained by Zani. Captures purpose, decisions, and a
change log so context carries across sessions.

## Overview
"My Financial" — a Flutter personal-finance app (Android/iOS) that digitizes
the user's `My Finantial.xlsx` workbook. Tracks monthly bills, investments,
donations with paid-status toggles, computes income/expense/balance/% variance,
shows an Income-vs-Expense bar chart, and maintains a mutual-fund watch list
with gain/loss.

Source data: `./inputs/My Finantial.xlsx` (salary ₹96,957; months Feb–Sep 2026;
7 mutual funds). All formulas were evaluated during extraction so the app ships
plain numbers.

## Key files
- `pubspec.yaml` — deps: fl_chart, intl, shared_preferences.
- `lib/main.dart` — entry + teal Material 3 theme.
- `lib/data/seed_loader.dart` — holds the Excel snapshot as a zlib+base64 blob
  and inflates/parses it into nested maps at startup (custom tiny literal
  parser; skips comments and the `buildSeedJson() =>` preamble).
- `lib/models/models.dart` — FinanceEntry, MonthRecord, MutualFund, FinanceData
  (+ computed getters: expense, excess, deficitPercent, gainLoss).
- `lib/services/storage_service.dart` — singleton ChangeNotifier; persists the
  whole graph as JSON in SharedPreferences; seeds on first launch; exposes
  upsert/remove/toggle methods and `resetToSeed()`.
- `lib/util/format.dart` — en_IN ₹ formatting, pct, signedMoney, newId.
- `lib/screens/` — home_shell (bottom nav), dashboard_screen (overview cards +
  fl_chart bar chart + month tiles), month_detail_screen (3-tab ledger with
  dismissible/checkbox rows + totals header), entry_editor_sheet,
  mutual_funds_screen (+ fund editor sheet).
- `android/app/src/main/AndroidManifest.xml` — minimal manifest (app label).

## Decisions
- Offline-first: no backend; SharedPreferences JSON blob keyed
  `my_financial.data.v1`.
- Seed travels as a compressed blob (not a checked-in giant .dart literal)
  because the authoring sandbox writes to `/work`, separate from the project
  folder — direct generation wasn't visible to the project tools.
- Currency hardcoded to INR (en_IN locale) since the workbook is Indian
  household accounts.

## Verification note
Flutter/Dart toolchain is NOT installed in this environment, so `flutter
analyze/run` could not be executed. Logic was validated by porting the seed
parser to Python and proving a full loss-less round-trip (8 months, 7 funds).
The intended path is now the CLOUD build (GitHub Actions compiles the APK);
locally the user may optionally run `flutter pub get && flutter run`.

## Cloud build (zero local installs)
Added a complete, compilable Android host so the project builds standalone:
- `android/settings.gradle` — pins AGP 8.3.2 + Kotlin 1.9.23, loads the
  Flutter gradle plugin via `packages/flutter_tools/gradle` includeBuild.
- `android/build.gradle`, `android/gradle.properties`, `android/app/build.gradle`
  (namespace/applicationId `com.example.my_financial`, JVM 17, release signed
  with the debug cert so the APK installs anywhere without a keystore).
- `android/gradlew(.bat)` thin shims + `gradle/wrapper/gradle-wrapper.properties`
  (Gradle 8.7). NOTE: the real `gradle-wrapper.jar` could NOT be downloaded
  here (network blocked), so the workflow does NOT rely on `./gradlew` — it
  uses `flutter build apk` which drives Gradle itself. Regenerate a proper
  wrapper anytime with `gradle wrapper` if wanted.
- Host `MainActivity.kt`, `res/values{,-night}` styles, `drawable/launch_background`,
  adaptive `mipmap-anydpi-v26/ic_launcher.xml` + generated teal launcher icons
  in mdpi…xxxhdpi.
- `.github/workflows/build-apk.yml` — checkout → setup-java 17 →
  subosito/flutter-action (stable) → licenses+precache → `flutter pub get` →
  optional `flutter analyze` → `flutter build apk --release` → uploads the
  `app-release.apk` as the `my-financial-apk` artifact (30-day retention).
  Triggers on manual dispatch and pushes to `main`.
- `.gitignore` excludes build artifacts, keystores, and the wrapper jar.

Gotcha encountered: the file-sync layer FLATTENED same-named files written to
different subdirectories (icons kept collapsing to the repo root). Fixed by
staging each PNG with a unique basename via run_python, then `move_file`-ing
each into its `mipmap-<dpi>/` folder. Hidden dirs (`.github/`) also had to be
created via run_python (explicit makedirs) before they'd persist.

## Change log
- Initial scaffold: full Flutter app from Excel workbook (all screens, models,
  storage, seed loader, README).
- Expanded README with a beginner run guide: tool install, device/emulator
  setup, `flutter pub get`/`flutter run`, release APK build, troubleshooting.

- 2026-12-07 03:31 UTC: create_file seed.json; write pubspec.yaml; write analysis_options.yaml; write android/app/src/main/AndroidManifest.xml; write lib/main.dart; write lib/models/models.dart; write lib/services/storage_service.dart; write lib/util/format.dart; write lib/screens/home_shell.dart; write lib/screens/dashboard_screen.dart; write lib/screens/month_detail_screen.dart; write lib/screens/entry_editor_sheet.dart; write lib/screens/mutual_funds_screen.dart; create_file seed_b64.txt; create_file part_b.txt; create_file part_a.txt; create_file seed_zlib_b64.txt; write lib/data/seed_loader.dart; write lib/services/storage_service.dart; delete seed.json; write lib/data/seed_loader.dart; write lib/data/seed_loader.dart; write lib/data/seed_loader.dart; write README.md; delete seed_zlib_b64.txt; delete part_a.txt; delete part_b.txt; delete seed_b64.txt; write zani.md

- 2026-12-07 03:36 UTC: create_file screen_mockups.png

- 2026-12-07 03:42 UTC: write README.md; write zani.md

- 2026-12-08: Added zero-install cloud build. Created full Android host
  (settings.gradle, build.gradle×2, gradle.properties, gradlew shims,
  wrapper props, MainActivity.kt, styles/colors/launch_background, adaptive+
  density launcher icons), `.github/workflows/build-apk.yml` (GitHub Actions
  release-APK pipeline uploading the `my-financial-apk` artifact), `.gitignore`;
  rewrote README with "Option A — Cloud build" guide. Could not run a real
  Gradle/Flutter build here (no toolchain/network), so compilation is unverified
  until the first GitHub Actions run.
