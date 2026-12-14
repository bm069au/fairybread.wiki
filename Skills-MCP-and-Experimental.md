# 🧩 Skills, Plugins, MCP & Experimental Mode

## 1. Agent Skills (`SKILL.md`)
Open **Skills & Plugins** in the left sidebar to import reusable `SKILL.md` folders or `.zip` archives (e.g. from `agentskills.io` or `anthropics/skills`). Inspect any skill before toggling it ON — once enabled, every AI in Fairybread (GPT, Gemini, DeepSeek, Ollama) can use it automatically when relevant.

![Fairybread Skills, Plugins and Local Service Connectors](https://fairybread.me/screenshots/skills-plugins.jpg)

---

## 2. Local Service Connectors
Encrypted locally in your Windows DPAPI vault (**Settings & AIs → Email & Connected Apps**):
- **Email Search:** Gmail, Outlook, and IMAP search right from chat or voice.
- **Media & Home:** Jellyfin, Plex, TMDB, Home Assistant, GitHub, Brave Search, and custom REST connectors.

---

## 3. Two-Way MCP Bridge
Configure under **Settings & AIs → Advanced → External Apps (MCP)**:
- **Inbound MCP (Foreman Mode):** Let Google Antigravity, ChatGPT Desktop, Claude Desktop, or Grok call Fairybread's Multi-AI Council, Image Engine, Memory Palace, and Email Search — including async background jobs (`fairybread_submit_job` / `fairybread_job_status`).
- **Outbound MCP Client:** Connect Fairybread to external `stdio` or `HTTP/SSE` MCP servers with live tool discovery.

---

## 4. Experimental Mode & Sandboxed Self-Modding (`{}`)

![Fairybread Experimental Mode Live Multi-AI Council](https://fairybread.me/screenshots/experimental-council.jpg)

- **Experimental / Idle Mode:** An isolated RAM-only multi-AI workshop with strict token & dollar spend caps where AIs deliberate autonomously and leave notes in **Agent Mail**.
- **Natural-Language Self-Mod Intent Router (`{}`):**
  - **Read-only code inspection** works anytime you ask in Voice or Text.
  - **Sandboxed self-patching** is strictly locked behind toggling **`{}`** ON + explicit patch intent. An AI intent classifier distinguishes `chat` / `inspect` / `propose` / `patch`, runs 2-AI consensus review + `py_compile` preflight, and writes **only** to the isolated Tier-1 Sandbox (`C:\Palace_Idle_Sandbox\staging\` & `C:\Palace_Live\`) — never overwriting your Tier-2 master repository without owner review.
- **Drive & Folder Write Exclusions:** Lock off private or backup drives completely under **Settings & AIs → Security & Permissions → AI Access & Permissions**.
