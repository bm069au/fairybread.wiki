# 🎙️ Voice Mode, Accessibility & 3D Avatar Stage

Fairybread separates **Full Spoken Conversation** from **Hands-Free Accessibility Typing** so every user gets the exact workflow they need.

---

## 1. Three Clean Speech Modes
Accessible from the **top `Voice Modes` menu** or the **microphone chevron (`🎤 ▾`)** on the composer:

1. **Full Conversation (Speak & Voice Reply):** Two-way hands-free voice chat with live spoken replies, automatic barge-in, and optional 3D Voice Avatar Stage.
2. **Speak & Auto-Send (No Voice Reply):** Talk naturally and Fairybread automatically sends your message — the AI replies **on screen only** (no spoken audio, **never** pops up the 3D Avatar window). Built for fast hands-free use and users with typing/mobility barriers.
3. **Dictate to Box (Manual Send):** Streams your spoken words into the typing box so you can review or edit before sending (also suppresses the 3D Avatar window).

---

## 2. Speech-to-Text (STT) & Google Gemini Transcribe
- **Built-In Fast STT:** Uses Groq Whisper, OpenAI Whisper, or **Google Gemini Transcribe 1 (`gemini-transcribe-1`)** with a user-approved **custom vocabulary** (up to 1,000 terms pulled strictly from core Fairybread terms + your configured `always_included_words`).
- **Opt-In Real-Time Streaming (`gemini-transcribe-live-1`):** Enable **Settings & AIs → Voice Mode → Audio & Microphone → Use Gemini Transcribe Live 1 streaming STT (Beta)** to stream 16 kHz mono PCM over WebSockets with TTS echo gating, 45-second idle auto-close, and automatic clip fallback.
- **Smart Whisper Hallucination Filter:** Automatically filters quiet-room phantom clicks/breaths (e.g. lone `"Thanks."`, `"All right."`, `"I"`, `"um"`, `"uh"`) on clips up to `3.2s` without ever touching real sentences.

---

## 3. Editable Vocal Commands & Instant `"Stop"` Interrupt
Open **Settings & AIs → Voice Mode → Voice Filters & Commands** to customize:
- **Stop / Interrupt Speaking phrases** *(default: `"stop"`, `"stop talking"`, `"quiet"`, `"shut up"`, `"hold on"`, `"enough"`, `"got it"`)*: Immediately silences AI speech without sending a message to the AI, dropping you straight back to `Listening`.
- **Submit / Undo / Clear / Newline phrases** for hands-free dictation.
- **Ignored Physical Noises & Spoken Fillers** (with optional red-strikethrough visual display via `Ctrl+Alt+F`).

---

## 4. 10 TTS Engines & 3D Voice Avatar Stage

![Fairybread Live Voice Mode and 3D Voice Avatar Stage](https://fairybread.me/screenshots/voice-avatar.jpg)

- **10 TTS Engines:** OpenAI Neural (streaming PCM), Deepgram Flux / Aura-2, Cartesia Sonic, ElevenLabs, **Google Gemini Neural (2-sentence pipelined streaming)**, Groq Orpheus, Mistral Voxtral, DeepSeek Neural, OpenRouter Audio, and free offline Windows SAPI 5.
- **3D Voice Avatar Stage:** Clean 2-pill top header — **Left pill** shows your single active AI model (`🧠 OpenAI · GPT-6.3 Astra ▾`), **Right pill** shows your clearly labelled **Speech Engine (`🔊 Speech: Gemini ▾`)**, plus ⚙️ Settings and 📌 Always-on-Top Pin.
- **Screenshots in Voice Mode:** Paste (`Ctrl+V`) or drop screenshots right into chat while Voice Mode is active — Fairybread routes them seamlessly through your Vision AI without kicking you out of Voice Mode.
