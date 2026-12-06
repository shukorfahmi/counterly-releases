# Counterly releases

This repository holds the signed Android app files for **Counterly**, the app shop owners use to run their Counterly shop. It contains no source code.

**Install from the download page, not from this repository:** <https://shukorfahmi-portfolio.pages.dev/download/>

The download page has the install steps, what to expect on your phone, and when to stop and contact us.

## Current version

| | |
|---|---|
| App | Counterly (owner app), `my.com.counterly.owner` |
| Version | 1.0.0 (3) |
| File | `counterly-owner-1.0.0-vc3-prod.apk` |
| Size | 74,221,148 bytes |
| APK SHA-256 | `0672faf2bc8a2943bb31098ebff53f1b8c5489dac11e6d2c60d28917a9825537` |
| Signing certificate SHA-256 | `7B:58:B2:22:B0:D1:49:76:DA:F0:C7:B7:C4:57:10:D4:4B:BB:A2:5F:6B:48:4B:7A:94:DE:CC:B3:3F:7E:12:3B` |

Every Counterly update is signed with the same certificate. If a file's SHA-256 or certificate does not match the values above, do not install it.

## Checking a file on a computer

- Windows: `certutil -hashfile counterly-owner-1.0.0-vc3-prod.apk SHA256`
- macOS or Linux: `shasum -a 256 counterly-owner-1.0.0-vc3-prod.apk`
- Certificate (Android SDK build-tools): `apksigner verify --print-certs counterly-owner-1.0.0-vc3-prod.apk`

## Help

Shop owners: message us on the Counterly WhatsApp number you already use. Questions are not answered in this repository.
