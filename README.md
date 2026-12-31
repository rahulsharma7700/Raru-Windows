# Raru Windows · Android

**Experimental offline developer preview 0.1.0 — not a stable release**

An independently branded modification of [PocketNT](https://github.com/everettjf/PocketNT) (upstream commit e3bc04aca905eea0e8aa228b5cfa5eb488e2c851), designed to run compatible Windows ARM64 software on Android. Not affiliated with the upstream author or Microsoft.

## Downloads

- [**Download test APK (7.5 MB)**](./Raru-Windows-0.1.0-Test.apk) — open the file, then select **Download raw file**.
- [Complete corresponding source code ZIP](./Raru-Windows-0.1.0-Source.zip) — native engine, Android app, build scripts, notices and tests.
- [SHA-256 checksums](./SHA256SUMS.txt)
- [Build and security test results](./RARU-TEST-RESULTS.md)

## Installation / इस्तेमाल करने का तरीका

1. Try on a spare compatible ARM64 Android 10+ device (4 KB memory pages, compatible GPU, approximately 20 GB free storage).
2. Download and install the test APK. Do not disable Play Protect or other OS protections.
3. Open the app, select a Windows language, and obtain the matching Windows ARM64 ESD separately through the Microsoft link shown in setup. A valid Windows license is required. The Windows image is not bundled; download availability is unverified.
4. Select the ESD; the app verifies its length and SHA-256 before extraction.

## Security and limitations

- No Internet, microphone or broad storage permission in the APK. Automatic updates, external-intent file import, Android clipboard exchange and guest-to-Android handover are disabled.
- User-selected imports are size-limited and filename-validated; a SHA-256 fingerprint is not a malware scan. No automatic execution.
- 14 host-side security checks passed. Android build, native components, APK signature and archive checks passed.
- **No physical-device Windows startup, installation or guest application testing yet. No independent malware scan or full native-code security audit.** Guest applications share their environment; the app is not a security sandbox. Use trusted software only and avoid sensitive data.
- File export and cross-app sharing are deliberately disabled. The developer test signing key is not a production key; future differently signed builds may require uninstalling this app.

## Source and license

The source ZIP contains all corresponding modified source, build instructions and original notices. [GPL-3.0](./LICENSE) and [additional terms](./ADDITIONAL-TERMS.md) apply. No Microsoft Windows system image or Microsoft runtime binaries are distributed.

Please report non-sensitive test-device model, Android version and reproducible errors under Issues. Do not share private data or secret-bearing logs.
