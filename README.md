# CandleRushAdmin

Solo-maintained Android admin app for CandleRush, built by **Mansi Sharma**.

## What it does

- Manages candle categories and subcategories
- Reviews customer orders and profile details
- Uses Firebase Authentication, Cloud Firestore, and Firebase Storage
- Uses a candle-brand logo and six matching project illustrations

Android application ID: `com.example.candlerushadmin`.

## Artwork

![CandleRush logo](assets/candlerush-logo.png)

| Candle collection | Candle maker | Scent range |
| --- | --- | --- |
| ![Handmade candle collection](assets/candle-collection.png) | ![Candle maker at work](assets/candle-maker.png) | ![Candle scent range](assets/scent-range.png) |

| Gift set | Evening glow | Studio inventory |
| --- | --- | --- |
| ![Candle gift set](assets/gift-set.png) | ![Candle at dusk](assets/evening-glow.png) | ![Candle studio inventory](assets/studio-inventory.png) |

## Firebase setup and access

The Android app is registered in Firebase project **Candles** (`candles-c8482`). Keep `google-services.json` local at `app/src/google-services.json`. Do not commit Firebase service-account credentials, private keys, passwords, keystores, or the Android client configuration.

Admin access is checked using a boolean Firebase custom claim named `admin`. Assign it only through a trusted Firebase Admin SDK process. Client navigation is not a security boundary. The claim must also be required in Firestore and Storage rules.

The customer app shares this Firebase project. The source package includes a Firestore rules template aligned to the observed customer app paths and an admin Storage rules template. Review and test both in the Firebase Emulator Suite against the complete app behavior before deploying. The existing project rules had expired, so database operations need valid deployed rules.

Firebase Storage may require a plan upgrade to restore bucket access. Check pricing and budgets before changing the plan. No billing change is included here.

## Build and tests

Use JDK 17 and Android SDK Platform 33. From the extracted Android project directory, run:

```powershell
.\gradlew.bat testDebugUnitTest assembleDebug
```

Place the matching local Firebase client configuration at `app/src/google-services.json` first. A GitHub Actions workflow in the source package runs the same test and debug-build tasks. It expects a repository secret named `GOOGLE_SERVICES_JSON`.

## Project diagram

![CandleRushAdmin architecture and data flow](CandleRushAdmin-architecture.svg)

The current source package is [CandleRushAdmin-Mansi-source-fixed.zip](CandleRushAdmin-Mansi-source-fixed.zip).
