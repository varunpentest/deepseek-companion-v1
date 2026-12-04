# Security Policy

Because this project involves a floating overlay and handling API keys, security is our highest priority. We must protect our developers, our testers, and the end-users.

## 🚨 Ground Rules for Collaboration
1. **No Executables in Chat:** Do not share or ask others to run `.exe` or `.apk` files directly in the issue thread or Pull Requests.
2. **Plain Text & Public Links:** Code must be shared as plain text, GitHub Gists, or CodePen links.
3. **Pre-scan Everything:** All files (especially APKs) must be scanned using [VirusTotal](https://www.virustotal.com/) and/or [Hybrid Analysis](https://www.hybrid-analysis.com/) before review. Provide the scan links in the PR.
4. **Public Coordination:** All technical discussions, decisions, and PR reviews happen in the GitHub repository. No private DMs or emails for project coordination.

## 🔑 API Key Safety (BYOK)
- Your DeepSeek API key is stored locally on your device (using Android `EncryptedSharedPreferences`).
- The app only sends the key to the official DeepSeek API endpoints (`api.deepseek.com`). 
- **Never** paste your API key into GitHub issues, code commits, or public forums. If you accidentally commit a key, revoke it immediately in your DeepSeek account dashboard.

## 📱 APK Testing Rules
For QA testing (as proposed by the team, specifically for testing on budget Android devices):
- Only install APKs from the official **Releases** tab of this repository (or verified Gists).
- Verify the SHA-256 checksum of the APK if provided.
- Check the requested permissions before installing. **The app should only request `SYSTEM_ALERT_WINDOW` and `INTERNET`.** If it asks for Contacts, SMS, Storage, or Accessibility, do not install it and report the issue immediately.

## 🛑 Disclaimer
This is a community prototype. It is not affiliated with DeepSeek. Use at your own risk. The maintainers are not responsible for any bans or API charges incurred while using this software.
