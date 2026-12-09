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

### 🚀 Quick Start

#### 1. Prerequisites
- **Node.js** (v18+)
- **FFmpeg** installed locally (`brew install ffmpeg` on macOS)
- A **Google Gemini API Key**

#### 2. Installation
```bash
git clone [https://github.com/YOUR_USERNAME/ai-video-auto-clipper.git](https://github.com/YOUR_USERNAME/ai-video-auto-clipper.git)
cd ai-video-auto-clipper
npm install
