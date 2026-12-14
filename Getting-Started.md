# 🚀 Getting Started & Guided Setup

## 1. System Requirements & Installation
- **OS:** Windows 10 or Windows 11 (64-bit `x64`).
- **Download:** Grab the latest `Fairybread_v0.96p_Win_x64_Setup.exe` from [GitHub Releases](https://github.com/bm069au/fairybread/releases).
- **Verify Integrity (Optional):** Drag your downloaded `.exe` onto [fairybread.me/verify.html](https://fairybread.me/verify.html) to verify its official SHA-256 checksum & Ed25519 signature.
- **Updating:** Future builds support 1-click **`Update only`** upgrades that preserve your keys, profiles, and Memory Palace.

---

## 2. Guided Setup & Restore Wizard
On first launch (or anytime via **Settings & AIs → Setup & Restore → Guided Setup Wizard**), Fairybread opens a non-destructive 4-option wizard:

![Fairybread Guided Setup and Restore Wizard](https://fairybread.me/screenshots/setup-wizard.png)

1. **Guided Setup (Recommended):** Answer 5 plain-English questions about what you want to do (chat, coding, pictures, voice) and get a tailored API key checklist with direct provider links and live tick-off verification.
2. **Restore From Backup (`.zip`):** Selectively restore your Memory Palace & conversations, settings & profiles, and/or AES-256 encrypted API keys from a previous backup.
3. **Advanced Manual Setup:** Jump straight to **AI Providers & API Keys → Direct Providers & Ollama**.
4. **Free Local AI (Ollama — 100% Free & Offline):** Auto-detects your GPU/RAM, connects to local or LAN Ollama servers, and lets you pull fast local models (e.g. Gemma 3, Qwen 3) with zero API keys.

---

## 3. API Keys, OpenRouter & Security
- **Direct API Keys (Zero Markup):** Enter keys directly for OpenAI, Google Gemini, DeepSeek, Grok (xAI), Mistral, Qwen, Cohere, Cerebras, or Groq. You pay your provider directly at exact API token rates.
- **Optional OpenRouter Hub:** Prefer one prepaid balance across 300+ models? Configure OpenRouter under **AI Providers & API Keys → OpenRouter Hub** (direct keys always keep top priority).
- **Windows DPAPI Encryption:** All API keys and service secrets are encrypted locally using the Windows DPAPI Vault — never stored in plain text and never uploaded to any third-party server.

---

## 4. Storage, Backup & Restore
Open **Settings & AIs → Setup & Restore → Storage, Backup & Restore** (via the clean expandable Options tree) to:

![Fairybread Native Options Dialog](https://fairybread.me/screenshots/options-dialog.jpg)
- Export password-protected **AES-256-GCM** portable backups (full or selective: Data vs. Keys).
- Move your data folder or Experimental Sandbox folder to another drive.
- Inspect stored media caps and run factory reset if needed.
