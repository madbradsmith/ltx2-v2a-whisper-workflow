<div align="center">

# 🎬 LTX-2.0 V2A Whisper Workflow

### **Clean PCB-Routed ComfyUI Audio-to-Video & Subtle Vocal Acting Workflow (LTX-2.0 19B Distilled)**

*Built for filmmakers who need real micro-expressions, intimate whispers, and frame-locked lip-sync — zero spaghetti nodes, zero wrapper crashes.*

<p>
  <a href="https://github.com/madbradsmith/ltx2-v2a-whisper-workflow/releases/tag/v1.0.0"><img src="https://img.shields.io/badge/Release-v1.0.0-f59e0b?style=for-the-badge" alt="Release v1.0.0"></a>
  <img src="https://img.shields.io/badge/Engine-LTX--2.0%2019B%20Distilled-0ea5e9?style=for-the-badge" alt="LTX-2.0 19B">
  <img src="https://img.shields.io/badge/GPU-RTX%205090%20Verified-10b981?style=for-the-badge" alt="RTX 5090 Verified">
  <img src="https://img.shields.io/badge/Frame%20Lock-24fps%20CFR-8b5cf6?style=for-the-badge" alt="24fps CFR">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge" alt="MIT License"></a>
</p>

**[⬇️ Download Workflow JSON](LTX-V2A-Whisper-GitHub.json)** &nbsp;·&nbsp; **[🎥 Watch Full Proof Reels (v1.0.0)](https://github.com/madbradsmith/ltx2-v2a-whisper-workflow/releases/tag/v1.0.0)** &nbsp;·&nbsp; **[⚡ RTX 5090 InfiniteTalk Patch](https://github.com/madbradsmith/rtx5090-infinitetalk-patch)** &nbsp;·&nbsp; **[🏛️ EVOLUM Studio](https://evolumstudio.com)**

</div>

---

## 🎥 Proof Reels — Reference Images, Love & Fear Whisper Study

> Every clip below was generated directly from still reference images + audio using **`LTX-V2A-Whisper-GitHub.json`** — tested specifically on the hardest failure mode in AI lip-sync: **low-volume whispers, quiet pauses, and subtle eye-contact shifts.**

| Proof Reel | What It Proves | Direct Watch / Download |
| :--- | :--- | :--- |
| **🎞️ Full LTX Reference-Images Test** | Multi-shot reference-image identity lock + vocal acting across angles | [**`Test_WhisperVideo.mp4` (72.6 MB)**](https://github.com/madbradsmith/ltx2-v2a-whisper-workflow/releases/download/v1.0.0/Test_WhisperVideo.mp4) |
| **❤️‍🔥 Love & Fear — 3-Video Study Cut** | Full *Love* (Blaine) & *Fear* (Jackie) whisper performance comparison | [**`LTX_Whisper-3Vids.mp4` (61.2 MB)**](https://github.com/madbradsmith/ltx2-v2a-whisper-workflow/releases/download/v1.0.0/LTX_Whisper-3Vids.mp4) |
| **🎬 Fear Whisper — Promo Cut V5** | Edited cinema coverage showcasing lean-in whisper & reaction beats | [**`Whisper_Fear-Promo-V5.mp4` (19.2 MB)**](https://github.com/madbradsmith/ltx2-v2a-whisper-workflow/releases/download/v1.0.0/Whisper_Fear-Promo-V5.mp4) |
| **🎙️ Raw Uncut Whisper Takes (1–3)** | Unedited raw ComfyUI outputs straight off the GPU | [Take 1](https://github.com/madbradsmith/ltx2-v2a-whisper-workflow/releases/download/v1.0.0/LTX-Whisper-GOOD_.mp4) · [Take 2](https://github.com/madbradsmith/ltx2-v2a-whisper-workflow/releases/download/v1.0.0/LTX-Whisper-GOOD-2.mp4) · [Take 3](https://github.com/madbradsmith/ltx2-v2a-whisper-workflow/releases/download/v1.0.0/LTX-Whisper-GOOD-3.mp4) |

---

## 🧭 Clean 9-Node PCB Architecture

<div align="center">
  <img src="assets/LTX-V2A-Whisper-GitHub_PCB_PREVIEW.png" alt="LTX-V2A-Whisper Manhattan PCB Workflow Preview" width="100%">
</div>

---

## 🔧 Why Standard LTX-2.0 Audio Graphs Break (And How This Fixes Them)

| Common Failure | Root Cause | How This Workflow Solves It |
| :--- | :--- | :--- |
| **Lips freeze / no audio lock** | Wrong connector filename (`distilled` vs `distill`) | Hard-locked to exact **`ltx-2-19b-embeddings_connector_distill_bf16.safetensors`** |
| **`scale_factors=None` crash** | Third-party `LTXVImgToVideoInplaceKJ` breaks on recent ComfyUI | Uses core built-in **`LTXVImgToVideoInplace`** with zero third-party wrapper crashes |
| **Dead faces during whispers** | Static photo-style prompts starve facial micro-motion | Paired with **Action-First Director Prompts** (eye contact, lean-in, breath, whisper beat) |
| **Container OOM on decode** | Cloud rentals with 30 GB system RAM kill `VAEDecodeTiled` | Verified on **RTX 5090 (32 GB VRAM) + 64 GB+ System RAM** |

---

## 📦 Exact Required Models

Drop these weights into your standard ComfyUI `models/` directories:

| Role | Exact Filename |
| :--- | :--- |
| **Diffusion / Transformer** | `ltx-2-19b-distilled_transformer_only_bf16.safetensors` |
| **Text / Audio Connector** | `ltx-2-19b-embeddings_connector_distill_bf16.safetensors` |
| **Text Encoder (LLM)** | `gemma_3_12B_it_fp8_scaled.safetensors` |
| **Video VAE** | `LTX2_video_vae_bf16.safetensors` |
| **Audio VAE** | `LTX2_audio_vae_bf16.safetensors` |
| **Audio Vocoder** | `ltx-av-step-1751000_vocoder_24K.safetensors` |

---

## 🚀 Quick Start (60 Seconds)

1. **Download** [`LTX-V2A-Whisper-GitHub.json`](LTX-V2A-Whisper-GitHub.json) and drag it onto your ComfyUI canvas.
2. **Load your Reference Image** (clean Close-Up or Medium Close-Up with strong lighting).
3. **Load your Audio Track** (`.wav` / `.mp3` — whispers, quiet dialogue, or full-volume speech).
4. **Write an Action-First Stage Direction Prompt** (skip lens fluff; describe physical behavior):
   > *"Close-up, tense eye contact, leans forward sharply, holds gaze with raised brow, whispers the final line."*
5. **Hit Queue** and inspect the output straight from the Dailies node.

---

## 🏛️ Companion Open-Source Filmmaker Tools

- **RTX 5090 + `Transformers` v5 `hidden_states=None` Crash?** → [`madbradsmith/rtx5090-infinitetalk-patch`](https://github.com/madbradsmith/rtx5090-infinitetalk-patch) (zero-dependency `Wav2Vec2Encoder` forward-hook patch)
- **Full Free Open-Source Cinema Suite:** [evolumstudio.com](https://evolumstudio.com)

---

<div align="center">
  <sub>MIT License · Built by <b>MadBrad</b> &amp; Agents · EVOLUM Studio</sub>
</div>
