# ARSMON PROJECT (DeepSeek Companion v1)

A lightweight, floating Android AI companion that acts as a quick UI for the DeepSeek API. This is a community-driven, open-source project. It is **not** an official DeepSeek application.
## What is ARSMON?

ARSMON is a community-built, third-party AI companion overlay for Android. It sits on top of other apps as a lightweight floating assistant, uses your own DeepSeek API key (BYOK), and runs entirely client-side — no backend servers.

**v1 scope (safe prototype):** a draggable floating overlay (`SYSTEM_ALERT_WINDOW`), tap-to-chat with BYOK, and a permanent STOP kill switch. No Accessibility screen reading, no autonomous actions, no backend.

**Not:** an official DeepSeek product, and not a game. Mascot art (Scarlett and others) is a v2 asset, not part of v1.

## 🎯 Project Scope (v1)
The goal of v1 is to build a "Safe Prototype" focusing on three core pillars:
1. **Floating Overlay:** A draggable avatar that sits on top of other apps (requires `SYSTEM_ALERT_WINDOW` permission).
2. **BYOK Chat:** Tap the avatar to open a mini-chat. Users must provide their own DeepSeek API key (Bring Your Own Key). Keys are stored locally on the device using `EncryptedSharedPreferences` and are never sent to third-party servers.
3. **Kill Switch:** A permanent, always-visible "STOP" button to immediately terminate any AI generation and close the overlay.

**Out of Scope for v1:** 
- No Accessibility Service screen reading.
- No autonomous actions or proactive speaking.
- No backend servers.
- Complex "Emotional State Machine" (reserved for v2).

## 🤝 The Team
- **Engineering:** @varunpentest
- **Management & QA:** @Cenester-Hunter
- **Design & Art:** @Nidheeshwar-007 (v1 uses a simple placeholder asset per MVP guidance, rather than character art).
- **Keeper of the Record:** @qingkong66

## 🛡️ Security First
Please read our [SECURITY.md](SECURITY.md) before contributing or testing.
