# My Financial

A personal finance tracker built with Flutter, modeled directly on the
`My Finantial.xlsx` workbook. It tracks monthly **bills**, **investments**
and **donations**, computes income/expense/balance, and keeps a watch-list of
your **mutual funds**.

## Features

- **Monthly summary dashboard** — overview cards, an Income-vs-Expense bar
  chart, and a per-month breakdown with net balance.
- **Per-month ledger** — three tabs (Bills / Investments / Donations) with
  checkbox "paid/done" tracking, due-day chips, swipe-to-delete, and a live
  totals header (Income, Spent, Balance, % variance).
- **Mutual funds** — invested vs current value, exit-load, and computed
  gain/loss with percentage.
- **Offline-first** — all data lives on-device (SharedPreferences). Your
  original spreadsheet figures ship as the starting snapshot.

## Option A — ☁️ Cloud build (recommended, nothing to install)

Don't want to install Flutter/Android Studio? Let **GitHub build the APK for
you** on its servers. Free, and works from any browser.

1. **Make a free GitHub account** → <https://github.com/signup>
2. **Put this project on GitHub.** Easiest way without installing anything:
   - Go to <https://github.com/new>, name it e.g. `my-financial`, keep it
     Private, click **Create repository**.
   - Click **“uploading an existing file”**, drag **every file & folder** of
     this project in (including the hidden `.github/` folder — it contains the
     build robot), then **Commit changes**.
   *(If you have Git installed, `git init && git add -A && git commit &&
   git branch -M main && git remote add origin <url> && git push -u origin
   main` does the same faster.)*
3. **Run the builder:** In your repo open the **Actions** tab →
   **Build Android APK** (left sidebar) → **Run workflow** → green **Run
   workflow** button.
4. Wait ~5–10 minutes. When the run turns ✅ green, click it, scroll to
   **Artifacts**, and download **`my-financial-apk`** (a zip).
5. Unzip → `app-release.apk`. Send it to your Android phone (email/Drive/USB),
   tap it, allow “install from unknown sources”, and you're done. 🎉

Every time you push changes to `main`, GitHub rebuilds a fresh APK
automatically — just grab the newest artifact.

> The magic lives in `.github/workflows/build-apk.yml`. It's already wired to
> install Flutter + the Android SDK, run `flutter pub get`, and build the
> release APK — you never touch a command line.

---

## Option B — Local build (advanced)

Prefer to run it yourself? You'll need the free Flutter SDK + Android Studio.

### Step 1 — Install the tools (once)

1. **Install Android Studio**: <https://developer.android.com/studio>
   During setup, accept the defaults — it installs the Android SDK and lets
   you create emulators.
2. **Install the Flutter SDK**: <https://docs.flutter.dev/get-started/install>
   Download the zip for your OS, extract it somewhere permanent (e.g.
   `C:\flutter`), and add `<that>\bin` to your PATH.
3. Verify everything is OK — open a terminal/command prompt and run:

   ```bash
   flutter doctor
   ```

   Fix anything marked ✗ (usually just accepting Android licenses via
   `flutter doctor --android-licenses`).
4. In Android Studio: **Settings → Plugins** → install the **Flutter** plugin
   (this pulls in Dart too), then restart.

### Step 2 — Get a device to run on (pick one)

- **Real Android phone (easiest):** On the phone go to
  *Settings → About phone* and tap **Build number** 7 times to unlock
  Developer Options. Then *Developer options → USB debugging → ON*. Plug the
  phone into your PC with a USB cable and allow the popup on the phone.
- **Emulator:** In Android Studio open **Device Manager → Create Device**,
  pick any recent Pixel, download a system image, and press ▶ to boot it.
- **iPhone:** requires a Mac with Xcode (`sudo gem install cocoapods`,
  `open ios/Runner.xcworkspace`).

Check the device is seen:

```bash
flutter devices
```

### Step 3 — Run the app

Open a terminal **inside this project folder** and run:

```bash
flutter pub get     # downloads the packages (fl_chart, intl, ...)
flutter run         # builds and launches on your device/emulator
```

First build takes a few minutes. While it's running you can press **R** in
the terminal for hot-reload after edits, or **q** to quit.

Tip: in Android Studio you can instead click **File → Open**, choose this
folder, select your device in the toolbar, and press the green ▶ button —
same thing, plus breakpoints/debugging.

### Step 4 — Build an installable file

```bash
flutter build apk --release      # Android installer
```

Output lands at `build/app/outputs/flutter-apk/app-release.apk` — copy it to
any Android phone and tap to install ("allow unknown sources").

```bash
flutter build ipa                # iOS (Mac + Apple developer account)
```

### Troubleshooting

| Problem | Fix |
|---|---|
| `flutter: command not found` | Flutter's `bin` folder isn't on your PATH — redo Step 1.2, reopen the terminal |
| No devices listed | Phone: check USB-debugging prompt; Emulator: start it from Device Manager |
| Gradle/SDK license errors | Run `flutter doctor --android-licenses` and accept all |
| Package errors after pulling updates | `flutter clean && flutter pub get` |

## How the data works

On first launch the app loads a snapshot derived from your Excel file
(`lib/data/seed_loader.dart`). Every edit afterwards is persisted locally and
survives restarts. To restore the original spreadsheet figures, call
`StorageService.resetToSeed()` (wire it to a settings button if desired).

## Project layout

```
lib/
├── main.dart                     # app entry + theme
├── data/seed_loader.dart         # embedded Excel snapshot decoder
├── models/models.dart            # FinanceEntry, MonthRecord, MutualFund…
├── services/storage_service.dart # JSON persistence (ChangeNotifier)
├── util/format.dart              # ₹ currency + percent helpers
└── screens/
    ├── home_shell.dart           # bottom-nav container
    ├── dashboard_screen.dart     # summary + chart + month list
    ├── month_detail_screen.dart  # bills/investments/donations tabs
    ├── entry_editor_sheet.dart   # add/edit entry form
    └── mutual_funds_screen.dart  # portfolio view + fund editor
```
