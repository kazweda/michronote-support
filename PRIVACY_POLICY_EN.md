---
title: Privacy Policy - MiChroNote
description: Privacy Policy for the MiChroNote app. This document describes how personal data is collected, used, and protected.
version: 1.2
lastUpdated: 2026-12-15
lang: en
updatedLabel: Last updated
assetDepth: 2
---

# Privacy Policy

## Overview

**MiChroNote** is a personal notebook app for writing down historical events on a map by era and place. This policy describes how the app collects, uses, and protects personal data.

---

## 1. Data Collection

### 1.1 Data Stored Locally (User Input and Automatic Records)

**Following the principle of minimal data collection, the app handles only the following:**

| Data Type | Collection Method | Purpose | Storage |
|---------|--------|------|-------|
| Event title, date, notes, source, tags | User input | Managing your notes | Local storage on the device |
| Event place (latitude and longitude on the map) | User input | Showing the event on the map and its historical place name | Local storage on the device |
| Sample events | Initial data (editable and deletable by the user) | Showing the events that mark the start of each era | Local storage on the device |
| Identifier (a random string) | Automatic | Telling events apart and importing backups | Local storage on the device |
| Metadata<br/>(created, updated, and moved-to-trash date/time) | Automatic | Managing your notes, the trash, and importing backups | Local storage on the device |
| Date/time of the last backup | Automatic (when an export is completed) | Showing the last backup date and reminding you to export | App settings on the device |
| Whether the purchase has been made | Automatic (when purchasing or restoring, and when checked at launch) | Removing the limit on the number of events (Section 3.3) | App settings on the device |

The identifier is created for each event. It does not identify you or your device.

The date/time of the last backup is used only on the device, to show it and to remind you to export. It is not included in the backup file and is never sent.

### 1.2 Data We Do Not Collect

The app **never collects** the following:

- ❌ Personally identifiable information such as name, address, or phone number
- ❌ User profiles or credentials
- ❌ Device location (for places on the map, only the position you choose yourself is stored)
- ❌ Device IDs (including for analytics)
- ❌ Usage data (access frequency, time spent, etc.)
- ❌ Cookies or tracking

---

## 2. Data Storage

### 2.1 Local Storage (On the Device)

**Everything you write is stored on your device.**

- **Technology**: SQLite database (drift)
- **Location**: Inside the iOS/Android app sandbox
- **Owner**: You (deleted automatically when the app is uninstalled)

The app does not create backups automatically. To prepare for a device change or failure, please export a backup (Section 4.3).

### 2.2 Cloud Sync

The first released version does not sync with the cloud.

Sync to the app-specific storage of iCloud (iOS) and Google Drive (Android) is planned for the future. Data would go to your own account, never to a server managed by the developer. If sync is added, this policy will be updated and the change announced first.

### 2.3 Network Access for Displaying the Map

To display the map, the app downloads map data (map shapes and place names based on OpenStreetMap) and font data for drawing place names from the servers of [OpenFreeMap](https://openfreemap.org/).

- Only map data is downloaded. Your notes are never sent
- When downloading, the provider's server receives information such as your IP address, the area of the map being displayed, and your device type
- OpenFreeMap is operated by Hyperknot Software Kft. (Hungary). According to [OpenFreeMap's privacy policy](https://openfreemap.org/privacy/), server logs are deleted after 7 days (up to 30 days while responding to misuse), and Cloudflare may be used to deliver the data. How the provider handles this information is governed by the privacy policies of OpenFreeMap and Cloudflare
- Downloaded map data is temporarily stored in the app's own storage on your device to display the map faster
- Communication uses SSL/TLS

### 2.4 Opening Links in Sources

When you tap a URL written in an event's source, the page opens in your device's browser. The browser communicates with the page; the app does not send your notes. How the opened site handles information is governed by that site's privacy policy.

---

## 3. Data Sharing

### 3.1 Sharing with Third Parties

**Your notes are never shared with third parties.** The developer cannot access your notes either.

### 3.2 Advertising and In-App Purchases

**The app does not include advertising.** No mechanism that tracks you, including ad SDKs, is built into the app.

You can write up to 50 of your own events for free (sample events do not count). Buying the one-time in-app purchase "Unlimited Events" removes this limit. How information is handled when you make a purchase is described in Section 3.3.

### 3.3 Purchase Information

"Unlimited Events" (one-time purchase) is purchased through the App Store (iOS) or Google Play (Android), and payment information (such as credit card numbers) is managed by Apple / Google. The developer does not collect or store the purchaser's personal information such as name or email address within the app.

- **What the app handles**: The app checks the App Store / Google Play purchase records on the device, and stores only whether the purchase has been made (Section 1.1) on the device. Purchase records and this flag are never sent to the developer's servers or anywhere else
- **Number of events**: Whether you have reached the limit is counted only on the device; the number of events is never sent
- **iOS**: Through App Store Connect, the developer cannot obtain information that identifies individual purchasers (only aggregated sales data is available)
- **Android**: Due to how Google Play works, for the purpose of handling refunds and order management, the developer may be able to see the purchaser's email address, etc. in the Google Play Console's "Order management" screen

The privacy policies of Apple (App Store) / Google (Google Play) also apply to how purchase information is handled.

---

## 4. Your Rights

### 4.1 Right of Access

You can access your data in the following ways:

1. **In the app**: View everything you have written at any time
2. **Backup file**: Export all your events (including those in the trash) in JSON format (Section 4.3)

### 4.2 Right to Erasure

| Method | Scope | Timing |
|-----|------|---------|
| Deleting in the app | Moves selected events (including sample events) to the trash (the content stays on the device) | Immediately |
| Permanently deleting from the trash | Deletes the content of selected events, or of all events in the trash | Immediately |
| Import and replace | Replaces the data on the device with the backup; events not in the backup are moved to the trash | When importing |
| Uninstalling the app | All local data | When the app is deleted |

**About deleted events**:
- Deleted events are moved to the trash with their content, and can be restored from the trash
- Events permanently deleted from the trash have their content (title, date, place, notes, source, tags) removed from the device and cannot be restored

### 4.3 Right to Data Portability

You can export all your events (including those in the trash) to a file at any time. The exported file is in JSON format and can be processed with other tools. The tags on each event are included.

**Exporting**

1. Open the menu with the menu button at the top left, and choose "Backup & restore" (バックアップと復元)
2. Tap "Export" (書き出す)
3. On the share screen, choose "Save to Files" or another option, and pick where to save

The date/time of the last backup is recorded only when saving or sending is completed. It is not recorded if you just close the share screen.

**Importing**

On the same Backup & restore screen, tap one of the following and choose an exported file:

- **Import and merge** (合わせて読み込む): Imports the backup while keeping the current data. If the same event exists in both, the one updated more recently is kept (its tags are kept along with it)
- **Import and replace** (置き換えて読み込む): Replaces the current data with the backup. Events not in the backup are not deleted but moved to the trash. A confirmation screen appears before importing

**Backup reminders**

If 10 or more events have changed since the last backup, or if 30 or more days have passed and at least one event has changed, a badge appears on the menu to remind you to export (if you have never backed up, the reminder appears after 10 changes). This is decided only on the device; the number of changes and similar information are never sent.

---

## 5. Security

### 5.1 Encryption

The app does not implement its own encryption layer. Data protection relies on the mechanisms provided by the OS and platform:

- **Local data**: OS sandbox, device encryption, and screen lock (iOS/Android)
- **When downloading map data**: SSL/TLS

Exported backup files are not encrypted. You choose where to save them (files on the device, cloud storage, etc.), and their protection depends on that location.

### 5.2 Reporting Security Issues

If you discover a security vulnerability, please report it privately to the following email address rather than in a public issue:

```
support (at) netplan.co.jp
```

---

## 6. Compliance with Privacy Laws

### 6.1 Japan's Act on the Protection of Personal Information

The app complies with the following:

| Law | Scope | Status |
|-----|---------|------|
| **Act on the Protection of Personal Information** | Acquisition and use of personal data | ✅ Compliant*1 |
| **GDPR** | Users in the EU | ✅ Compliant*2 |
| **Children's protection** | Under 18 | ✅ No personally identifiable information collected |

*1: Stored locally only, not shared with third parties  
*2: Users in the EU are protected by the same privacy principles described above

### 6.2 Regions Covered by This Policy

- Japan
- All other countries (including regions covered by the GDPR)

---

## 7. Changes to This Privacy Policy

Any changes to this policy will be recorded in this document, and the date of the change will be reflected in "Last updated".

---

## 8. Contact

If you have questions or concerns about privacy or security, please contact us at:

```
support (at) netplan.co.jp
```

---

## 9. Policy Version History

| Version | Date | Changes |
|---------|-----|---------|
| 1.2 | 2026-12-15 | Sections 1.1 and 4.2: Renamed "memo" to "notes" to match the app. Section 4.3: Renamed the menu item and screen from "Backup & Restore" to "Backup & restore" to match the app |
| 1.1 | 2026-12-12 | Section 4.3: Renamed the menu item and screen from "Backup" to "Backup & Restore" to match the app |
| 1.0 | 2026-12-10 | Removed the draft note at the top, as the version to be published. Section 1.1: Added whether the purchase has been made. Section 3.2: Changed the planned one-time purchase for cloud sync to a one-time in-app purchase that removes the limit on the number of events (up to 50 of your own events for free; sample events do not count). Added Section 3.3: How payment information is handled, what purchase information the app handles, and that the number of events is never sent |
| 0.9 | 2026-12-09 | Renamed the app from "Rekisi Map Note" (歴史マップノート) to "MiChroNote". Overview: Described the app without limiting it to Japanese history |
| 0.8 | 2026-12-07 | Section 2.3: Changed the map provider from the planned GSI Tiles (Geospatial Information Authority of Japan) to OpenFreeMap. Added the operator, what the provider receives and how it is handled, and that downloaded map data is temporarily stored on the device. Section 5.1: Changed "map images" to "map data" |
| 0.7 | 2026-11-13 | Sections 1.1 and 4.2: Added tags, now that the app can tag events. Section 4.3: Stated that exported files include tags, and how tags are handled when importing and merging |
| 0.6 | 2026-11-11 | Section 2.4: Added that tapping a URL in a source opens it in the device's browser, and that the browser handles the communication and your notes are not sent |
| 0.5 | 2026-11-10 | Sections 1.1 and 4.2: Removed tags and user-editable era definitions, which the app does not have yet. Section 4.1: Changed what can be exported to "all your events (including those in the trash)" to match Section 4.3. Section 4.3: Removed the note about era definitions and tags |
| 0.4 | 2026-11-10 | Section 1.1: Added the date/time of the last backup, and stated that it is not included in the backup file and is never sent. Sections 4.2 and 4.3: Renamed "Replace" and "Merge" to "Import and replace" and "Import and merge" to match the app. Section 4.3: Added the steps for exporting and importing, what is exported, and backup reminders |
| 0.3 | 2026-10-29 | Changed the opening note to the planned in-app purchase. Section 3.2: Stated that the app does not include advertising, and added the planned in-app purchase (a one-time purchase for cloud sync) |
| 0.2 | 2026-10-29 | Section 1.1: Added sample events, the identifier, and the moved-to-trash date/time. Section 2.1: Added the storage technology (SQLite / drift) and that the app does not create backups automatically. Section 2.2: Stated that the first release has no sync, with iCloud / Google Drive planned. Section 4: Added the trash, permanent deletion, JSON export, and replace/merge when restoring. Section 5.1: Stated that backup files are not encrypted |
| 0.1 | 2026-10-29 | Created a pre-release draft |

---

**This policy will be updated as the app develops.**
