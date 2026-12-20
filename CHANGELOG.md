# Changelog — CyKun Reader

This file documents the published releases of the **CyKun Reader** app.

## [1.4.6] — 2026-12-20 (build 21)

File: [`apk/cykun-reader-1.4.6.apk`](../apk/cykun-reader-1.4.6.apk) — Size: 71,341,299 bytes —
SHA-256: `8377ed75b9776129d840153a2670b1e690ffe6e4ea357cd30951b01040a521c3`

### Mandatory Update and Downloads

- Checks the version directly from the server when the app opens and resumes.
- Mandatory update dialog that cannot be skipped or dismissed with the back button; the download starts automatically without waiting.
- Splits the update file into 6 parts downloaded in parallel, with automatic resume for each part when the connection drops.
- Live download speed, estimated remaining time, download size, and percentage progress.
- Installs over the current version while preserving user data and reading progress.

### Search

- Smarter search that ignores hamza and Arabic diacritics.
- Saves recent searches on the device with the option to clear them.

### Offline Library and PDF Reader

- Shows used storage for saved PDF files.
- Deletes all saved files at once.
- Automatically remembers the last page you read.
- Jump directly to a page number.
- Eye-friendly night reading mode.

### Backups

- Share the backup code through your device apps.
- Preview what will be added before importing without deleting any data.

### Updates Feed

- Filter posts between "All" and "Unread".
- Mark all as read.

### General Improvements

- General stability and performance improvements.

---

## [1.0.0] — First Public Release

- First public release of CyKun Reader on GitHub Releases (asset: `CyKun-1.0.0.apk`).
- An Arabic academic library for cybersecurity students: academic map, subject path, and PDF reader.

> **Note:** Internal releases between 1.0.0 and 1.4.6 were delivered through mandatory in-app updates, and no source code is published for any version in this repository.
