# Colab TTS + Video Production Worker

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cloasdata/colab-tts-video-worker/blob/main/colab_production_worker.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An all-in-one **Google Colab** production worker that runs **open-source Text-to-Speech (TTS)** and **open-source AI Video generation (T2V & I2V)** in a single GPU session, backed by a crash-safe **Google Drive job queue, auto-resume, and automatic archiving**.

Designed for **Google Colab L4 (24 GB VRAM) + High-RAM (~53 GB System RAM)**, with automatic fallback awareness for T4 / A100 runtimes.

---

## Features

- **Unified TTS + Video Pipeline in One Runtime:**
  - **TTS:** [`Qwen/Qwen3-TTS-12Hz-1.7B-Base`](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base) (Apache 2.0) with reference-voice cloning for consistent multi-language narration (`48 kHz` 16-bit PCM WAV + exact per-segment timing JSON).
  - **Video (T2V & I2V):**
    - `ltx` — [`Lightricks/LTX-Video`](https://huggingface.co/Lightricks/LTX-Video) (fast T2V & I2V; works on T4 and L4)
    - `wan21_1.3b` — [`Wan-AI/Wan2.1-T2V-1.3B-Diffusers`](https://huggingface.co/Wan-AI/Wan2.1-T2V-1.3B-Diffusers) (Apache 2.0; T2V on T4 and L4)
    - `wan22_5b` — [`Wan-AI/Wan2.2-TI2V-5B-Diffusers`](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B-Diffusers) (Apache 2.0; high-quality T2V & I2V recommended for L4 + High-RAM or A100)
- **Google Drive Job Queue & Archiving:** Drop multiple `*.json` jobs into `jobs/queue/` and process them sequentially in alphabetical order.
- **Crash-Safe Auto-Resume:** Interrupted jobs in `jobs/processing/` are resumed first on the next run; already rendered `.wav` tracks and `.mp4` clips are automatically skipped (`SKIP_EXISTING_DEFAULT = True`).
- **Non-Blocking Failure Handling:** Failed jobs are moved to `jobs/failed/` alongside a full `.error.txt` traceback so subsequent queued jobs keep running.
- **Smart Memory Management:** Explicitly unloads TTS weights from VRAM/RAM before loading video pipelines, groups video clips internally by `(model, mode)` to minimize pipeline reloads, and uses `bfloat16` + CPU offloading + VAE tiling on L4.
- **Compute-Unit Saver:** Optional `AUTO_UNASSIGN_ON_COMPLETE = True` flag automatically disconnects the Colab L4 runtime once the queue is drained.

---

## Google Drive Folder Layout

On first run, the notebook mounts Google Drive and creates the following structure under `BASE_DIR` (default: `/content/drive/MyDrive/colab-tts-video-worker`):

```text
MyDrive/colab-tts-video-worker/
├── jobs/
│   ├── queue/         # Drop one or more *.json jobs here (processed alphabetically)
│   ├── processing/    # Currently active job (auto-resumed first after disconnect)
│   ├── archive/       # Completed jobs moved here with timestamp + *_report.json
│   └── failed/        # Failed jobs moved here with timestamp + *.error.txt
├── voices/            # Reference audio (ref_voice_de.wav, ref_voice_en.wav) + rendered 48k WAVs & *_timing.json
├── video_inputs/      # Start images for Image-to-Video (mode: "i2v")
└── videos/
    └── <episode>/     # Rendered .mp4 clips + <episode>_video_manifest.json
```

---

## Quickstart

1. Click the **Open in Colab** badge above (or upload `colab_production_worker.ipynb` to Google Drive).
2. In Colab, select **Runtime → Change runtime type → L4 GPU** and enable **High-RAM**.
3. Optional: Adjust `BASE_DIR` or `AUTO_UNASSIGN_ON_COMPLETE` in Cell 2.
4. Upload your reference voice sample(s) (for TTS) to `voices/` and any I2V start images to `video_inputs/`.
5. Drop one or more job JSON files into `jobs/queue/` (see `examples/`).
6. Press **`Ctrl + F9`** (*Runtime → Run all*).

---

## Hardware & Model Matrix

| Colab Runtime | VRAM | System RAM | Recommended Models | Notes |
| --- | --- | --- | --- | --- |
| **L4 + High-RAM** *(Recommended)* | 24 GB | ~53 GB | `Qwen3-TTS`, `ltx`, `wan21_1.3b`, **`wan22_5b`** | Native `bfloat16`, smooth TTS ↔ Video switching, ideal for batch queues |
| **T4 (Free)** | 15 GB | ~12.7 GB | `Qwen3-TTS`, `ltx`, `wan21_1.3b` | `fp16` fallback; `wan22_5b` may OOM |
| **A100** | 40 / 80 GB | ~83 GB | All models | Fastest rendering for long `wan22_5b` queues |

---

## Job JSON Formats

The worker accepts **three formats** inside `jobs/queue/*.json`:

1. **Combined Production Job** (`tts` + `video` in one file) — see [`examples/combined_job.json`](examples/combined_job.json)
2. **TTS-Only Job** (`tts` block or top-level `jobs`) — see [`examples/tts_only_job.json`](examples/tts_only_job.json)
3. **Video-Only Job** (`video` block or top-level `clips`) — see [`examples/video_only_job.json`](examples/video_only_job.json)

### Minimal Combined Example

```json
{
  "episode": "ep001_demo",
  "overwrite": false,
  "tts": {
    "jobs": [
      {
        "suffix": "en",
        "language": "English",
        "ref_audio": "/content/drive/MyDrive/colab-tts-video-worker/voices/ref_voice_en.wav",
        "ref_text": "When a machine learns to speak about silence, does it know what it cannot hear?",
        "segments": [
          { "scene": 1, "text": "The voice you are hearing belongs to no human.", "pause_sec": 1.1 },
          { "scene": 1, "text": "And the images you are watching were never filmed.", "pause_sec": 1.3 }
        ]
      }
    ]
  },
  "video": {
    "model": "wan22_5b",
    "clips": [
      {
        "id": "scene_01_intro",
        "model": "wan22_5b",
        "mode": "t2v",
        "prompt": "Minimalist dark charcoal space (#0D0F12), thin glowing off-white geometric rings slowly breathing in stillness, fine analog 16mm film grain, calm slow motion, no text",
        "negative_prompt": "bright neon, cartoon, anime, fast motion, blurry, text, watermark",
        "width": 832,
        "height": 480,
        "num_frames": 49,
        "fps": 24,
        "num_inference_steps": 30,
        "guidance_scale": 5.0,
        "seed": 42
      }
    ]
  }
}
```

---

## License

This repository is licensed under the **MIT License** — see [LICENSE](LICENSE).

> **Note on Model Weights:** Third-party open-weight models downloaded at runtime retain their respective upstream licenses (`Qwen3-TTS`: Apache 2.0, `Wan 2.1 / 2.2`: Apache 2.0, `LTX-Video`: Lightricks Community License). Please review each model's license before commercial distribution.
