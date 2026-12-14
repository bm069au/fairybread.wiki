# 🎨 Flagship Image Studio & Attachments

## 1. ChatGPT-Grade Flagship-First Image Engine
Fairybread's image pipeline defaults to **1× Flagship High-Res (`1024×1024`)** so your very first render looks publication-ready:
- **Composer Mode Pill:** Click `🖼 1×` to cycle **`🖼 1×` (Flagship Final)** → **`🎨 3×` (3 Medium Drafts)** → **`🎨 Auto`**.
- **Supported Cloud & Local Renderers** (*Settings & AIs → Image Engine*):
  - **OpenAI `gpt-image-2.6-sunburst`** *(Primary & Draft Default)*
  - **Google Nano Banana 3 Pro (`gemini-3-pro-image`)** *(Fallback #1)*
  - **Google Nano Banana 3.1 Flash (`gemini-3.1-flash-image`)** *(Fallback #2)*
  - **OpenAI `gpt-image-2.6-flare`**, **`chatgpt-image-latest`**, **`flux-1-dev` / `flux-1-schnell`**
  - **Local ComfyUI (`127.0.0.1:8188`)** & **Local SD WebUI / Forge (`127.0.0.1:7860`)**
- **Natural-Language Engine Switching:** Not happy with a render? Just say *"try another image generator"* or *"draw that with Nano Banana"* — the AI automatically switches engines with `fresh="true"` (dropping the flawed prior render while keeping your original uploaded character/mascot reference) and displays **`🎨 Drawing your image using: <Engine>…`** live.
- **Directional Text Placement Protection:** Explicit placement instructions (e.g., *"text at the bottom"*) are protected from being overridden by Framing QC.

---

## 2. Attachments, 512 MB PDFs & 8-Hour Audio Transcription
Drop files directly into the composer or paste screenshots with `Ctrl+V`:
- **Images (`.png`, `.jpg`, `.webp`, `.gif`, `.bmp`):** Unlimited local images with SHA-256 write-once OCR caching in your Memory Palace.
- **Audio Recordings (`.mp3`, `.wav`, `.m4a`, `.ogg`, `.flac`, `.aac`, `.webm`, `.wma` up to 512 MB / 8 hours):** Automatically transcribed via **Google Gemini Transcribe 1 (`gemini-transcribe-1`)** with your custom vocabulary and a **SHA-256 disk transcript cache** so retries or re-drops cost **`$0.00`**.
- **Documents & Code:** PDFs up to **512 MB** (with explicit consent before remote OCR on scanned PDFs), text/code/logs up to **256 MB**, and DOCX up to **100 MB**.
