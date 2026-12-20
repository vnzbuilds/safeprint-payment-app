# SafePrint Payment App

![SafePrint Payment App: GCash payment verification for SafePrint](docs/banner.webp)

**Android companion app for automated GCash payment verification in the [SafePrint](https://github.com/vnzbuilds/SafePrint) printing vendo system.**

📦 [Installation Guide](INSTALLATION.md)

---

## What This App Does

SafePrint Payment App is a Flutter Android application that listens for GCash payment notifications on a merchant phone, extracts payment details (amount, sender name, contact number), displays a local payment history, and syncs each capture to **Firebase Cloud Firestore**.

It acts as the payment verification bridge between a customer's GCash transfer and the SafePrint backend — no manual screenshot checking or copy-pasting of transaction details is required.

---

## Connected Project

This repository is the **mobile payment capture component** of [SafePrint](https://github.com/vnzbuilds/SafePrint), a privacy-focused, self-service printing vendo system developed as a capstone research project at **Batangas State University, The National Engineering University** (College of Informatics and Computing Sciences, Alangilan Campus).

| Repository | Role |
|------------|------|
| [vnzbuilds/SafePrint](https://github.com/vnzbuilds/SafePrint) | Web portal, Django backend, print queue, SNMP printer monitoring, admin dashboard |
| **This repo** (`safeprint-payment-app`) | Android app that captures GCash notifications and writes to Firestore |

**Researchers:** Crystaline M. Datu, Lovely C. Guerra, Jay E. Hosmillo, Vincent P. Perez  
**Funding:** Young LIFTers Program (YLP) Season 3

---

## The Problem It Solves

SafePrint customers pay for print jobs via **GCash** — the system's sole supported payment method. Verifying those payments manually (checking the merchant phone, matching amounts, confirming sender details) is slow, error-prone, and does not scale for a self-service vendo that is meant to run with minimal staff intervention.

Without automated payment capture:

- Shop staff must manually confirm every GCash transfer before a print job is released
- Payment verification delays the print workflow and undermines the self-service model
- Human error can lead to incorrect job approvals or missed payments

This app removes that bottleneck by turning GCash push notifications into structured, queryable payment records that the SafePrint backend can verify automatically.

---

## Why It Was Created

SafePrint was designed to replace insecure, manual printing workflows with a **LAN-based, self-service vendo** where customers upload PDFs, pay via GCash, and collect printed documents from labeled output trays — all with minimal human handling of sensitive files.

GCash does not provide a merchant webhook or open API suitable for a small research deployment. The practical alternative on Android is the **Notification Listener Service**, which can read incoming GCash alerts in real time when notification access is granted.

This app was built specifically to:

1. Capture GCash "money received" notifications as they arrive
2. Parse amount, masked sender name, and contact number from notification text
3. Persist records to Firestore so the SafePrint Django backend can match payments to pending print jobs
4. Provide a simple on-device payment log for debugging and operational visibility

---

## How It Works

```mermaid
sequenceDiagram
    participant GCash as GCash App
    participant Android as Android OS
    participant Listener as NotificationCaptureService
    participant Flutter as Flutter UI
    participant Firestore as Cloud Firestore
    participant Backend as SafePrint Backend

    GCash->>Android: Payment notification posted
    Android->>Listener: onNotificationPosted()
    Listener->>Listener: Filter GCash packages / content
    Listener->>Listener: Parse amount, number, raw text
    Listener->>Flutter: EventChannel payload
    Flutter->>Flutter: Display in payment history
    Flutter->>Firestore: Write to gcash_notifications
    Backend->>Firestore: Poll / query for matching payment
    Backend->>Backend: Approve print job
```

### 1. Notification capture (Kotlin)

`NotificationCaptureService` extends Android's `NotificationListenerService`. When a notification is posted, the service:

- Checks whether it originates from a known GCash package (`com.globe.gcash.android`, etc.) or contains GCash-related content
- Merges title, body, big text, and ticker fields into a single raw string
- Parses amount and contact number using regex patterns tolerant of common GCash message formats
- Publishes a structured payload to Flutter via an `EventChannel`

### 2. Flutter bridge and UI (Dart)

`MainActivity` exposes two platform channels:

- **MethodChannel** (`gcash_capture/methods`) — opens notification access settings and checks whether access is granted
- **EventChannel** (`gcash_capture/events`) — streams captured payment records to the Flutter layer

The Flutter UI displays an expandable payment history list. Each row shows timestamp, amount, masked sender name, and contact number.

### 3. Cloud sync (Firebase)

Each captured record is written to the Firestore collection `gcash_notifications` with:

- `amount`, `number`, `rawText`
- `capturedAt` (server timestamp)

The [SafePrint backend](https://github.com/vnzbuilds/SafePrint) reads these records to confirm that a customer has paid before routing the job to a printer.

---

## Features

- Real-time GCash notification capture via Android Notification Listener
- Regex-based parsing of payment amount and contact number
- Preserves masked sender name format from notifications (e.g. `CR*******E D.`)
- Expandable in-app payment history
- Automatic Firestore sync for backend payment verification
- Graceful fallback — raw notification text is stored even when parsing fails

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| UI | Flutter (Dart) |
| Native Android | Kotlin (`NotificationListenerService`) |
| Cloud | Firebase Core + Cloud Firestore |
| Platform | Android only (notification listener is not available on iOS/web) |

---

## Project Structure

| Path | Purpose |
|------|---------|
| `lib/main.dart` | App UI, platform channel bridge, Firestore writes |
| `android/.../MainActivity.kt` | MethodChannel / EventChannel setup |
| `android/.../NotificationCaptureService.kt` | Notification listener, parsing, event publishing |
| `android/app/src/main/AndroidManifest.xml` | Notification listener service declaration |
| `assets/logo/safeprint_logo.svg` | SafePrint branding |

---

## Getting Started

See the **[Installation Guide](INSTALLATION.md)** for prerequisites, Firebase setup, running on a device, granting notification access, and release build instructions.

For full SafePrint server, printer, and network deployment, see the [SafePrint Deployment Guide](https://github.com/vnzbuilds/SafePrint/blob/main/deployment_guide.md).

---

## Contact

- **Email:** safeprint2025@gmail.com
- **Location:** Golden Country Homes, Brgy. Alangilan, Batangas City, Philippines, 4200
