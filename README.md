# ARSMON PROJECT (DeepSeek Companion v1)

A lightweight, floating Android AI companion that acts as a quick UI for the DeepSeek API. This is a community-driven, open-source project. It is **not** an official DeepSeek application.

## 🎯 Project Scope (v1 - Safe Prototype)
The goal of v1 is to build a "Safe Prototype" focusing on three core pillars:
1. **Floating Overlay:** A draggable avatar that sits on top of other apps (requires `SYSTEM_ALERT_WINDOW` permission).
2. **BYOK Chat:** Tap the avatar to open a mini-chat. Users must provide their own DeepSeek API key (Bring Your Own Key). Keys are stored locally on the device using `EncryptedSharedPreferences` and are never sent to third-party servers.
3. **Kill Switch:** A permanent, always-visible "STOP" button to immediately terminate any AI generation and close the overlay.

### 🚫 Out of Scope for v1 (Roadmap for v2)
To ensure maximum security and stability, the following features are strictly **excluded** from v1:
- No Accessibility Service screen reading (no reading other apps).
- No autonomous actions or proactive speaking.
- No backend servers (the app is 100% client-side).
- The complex "Emotional State Machine" and autonomous movement (reserved for `ROADMAP.md`).

## 🤝 The Team & Collaboration Model
We are a volunteer team keeping everything public and transparent.
- **Engineering:** Core code, architecture, and APK builds.
- **Management & QA:** Repo management, documentation, and real-device testing on budget Android devices.
- **Design & Art:** UI/UX layout, overlay assets, and branding.
- **Oversight:** Community visibility, safety checks, and rule enforcement.

## 🛡️ Security First
Please read our [SECURITY.md](SECURITY.md) before contributing or testing. 
No executables (`.apk`, `.exe`) are run directly by contributors; code is shared via public links, and all files are scanned via VirusTotal.

## 🚀 How to Contribute
1. Read the `SECURITY.md` rules.
2. Fork the repository.
3. Create a feature branch (`git checkout -b feature/amazing-feature`).
4. Commit your changes (`git commit -m 'Add some amazing feature'`).
5. Push to the branch (`git push origin feature/amazing-feature`).
6. Open a Pull Request.
