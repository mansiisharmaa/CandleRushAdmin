# CandleRushAdmin

Android admin app for managing candle categories and viewing customer orders.

## Stack

- Kotlin and Android Views
- Firebase Authentication for email and password sign-in
- Cloud Firestore for categories, subcategories, orders, and customer lookups
- Firebase Storage for category and product images

The Android application ID is `com.example.candlerushadmin`.

## Project map

![CandleRushAdmin architecture and data flow](CandleRushAdmin-architecture.svg)

The Android app signs administrators in with Firebase Authentication, reads and edits catalog data in Cloud Firestore, and stores catalog images in Firebase Storage. Order views join order records with customer profiles. Firestore rules must grant the admin app access without exposing customer information to shopper accounts.

## Firebase setup

The intended Firebase project already exists as **Candles** (`candles-c8482`). Its Firebase Console has an Android app named **Admin** registered with the exact application ID used by this project. The local `app/src/google-services.json` is configured for that app and is intentionally excluded from Git by `.gitignore`.

1. For another checkout, download the Admin app's `google-services.json` from Firebase Console project settings and place it at `app/src/google-services.json`.
2. Email/Password sign-in is enabled in the existing project. The current Firestore rule expired on April 9, 2025, and denies client access now. Review and deploy rules that fit both this admin app and the customer app before expecting database reads or writes to work.
3. Firebase Storage is associated with the project, but the Firebase Console currently requests a plan upgrade to recover bucket access. Image uploads may require a billing-plan change. Check pricing and set budgets before upgrading.
4. Provision admin accounts through a trusted Firebase administration workflow. This app has a sign-in screen, but app navigation alone does not enforce an admin role.

The Firebase client configuration is not a service-account credential. Keep it local and never add service-account JSON files, private keys, keystores, or passwords to this repository.

## Build

Install JDK 17 and Android SDK Platform 33, then open the project in Android Studio or run:

```powershell
.\gradlew.bat assembleDebug
```

The build requires the local `app/src/google-services.json` file described above.

## Git

The canonical remote for this project is `https://github.com/mansiisharmaa/CandleRushAdmin.git`. Keep generated build output and local Firebase configuration out of commits.



## Image assets

![Candle placeholder artwork](assets/candle.jpg)

The `assets/` folder also includes the Android launcher icon variants.


### Standard launcher icons

| mdpi | hdpi | xhdpi | xxhdpi | xxxhdpi |
| --- | --- | --- | --- | --- |
| ![Standard mdpi launcher icon](assets/ic_launcher-mdpi.webp) | ![Standard hdpi launcher icon](assets/ic_launcher-hdpi.webp) | ![Standard xhdpi launcher icon](assets/ic_launcher-xhdpi.webp) | ![Standard xxhdpi launcher icon](assets/ic_launcher-xxhdpi.webp) | ![Standard xxxhdpi launcher icon](assets/ic_launcher-xxxhdpi.webp) |

### Round launcher icons

| mdpi | hdpi | xhdpi | xxhdpi | xxxhdpi |
| --- | --- | --- | --- | --- |
| ![Round mdpi launcher icon](assets/ic_launcher-round-mdpi.webp) | ![Round hdpi launcher icon](assets/ic_launcher-round-hdpi.webp) | ![Round xhdpi launcher icon](assets/ic_launcher-round-xhdpi.webp) | ![Round xxhdpi launcher icon](assets/ic_launcher-round-xxhdpi.webp) | ![Round xxxhdpi launcher icon](assets/ic_launcher-round-xxxhdpi.webp) |


## CandleRush brand and illustrations

![CandleRush logo](assets/candlerush-logo.png)

A warm, botanical visual direction for handmade candles, catalog imagery, and gifting.

| Candle collection | Candle maker | Scent range |
| --- | --- | --- |
| ![Handmade candle collection](assets/candle-collection.png) | ![Candle maker at work](assets/candle-maker.png) | ![Candle scent range](assets/scent-range.png) |

| Gift set | Evening glow | Studio inventory |
| --- | --- | --- |
| ![Candle gift set](assets/gift-set.png) | ![Candle at dusk](assets/evening-glow.png) | ![Candle studio inventory](assets/studio-inventory.png) |
