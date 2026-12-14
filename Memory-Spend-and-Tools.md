# 🏛️ Memory Palace, Spend Ledger & On-Demand Tools

## 1. 100% Local Memory Palace
- Every conversation, pinned fact, mascot reference, and your editable **Living User Profile** is indexed locally on your own drive in SQLite FTS5 (`memory.db`).
- **Zero Cloud Lock-In:** Your memory works identically across OpenAI, Gemini, DeepSeek, Grok, Mistral, and local Ollama.
- **`$0.00` Free-Agent Fast Recall:** When an answer already exists in your Memory Palace, Fairybread can retrieve it locally without burning frontier tokens.
- **No-History & Tangent Modes:** Toggle off-the-record chats anytime when you don't want a turn saved to memory.

---

## 2. Live Spend Ledger & Cost Tickers
- **Real-Time Tracking:** Watch exact token counts and dollar spend live on the bottom bar (`Tokens` · `Conv: ~$0.000` · `Voice: ~$0.000`).
- **Full Spend Ledger:** Open **Tools → API Usage & Spend Ledger…** (or click **`Spend Ledger…`** inside *Voice Mode → Audio & Microphone*) to inspect accumulated spend by provider/model (including exact rates for `gpt-6.3-astra`, `gemini-transcribe-1`, and `gemini-transcribe-live-1`) and reset your local counter anytime.

---

## 3. On-Demand Natural-Language Tools (Zero Prompt Bloat)
Fairybread does **not** stuff your settings or source code into every prompt. Instead, AIs call lightweight local tools **only when you ask**:
- **Inspect & Change Settings Naturally:** Ask *"What image engine am I using?"* or *"Switch my default image engine to Nano Banana 3 Pro"* — the AI calls `[TOOL: inspect_settings]` or `[TOOL: set_setting {"key": "...", "value": "..."}]` behind the scenes (strictly allowlisted, zero regex tag leakage, works even in normal chat).
- **Inspect Fairybread's Source Code (Voice & Text):** Ask *"Look at your own code and self-analyse how voice mode works"* in either Voice Mode or Normal Text Mode — the AI calls read-only source tools (`list_source_files`, `search_source_code`, `read_symbol`, `read_source_file`) on demand without needing `{}` toggled ON.
- **Live `/` Slash-Command Autocomplete:** Type `/` in the composer to open a filterable command popup (`Up/Down/Enter/Tab/Esc`), or browse all commands under **Help → Slash Commands & Voice Commands…**.

---

## 4. 18+ Built-In Color Themes & Custom JSON Skins
Switch themes anytime under **View → Theme** (including Deep Ocean Abyss, Velvet Rose, Catppuccin Mocha, Nord Frost, Tokyo Night, Synthwave '84, and custom `.json` skins):

![Fairybread 18+ Built-In Color Themes](https://fairybread.me/screenshots/themes-menu.jpg)
