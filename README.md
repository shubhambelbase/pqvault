# PQVault

**Offline Post-Quantum Password Manager & 2FA Authenticator for Android**

Encrypted on-device with **X25519 + ML-KEM-768**, **ML-DSA-65**, **Argon2id**, and **AES-256-GCM**. No cloud account, no telemetry, no internet permission required.

## Download

- **Latest Signed Release APK:** [`releases/pqvault-release.apk`](releases/pqvault-release.apk) (`7.8 MB`, Android 10+ / API 29+)
- **APK SHA-256:** `c18fa4021c2d61b8c8dbd48c372c93d44bc17d9f59896401643a51c1d7f6332f`
- **Signing Cert SHA-256:** `f00d7b79b496a7745a4ea64d94f99c596c1b5413a52f3f2d7dae88c4040ebfa2` (RSA-4096, APK Signature Scheme v3)
- Verify checksums with [`releases/SHA256SUMS.txt`](releases/SHA256SUMS.txt).

## Key Features

- **Post-Quantum Encrypted Vault (`.pqvault`)** — Argon2id key derivation, AES-256-GCM encryption, hybrid X25519 + ML-KEM-768 KEM, and ML-DSA-65 integrity signatures.
- **Android & Browser Autofill** — Fill logins in native apps and browsers (Chrome, Brave, Firefox, Edge, etc.).
- **Installed App Picker & Anti-Clone Pinning** — Pick installed apps from a list and pin their APK signing certificates to block fake lookalike clones.
- **Direct QR 2FA & Live TOTP Autofill** — Scan QR codes from the top bar, import `otpauth://` links directly from websites, and autofill live 6-digit verification codes.
- **Strong Password Suggestions & Auto-Save** — Generate 20-character passwords on signup/new-password forms and save them directly to PQVault.
- **Offline Emergency Recovery Kit & Encrypted Local Sync** — Export a printable PDF recovery kit and sync your encrypted `.pqvault` file via Android's Storage Access Framework.
- **Light & Dark Themes** — Clean minimal interface defaulting to Light mode.

## Quick Setup (Autofill)

1. Install **`pqvault-release.apk`** (if you previously installed a debug build, uninstall it first).
2. Create your vault and save your **Emergency Recovery Kit**.
3. Open **Settings → How to Setup** inside PQVault:
   - Turn on **PQVault** in **Android Autofill Settings**.
   - In **Chrome / Brave**, go to **Settings → Autofill services → Autofill using another service** and restart the browser.
4. Keep PQVault unlocked when using autofill. *(Note: Chrome blocks third-party autofill in Incognito tabs by design.)*

## Verify Your Download

```bash
sha256sum pqvault-release.apk
# Expected: c18fa4021c2d61b8c8dbd48c372c93d44bc17d9f59896401643a51c1d7f6332f
```
