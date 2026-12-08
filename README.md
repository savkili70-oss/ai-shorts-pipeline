<img src="assets/cover.jpg" alt="Covers produced by the pipeline" width="100%">

# AI Shorts Pipeline

**An end-to-end pipeline that turns a script into a finished vertical video and publishes it to YouTube, TikTok and Instagram on a schedule.** I built it to run my own Shorts channels: Turkish folklore stories and an English countdown channel.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)

> 🔒 **Showcase repository.** The pipeline holds channel credentials and unpublished content, so the source code is private. This page explains the architecture and the engineering decisions. I'm happy to walk through the code on request.

**Results:** 40+ Shorts published with it; the best-performing episode passed 18K views.

## Pipeline

```mermaid
flowchart LR
    S[Script<br/>LLM + validator] --> I[Images<br/>FLUX, character sheets]
    I --> M[Motion<br/>depth + layers on GPU]
    S --> V[Voice<br/>Gemini TTS, one take]
    V --> A[Mix<br/>music + SFX, FFmpeg]
    M --> R[Render<br/>WebGL 4K / Remotion]
    A --> R
    R --> C[Cover<br/>vertical, no text]
    C --> P[Publish<br/>YouTube · TikTok · Instagram]
    P --> T[Analytics<br/>retention · shares · traffic]
    T -. feeds next scripts .-> S
```

## Stages

| Stage | What happens |
|---|---|
| **Script** | Scripts are written with an LLM from a story template. A validator checks length (44–46 words for ~25 s), pacing (1.8–2.0 words per second), shot count, structure and repetition against earlier episodes before anything is generated. |
| **Images** | FLUX models on Cloudflare Workers AI, with a character reference sheet per episode for visual consistency. Quota-aware fallback between models keeps the stage running when a daily limit is hit. |
| **Motion** | Images are upscaled, depth-estimated and split into layers on GPU (Google Colab), so the renderer can move a camera through them in 2.5D. Optional image-to-video clips for the hook shots. |
| **Voice** | Gemini TTS reads the whole script in one continuous take with per-sentence delivery notes. Breaths and commas stay; only dead air longer than 450 ms is trimmed, so the voice never sounds chopped. |
| **Mix** | Music and sound effects matched to the story's object and region are mixed under the voice with FFmpeg. |
| **Render** | Hand-written camera choreography per shot, rendered with Three.js / WebGL at 4K in headless Chrome. Burned-in subtitles are locked to word timings. A Remotion (React) template renders the countdown format. |
| **Publish** | YouTube Data API uploads, scheduled for 18:00 local time, with the AI-content disclosure on. The same episode is scheduled to TikTok and Instagram Reels through a social publishing API, with platform-specific captions and a first comment. |
| **Analytics** | YouTube Analytics API: retention curves, engaged views, shares and traffic sources, stored in SQLite and fed back into the next scripts. |

## Studio dashboard

A local web dashboard (Python HTTP server + a single-page app) is the control center:

- every episode with its **13 production steps** and their status
- the publishing calendar across YouTube, TikTok and Instagram
- script stock, image/GPU quotas and video-generation credits
- notes and a hand-off log, so work can continue across sessions

Heavy GPU jobs (upscaling, depth, 4K render) are queued to Google Colab through a **Google Drive bridge** and pulled back automatically, while lighter renders run locally in parallel.

## Engineering notes

- **Validate early.** Cheap checks (script rules, shot plans) run before anything that costs money or GPU time. A draft camera plan is marked `// DRAFT` and the render refuses to start until it is replaced.
- **Every known failure is written down.** Each production problem and its fix is logged and turned into a check, so it does not happen twice.
- **Cost awareness.** Paid API calls are estimated before they run; free quotas are tracked per provider.

## Tech

| | |
|---|---|
| Languages | Python (~15k lines), TypeScript (~5k lines), JavaScript |
| AI | Gemini (TTS), Claude (scripts), FLUX on Cloudflare Workers AI, depth estimation models |
| Media | FFmpeg, Three.js / WebGL, Remotion |
| Infrastructure | Google Colab, Google Drive API, SQLite |
| APIs | YouTube Data API, YouTube Analytics API, social publishing API |

## My role

Designed and built the whole system: architecture, every stage, the dashboard, and the day-to-day operation of the channels.
