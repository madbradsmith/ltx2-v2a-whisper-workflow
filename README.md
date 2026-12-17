# ltx2-v2a-whisper-workflow

**Clean, PCB-routed ComfyUI Audio-to-Video / Whisper lip-sync & vocal acting workflow for LTX-2.0 (19B Distilled) — built for crisp subtle performances (whispers, quiet dialogue, close-up acting) without node clutter or cross-wiring bugs.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

![LTX-V2A-Whisper PCB Workflow Preview](assets/LTX-V2A-Whisper-GitHub_PCB_PREVIEW.png)

---

## Why This Workflow Exists

Most LTX-2.0 audio-driven ComfyUI graphs fail silently on subtle dialogue (like whispers) or crash on recent ComfyUI updates due to:

1. **Connector filename mismatch:** `DualCLIPLoader` expects `ltx-2-19b-embeddings_connector_distill_bf16.safetensors` (`distill`, not `distilled`).
2. **Broken wrapper node:** Third-party `LTXVImgToVideoInplaceKJ` frequently throws `scale_factors=None` on newer ComfyUI builds — this graph uses the core built-in **`LTXVImgToVideoInplace`** node cleanly.
3. **Spaghetti graphs:** Routed in clean 9-node Manhattan PCB layout so you can drop an image + audio track and immediately verify lip-sync, eye contact, and whisper micro-expressions.

---

## Required Models

Place these weights in your standard ComfyUI model directories:

| Role | Exact Filename |
| :--- | :--- |
| **Diffusion / Transformer** | `ltx-2-19b-distilled_transformer_only_bf16.safetensors` |
| **Text / Audio Embeddings Connector** | `ltx-2-19b-embeddings_connector_distill_bf16.safetensors` |
| **Text Encoder (LLM)** | `gemma_3_12B_it_fp8_scaled.safetensors` |
| **Video VAE** | `LTX2_video_vae_bf16.safetensors` |
| **Audio VAE** | `LTX2_audio_vae_bf16.safetensors` |
| **Audio Vocoder** | `ltx-av-step-1751000_vocoder_24K.safetensors` |

---

## Quick Start

1. Download **`LTX-V2A-Whisper-GitHub.json`** from this repo.
2. Drag and drop it onto your ComfyUI canvas.
3. Load your **subject reference image** (clean close-up or medium close-up) and your **dialogue / whisper audio track** (`.wav` / `.mp3`).
4. Write a direct, action-first acting prompt describing the physical beat and vocal delivery (e.g., *"Close-up, tense eye contact, leans forward sharply, whispers the final line"*).
5. Queue on **RTX 5090 / 4090 / 3090** (24 GB+ VRAM recommended; 64 GB+ system RAM recommended on cloud containers so `VAEDecodeTiled` never OOMs).

---

## Companion Open-Source Tools

- **Running InfiniteTalk / Wan 2.1 on RTX 5090 (`Transformers` v5 `hidden_states=None` crash)?** See [`madbradsmith/rtx5090-infinitetalk-patch`](https://github.com/madbradsmith/rtx5090-infinitetalk-patch).
- **Full free filmmaker suite:** [evolumstudio.com](https://evolumstudio.com)

---

## License

MIT — use it, remix it, shoot with it.
