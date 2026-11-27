# CREDIT REMINDERS

**"Never Miss a Payment."**

A native, offline-first Android app for tracking money you owe and money owed to you — loans,
installments, online credit, and payment due dates — with local reminders, an installment
schedule, contacts, reports, and backup/export.

## 1. Tech stack

- Kotlin, Jetpack Compose (Material 3), Navigation Compose
- Room (offline SQLite database) + Kotlin Flow for reactive queries
- Hilt for dependency injection
- WorkManager (daily overdue/due-today sweep) + AlarmManager (exact per-reminder alarms)
- DataStore Preferences (app settings)
- androidx.biometric (App Lock) + salted SHA-256 PIN hashing
- kotlinx.serialization (JSON backup/restore) + android.graphics.pdf (PDF report export)
- MVVM + Repository pattern; UI / domain / data / notification / backup layers are separate
  packages so a `RemoteRepository` + Firebase (or another backend) can be dropped in later
  without touching the UI (see §9).

No internet permission is requested and no network calls are made anywhere in the app — it is
fully usable offline, which is also why build/runtime dependencies (see §8) matter more than usual.

## 2. Project structure

```
app/src/main/java/com/creditreminders/app/
  CreditRemindersApp.kt        Application (Hilt entry point, notification channels, daily worker)
  MainActivity.kt              Compose host, splash screen, app-lock gate
  data/
    local/                     Room entities, DAOs, database, type converters, relations
    repository/                Person/Credit/Payment/Installment/Reminder/Settings repositories
    backup/                    JSON/CSV/PDF export + JSON import (BackupRepository)
  domain/
    model/Enums.kt             CreditType, InterestType, PaymentFrequency, statuses, etc.
    CreditCalculator.kt        Interest, totals, installment schedule generation, status rules
    ReminderMessageGenerator.kt
    PremiumManager.kt          Free-tier limits (isolated so billing can plug in later)
  notification/                NotificationHelper, AlarmManager scheduler, receivers, daily worker
  ui/
    dashboard/ credits/ payments/ contacts/ calendar/ reports/ reminder/
    settings/ premium/ security/ more/ navigation/ theme/ components/
  di/                           Hilt modules (Database, Repository bindings)
  util/                         Currency formatting, date formatting, validation, PIN hashing
```

Entities and their relationships (Room, with foreign keys + cascade delete):
`Person 1—* Credit 1—* Payment`, `Credit 1—* Installment`, `Credit 1—* Reminder`.

## 3. Opening the project in Android Studio

1. Install a recent **Android Studio** (with Android SDK Platform 37 and Build-Tools installed via
   the SDK Manager).
2. `File > Open...` and select this `CREDITREMINDERS` folder (the one containing
   `settings.gradle.kts`).
3. Let Gradle sync. First sync needs internet access to download Gradle 9.5, AGP 9.3.2, Kotlin,
   Compose, Room, Hilt, WorkManager, DataStore and Biometric artifacts (Google Maven + Maven
   Central) — see §8.
4. Select the `app` run configuration and a device/emulator running **Android 7.0 (API 24)** or
   newer, then press Run.

This project already builds successfully from the command line (verified with
`./gradlew :app:assembleDebug`), so an Android-Studio sync should succeed the same way.

## 4. Building the APK

From a terminal at the project root:

```
# Windows
gradlew.bat assembleDebug      # debug APK, unsigned/debug-signed
gradlew.bat assembleRelease    # release APK (minification currently disabled - see note below)

# macOS/Linux
./gradlew assembleDebug
./gradlew assembleRelease
```

Output APKs land in `app/build/outputs/apk/debug/` and `app/build/outputs/apk/release/`.

> **Release signing note:** the release build type currently has no signing config attached, so
> `assembleRelease` produces an unsigned APK. Add a signing config (Android Studio's
> *Build > Generate Signed App Bundle / APK* wizard is the easiest way) before shipping to the
> Play Store, and switch `optimization { enable = false }` back on with ProGuard rules in
> `app/proguard-rules.pro` once you've verified reflection-based libraries (Room, Hilt) still work
> under minification.

## 5. Testing the app

- **Unit-testable logic** lives in `domain/CreditCalculator.kt`, `util/Validators.kt`,
  `util/CurrencyFormatter.kt` — pure functions with no Android dependencies, ready for JUnit tests
  under `app/src/test`.
- **Manual test path** (everything below is fully implemented, not a stub):
  1. Add a contact and a credit (try each `PaymentFrequency` to see the installment schedule
     generate correctly).
  2. Open the credit, tap **Record Payment** — watch Paid/Remaining/Next Due Date update and the
     matching installment(s) flip to Paid.
  3. Pay off a credit fully — status becomes **PAID IN FULL** automatically.
  4. Check the **Calendar** tab — installment due dates are plotted with color-coded dots.
  5. Turn on a reminder (1 day before / on due date) when adding a credit, then check
     **Settings > Notifications** is enabled - a real `AlarmManager` alarm is scheduled and will
     fire a system notification even if the app is closed.
  6. **Settings > Backup & Restore** - export JSON/CSV/PDF via the system file picker (Storage
     Access Framework, no storage permission needed), then re-import the JSON to confirm restore
     works.
  7. **Settings > Security** - set a PIN and/or enable biometric lock, relaunch the app to see the
     lock screen.
- No emulator/device was available in the environment this was built in, so on-device UI
  interaction (as opposed to compiling and packaging) has not been visually verified — do the
  manual pass above before you consider it production-ready.

## 6. Android manifest / permissions

Only what's actually needed is requested:
- `POST_NOTIFICATIONS` (Android 13+) - required to show reminder notifications.
- `SCHEDULE_EXACT_ALARM` / `USE_EXACT_ALARM` - precise reminder timing.
- `RECEIVE_BOOT_COMPLETED` - reschedules alarms after a reboot (they don't survive one otherwise).
- `USE_BIOMETRIC`, `VIBRATE` - App Lock and notification buzz.

No storage/media permissions are requested - backup/CSV/PDF export and photo attachment both go
through the Storage Access Framework / `ACTION_GET_CONTENT`, which need no runtime permission.

## 7. Assumptions made (stated explicitly per the brief)

- **Money amounts are stored as `Double`**, rounded to 2 decimals in `CreditCalculator`, not
  `BigDecimal`/minor-units. Simpler to wire across ~15 screens; swap to Long-cents later if exact
  banker's rounding becomes a requirement.
- **Editing a credit** cannot change the borrower or the installment schedule (frequency/number of
  installments) once created, to avoid orphaning existing payments/installments. Principal,
  interest, due date, description, and notes remain editable, and totals recompute on save. Delete
  + recreate if the schedule itself needs to change.
- **Free-tier limit** is a placeholder (10 active credits, `domain/PremiumManager.kt`) and the
  Premium screen's "Upgrade" button flips `SettingsRepository.isPremium` locally for demo/testing
  - no real payment happens (see §9).
- **PIN storage**: PINs are never stored in plaintext or logged; a random salt + SHA-256 digest is
  kept in DataStore. This is a pragmatic app-lock, not a substitute for encrypting the database
  itself.
- The launcher icon is a custom vector (bell + peso badge on a teal adaptive background) for API 26+;
  pre-26 fallback raster icons are the Android Studio template defaults, since generating custom
  PNG mipmaps wasn't possible with the available tooling.

## 8. External services required

**None.** The app is 100% offline - Room is the only datastore, notifications are local
(AlarmManager/WorkManager), and backups are local files you choose via the system file picker.
The **only** thing that needs internet access is the **first Gradle sync**, to download the
open-source libraries listed in `gradle/libs.versions.toml` from Google's Maven repository and
Maven Central (no accounts, API keys, or paid services involved).

## 9. Adding Firebase / cloud sync later

The data layer was deliberately kept behind repository interfaces
(`PersonRepository`, `CreditRepository`, `PaymentRepository`, `InstallmentRepository`,
`ReminderRepository` in `data/repository/`) so a cloud backend can be introduced without touching
any ViewModel or Composable:

1. Add the Firebase BoM + `firebase-firestore-ktx` (or your backend of choice) as a dependency.
2. Create `FirestoreCreditRepository : CreditRepository` (etc.) that either replaces or wraps the
   existing Room-backed implementation - a common pattern is "Room is the source of truth for
   reads; writes go to Room *and* enqueue a sync to Firestore" so the app stays offline-first.
3. Swap the `@Binds` target in `di/RepositoryModule.kt` (or add a settings-driven flag if you want
   users to opt in to sync), and reuse `PremiumManager`/`SettingsRepository.isPremium` to gate sync
   behind the Premium tier as planned in the spec.
4. Google Play Billing (for real Premium purchases) plugs into `PremiumScreen.kt`'s single
   `activatePremiumPlaceholder()` call site in `ui/premium/PremiumScreen.kt` - replace it with a
   `BillingClient` purchase flow that calls `SettingsRepository.setPremium(true)` only after a
   verified purchase.

Nothing else in the codebase assumes local-only storage, so this is additive, not a rewrite.
