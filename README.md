# DOLITO ICE WORLD – Offline Order Book

A separate Android app for shop staff to take spoken orders from customers, calculate bills, save orders on the device, and track kitchen preparation.

## Included
- Touch-friendly dish selection with quantity plus/minus controls.
- Automatic bill totals.
- Local saved order history.
- Kitchen preparation checklist.
- Menu bundled inside the app; no customer QR, customer login, Firebase, or internet connection is required for normal ordering.

## Ice-pop prices
- Regular ice pops: ₹10.
- Any ice-pop name containing “Nuts”: ₹15.
- Cerelac: ₹15.

Other menu sections and prices are transcribed from the three supplied printed menu photos.

## Android APK
The GitHub Actions workflow **DOLITO Offline Order Book APK** builds a debug APK. After a successful run, download the artifact named **DOLITO-OFFLINE-ORDER-BOOK-APK** from the run's Artifacts section.

## Build configuration
- Android application ID: `com.dolito.offlineorders`
- Minimum Android: 6.0 (API 23)
- Compile/target SDK: 35
- Java: 17
- Gradle: 8.9

This repository is independent of the existing DOLITO ICE WORLD QR-ordering production app.
