# 🎬 AI Video Auto-Clipper (ClipFlow / ClipForge)

An AI-assisted video clipping and editing workflow designed to transform 1–2 hour long-form master videos into high-retention, short-form clips. Built for creators who need automated viral hook discovery without destructive auto-cropping or baked-in subtitles.

---

### ✨ Key Features
- **AI Viral Hook Extraction:** Uses **Gemini API** prompts to analyze transcripts/timelines and isolate high-engagement moments matching custom brand briefs.
- **Flexible Clip Durations:** Supports targeted **15s, 30s, and 45s** extraction presets as well as batch multi-clip generation.
- **Caption-Free, Native Aspect Exports:** Outputs raw, uncaptioned clips in their original aspect ratio—preserving full creative control for downstream editing in CapCut, Descript, or Remotion.
- **High-Performance Rendering:** Hardware-accelerated **WebCodecs (H.264/AAC)** and **FFmpeg** muxing for crisp MP4 exports with clean stereo audio.
- **Desktop Packaging:** Configured for standalone macOS desktop execution (`.app` / `.dmg` for Apple Silicon `arm64` and Intel `x64`).

---

### 🛠️ Tech Stack
- **AI & Orchestration:** Google Gemini API, Custom Prompt Pipelines
- **Media Processing:** FFmpeg, WebCodecs API, `AudioBufferSourceNode`
- **Frontend & Desktop:** HTML/JS/Node.js, Electron (`build-mac.sh`)

---

### 📌 Project Status & Roadmap
- [x] Core Gemini AI viral hook-extraction prompt pipeline
- [x] WebCodecs & FFmpeg native-aspect, caption-free export workflow
- [ ] Strip local environment configs & push source code to repository
- [ ] Package standalone macOS `.dmg` release

---

### 🏗️ How It Works (Architecture)
1. **Transcript & Brief Ingestion:** Feeds long-form video context and creator guidelines into **Google Gemini** to identify high-retention timestamps.
2. **Non-Destructive Cutting:** Slices exact intervals via **FFmpeg** and **WebCodecs** without forcing auto-captions or aspect-ratio crops.
3. **Creator-Ready Output:** Exports raw MP4 clips ready for finishing in CapCut, Descript, or Remotion.
