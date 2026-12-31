# Raru Windows 0.1.0 — build verification

Date: 2026-12-31. Unreleased developer preview, not a production release.

- Native Android ARM64 build: completed.
- Windows guest shell and 18 driver DLLs: built, including ARM64EC drivers.
- Android resources, Java, DEX, package signing and alignment: passed.
- Android API check: 4926 uses, zero not in API 29.
- Source text consistency: 350 texts in 25 languages; zero problems.
- APK signature: v2 and v3 verified (local test key, RSA 3072).
- APK archive: all 27 expected essential entries present; ZIP integrity passed; no bundled ESD, WIM or ISO.
- Manifest: non-debuggable, backup disabled, cleartext disabled. Network-state, foreground service, wake lock and notifications remain; Internet, microphone, broad shared storage and privileged keyboard capture permissions absent.
- Physical-device Windows installation, guest programs, actual permission enforcement and runtime integration: NOT TESTED (no phone available). No Android emulator used. No independent malware scan or full native security audit. Do not use untrusted executables or sensitive data. Official ESD availability unverified.

## APK integrity

SHA-256 (Raru-Windows-0.1.0-Test.apk):
36711c9f4a51fc4c3a677ea56744c0d72505b43229c2ce46d0ce1e3c1b8a2ba8

APK signing certificate SHA-256:
a52437ff7782cf167776fbcf440bea1a5c79f60c97b333d08dcaca433e37e4d6

## File import / image verification checks (host JVM)

PASS 1: verified copy exact content
PASS 2: wrong SHA256 rejected
PASS 3: oversize image rejected
PASS 4: truncated image rejected
PASS 5: cancellation
PASS 6: path traversal neutralized
PASS 7: bidi character removed
PASS 8: Windows reserved name avoided
PASS 9: import name and digest
PASS 10: no overwrite on duplicate
PASS 11: original preserved
PASS 12: file size cap
PASS 13: temporary file removed on failure
PASS 14: symlink directory rejected
14 tests passed
