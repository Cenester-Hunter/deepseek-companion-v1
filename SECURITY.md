# Security Policy

Because this project involves a floating overlay and handling API keys, security is our highest priority.

## 🚨 Ground Rules for Collaboration
1. **No Executables in Chat:** Do not share or ask others to run `.exe` or `.apk` files directly in the issue thread or Pull Requests.
2. **Plain Text & Public Links:** Code must be shared as plain text, GitHub Gists, or CodePen links.
3. **Pre-scan Everything:** All files must be scanned using VirusTotal and/or Hybrid Analysis before review. Provide the scan links in the PR.
4. **Public Coordination:** All technical discussions, decisions, and PR reviews happen in the GitHub repository. No private DMs or emails for project coordination.

## 🔑 API Key Safety (BYOK)
- Your DeepSeek API key is stored locally on your device (using Android `EncryptedSharedPreferences`).
- The app only sends the key to the official DeepSeek API endpoints.
- **Never** paste your API key into GitHub issues, commits, or public forums. If you accidentally commit a key, revoke it immediately.

## 📱 APK Testing Rules
- Only install APKs from the official **Releases** tab of this repository.
- Verify the SHA-256 checksum of the APK if provided.
- Check the requested permissions before installing. The app should only request `SYSTEM_ALERT_WINDOW` and `INTERNET`. If it asks for Contacts, SMS, or Accessibility, do not install it and report the issue immediately.

## 🧪 Container Testing (QA)
QA may run builds in an isolated cloud container at the tester's own risk. A container is **not** a hardware-isolated VM and provides no absolute guarantee; it only reduces risk to personal hardware.
Container testing still follows all APK rules:
- Install only artifacts from the repository's Releases tab.
- Verify the SHA-256 checksum when provided.
- Pre-scan with VirusTotal and/or Hybrid Analysis and link the scan in the report.
- State the test environment (container vs. physical device) in every QA result; do not treat container results as equivalent to hardware-isolated verification.

## 🎨 Art & Naming Authorization
- Do not use third-party copyrighted characters, names, or artwork in the public repository without explicit written permission.
- `ARSMON` may be used only if confirmed original.
- Whale-girl art referenced from @MegaGatling-i2i requires explicit permission for public repo use; otherwise use a generic placeholder (geometric shape or open-source whale icon).
- The design lead must confirm art rights ownership before any asset is committed.
- All assets are shared via public links; no binary asset drops in chat without a public source link.

## 🛑 Disclaimer
This is a community prototype. It is not affiliated with DeepSeek. Use at your own risk.
