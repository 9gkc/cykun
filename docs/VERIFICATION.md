# Verification Guide — CyKun Reader

Before installing the app, it is recommended to confirm that the file is the official, unmodified build. The official file for version 1.4.6 is:

| Property | Value |
| :--- | :--- |
| File name | `cykun-reader-1.4.6.apk` |
| Size | 71,341,299 bytes (68.0 MB) |
| File SHA-256 | `8377ed75b9776129d840153a2670b1e690ffe6e4ea357cd30951b01040a521c3` |
| Package name | `com.alkarara.kunooze.library_app` |
| App version | 1.4.6 (build 21) |

## 1) Verify the File Checksum

### Windows (PowerShell)

```powershell
Get-FileHash .\cykun-reader-1.4.6.apk -Algorithm SHA256
```

### Windows (Command Prompt)

```bat
certutil -hashfile cykun-reader-1.4.6.apk SHA256
```

### Linux / macOS

```bash
sha256sum cykun-reader-1.4.6.apk
```

### Android

Use any Terminal app (such as Termux) or a checksum tool, and compare the output character by character with the value above.

The resulting checksum must match exactly:

```text
8377ed75b9776129d840153a2670b1e690ffe6e4ea357cd30951b01040a521c3
```

## 2) Verify the Signing Certificate (Advanced)

The app is officially signed with the Kunooze Library release certificate.

| Field | Value |
| :--- | :--- |
| Certificate subject (DN) | `CN=Kunooze Library, OU=Academic Digital Library, O=Ali Al-Karrar, L=Basra, ST=Basra, C=IQ` |
| Certificate SHA-256 | `d8886da84e1a83c4069ff1c8fc6e0546845da69b30517ef75140aeab0dcab87b` |
| Certificate SHA-1 | `9332d7b4f40cde60322bdb4fc3e0c44a69a61ac4` |
| Certificate MD5 | `910fcc8805158bdec410cb663b0e3d8a` |

Using Android SDK tools (for example `apksigner` from `build-tools`):

```bash
apksigner verify --print-certs cykun-reader-1.4.6.apk
```

Make sure the certificate SHA-256 matches the value above.

## Official Distribution Sources

- This repository: `apk/cykun-reader-1.4.6.apk`
- The repository's official Releases page.
- Mandatory in-app updates from inside the app.

Do not download the app from unknown sources, and never share passwords or verification codes with anyone.
