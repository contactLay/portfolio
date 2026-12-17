# Android barcode scanner

A native Android app that turns a phone camera into a fast barcode scanner for courier-office parcel checklists and warehouse stock tools, and keeps working when the network drops.

## What it is

A small native app with two modes:

- **Parcel mode:** staff of a courier office open one of the day's parcel lists and scan every package; each scan is checked against the list on the server and the result shows on screen.
- **Warehouse mode:** a wine marketplace's own web tools (scan page and stock screens) run inside the app, and the native scanner feeds codes straight into the page.

## The problem

Scanning from a browser inside Telegram on Android was unreliable: the in-app WebView may never start the camera. Staff needed a scanner that starts at once, reads worn labels, keeps working in a back room without signal, and does not need a password typed on a shared phone.

## My role

Sole developer: the Android app, the server endpoints for device pairing, and the build and signing pipeline.

## Stack

Kotlin, Android SDK (min API 24, target 35), CameraX 1.4, ML Kit barcode scanning with the bundled model, Gradle Kotlin DSL, JUnit. Server side: Node.js, TypeScript and Express.

## Key features

- **On-device recognition:** CameraX with ML Kit's bundled model, so scanning works offline and without a Play Services download. Reads EAN-13, EAN-8, UPC-A, UPC-E, Code 128, Code 39, ITF and QR.
- **Pairing by QR, no passwords:** a manager shows a pairing QR in the team's Telegram Mini App; the app scans it and receives a 30-day device token scoped to one office.
- **Offline queue:** scans taken without network are stored on the device and sent oldest first every 20 seconds once the connection is back; sending stops at the first network error so the order is kept.
- **Continuous scanning:** a debounce gate accepts the same code again only after a short lockout (pure and unit-tested), with audible feedback and a list of recent results.
- **Warehouse mode:** the real web app in a WebView with its login kept in the cookie jar; scanned codes are injected into the page through a small JavaScript hook, with a typed-input fallback.
- **Small footprint:** no third-party HTTP library, just a compact JSON-over-HTTPS client.
- **Release pipeline:** unit tests run before packaging, release builds are signed with a private keystore, and each build produces a versioned APK plus an install QR. Distributed directly, not through Google Play.

## Architecture

```mermaid
flowchart LR
  MGR[Manager in Telegram Mini App] -->|pairing QR| APP[Android app<br/>CameraX + ML Kit]
  APP -->|30-day device token| API[Parcels API<br/>Node.js + Express]
  APP -->|scan| Q[(Offline queue<br/>on device)]
  Q -->|sync when online| API
  API --> PL[(Parcel lists)]
  APP --> WV[WebView<br/>warehouse tools]
  WV -->|code injected by JS hook| WEB[Marketplace web app]
```

---

Source code is private. Happy to walk through it on a call.
