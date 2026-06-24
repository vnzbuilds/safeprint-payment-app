# SafePrint Payment App — Installation Guide

This guide covers local development setup, Firebase configuration, device permissions, and release builds for the SafePrint GCash notification capture app.

## Prerequisites

- Flutter SDK (3.8+)
- Android Studio with Android SDK and platform-tools
- Java 17+
- Physical Android phone (recommended — notification listener behavior is unreliable on emulators)

Verify your environment:

```bash
flutter doctor
```

## Clone the Repository

```bash
git clone https://github.com/vincentperezzz/safeprint-payment-app.git
cd safeprint-payment-app
```

## Firebase Setup

The app writes captured payment records to Cloud Firestore. You need a Firebase project linked to the Android app.

1. Create a Firebase project at [https://console.firebase.google.com](https://console.firebase.google.com)
2. Add an Android app with package name:
   - `com.safeprint.app`
3. Download `google-services.json`
4. Place it at:
   - `android/app/google-services.json`
5. Enable **Cloud Firestore** in the Firebase console
6. For initial testing, you can use permissive test rules and tighten them before production

### Firestore Collection

Captured payments are stored in:

- Collection: `gcash_notifications`

Each document contains:

| Field | Type | Description |
|-------|------|-------------|
| `amount` | string | Parsed payment amount (e.g. `PHP 1.00`) |
| `number` | string | Sender contact number |
| `rawText` | string | Full notification text |
| `capturedAt` | timestamp | Server timestamp when the record was saved |

The main [SafePrint](https://github.com/vincentperezzz/SafePrint) backend reads from this collection to verify GCash payments automatically.

## Install Dependencies and Run

```bash
flutter pub get
flutter run
```

Connect a physical Android device with USB debugging enabled, or select a connected device when prompted.

## Grant Notification Access

After the app opens:

1. Tap **Open Access Settings**
2. Enable notification access for **SafePrint**
3. Return to the app

If capture stops working after an update or reinstall:

1. Toggle notification access **OFF**, then **ON** again
2. Force close and reopen SafePrint
3. Disable battery optimization for SafePrint (required on some OEM devices)

## Expected Notification Format

The parser is tuned for GCash "money received" notifications. A typical supported message looks like:

```text
You have received PHP 1.00 of Gcash from CR*******E D. 09XXXXXXXXX
```

The parser is tolerant — if amount or number cannot be extracted, the raw notification text is still stored and displayed.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| No payments appearing | Confirm notification access is enabled and GCash notifications are not blocked |
| Firestore writes failing | Check `google-services.json`, internet connectivity, and Firestore rules |
| App killed in background | Disable battery optimization; some manufacturers aggressively kill listener services |
| Parsed fields show "(not parsed)" | Notification text may use a non-standard format — raw text is still captured |

## Release Build

Before publishing to the Play Store:

1. Set your final `applicationId` in `android/app/build.gradle.kts`
2. Register the same package name in Firebase
3. Use the matching `google-services.json` for that package
4. Configure release signing in `android/key.properties` (not committed to git)

Build a release APK:

```bash
flutter build apk --release
```

The output APK is at `build/app/outputs/flutter-apk/app-release.apk`.

## Security Notes

Do not commit Firebase config or signing secrets. The following are already ignored in `.gitignore`:

- `android/app/google-services.json`
- `android/key.properties`
- `**/*.jks`
- `**/*.keystore`
- `local.properties`

## Related Documentation

- [SafePrint main project](https://github.com/vincentperezzz/SafePrint) — web portal, backend, and full vendo system
- [SafePrint Deployment Guide](https://github.com/vincentperezzz/SafePrint/blob/main/deployment_guide.md) — server, printer, and network setup
