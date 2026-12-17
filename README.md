# Period Pocket 0.2.0

Native SwiftUI iPhone app with cycle logging, rich daily tracking, optional pregnancy and rough fertility estimates, configurable reminders, file protection, app lock, reports, JSON backup migration, widgets, Shortcuts, and a companion Apple Watch app.

## Build

Requires macOS and Xcode with iOS 17+ and watchOS 10+ SDKs. Run `swift test`, `swift scripts/make-icon.swift`, `xcodegen generate`, then build the PeriodTracker scheme. CI compiles all three targets and runs core, PDF, and iPhone interaction tests.

## Privacy

Starts empty. No accounts, advertising, analytics, or app server. History and settings are protected on device and excluded from automatic device backups; keep a private exported JSON backup. Version 2 backups preserve rich daily tracking and pregnancy records, and this app can read original version 1 backups. Preferences and permissions are device specific.

Apple Health sync is optional and limited to bleeding records. iCloud sync has a strict appearance-only allowlist; health information is never stored in app-managed iCloud. Widget details, Watch sync, intimate tracking, and fertility estimates are opt-in. Estimates must not be used for contraception or diagnosis.

## Signing

Apple team Y77562F3ZY. Bundle identifiers: com.melissaduetsch.justperiod, com.melissaduetsch.justperiod.widgets, com.melissaduetsch.justperiod.watchkitapp. App Group: group.com.melissaduetsch.periodpocket. Distribution requires three matching profiles, HealthKit and appearance-only iCloud key-value entitlement on the main app, and App Group entitlements on main app and widget. Credentials are supplied through repository secrets, never source files.

## Validation and distribution

Native CI builds the app, widget and Watch targets, tests date calculations and backup migration, checks PDF pagination/privacy, and exercises daily-log persistence and settings navigation. See https://github.com/mduetsch114179-stack/Just-Period/actions/workflows/ios.yml for the latest results.

All three Apple distribution profiles have been generated for the identifiers above. Signing credentials are not stored in this repository. The separate, inactive `period-pocket-shared-signing.yml` template can use the existing signing setup in the owner's MyCinemea repository after explicit approval. It requires a reviewed 40-character source commit and runs all app tests before signing.

Provisioning profiles are private setup artifacts, outside this public source archive. Device testing is still needed for Health permission choices, paired Watch delivery, biometrics, and Lock Screen behavior.
