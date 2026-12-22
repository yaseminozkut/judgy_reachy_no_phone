---
title: Judgy Reachy No Phone
emoji: 📱
colorFrom: red
colorTo: purple
sdk: static
pinned: false
hf_oauth: true
license: apache-2.0
short_description: Robot shames you for phone addiction with AI vision
tags:
 - reachy_mini
 - reachy_mini_python_app
 - reachy_mini_js_app
 - productivity
reachy_mini_makers:
  - hf: yozkut
    discord: "693141258826154074"
    linkedin: https://www.linkedin.com/in/yaseminozkut
models:
 - onnx-community/yolo26m-ONNX
 - Ultralytics/YOLO26
 - Qwen/Qwen3-32B
 - mlx-community/Qwen2.5-3B-Instruct-4bit
datasets:
 - pollen-robotics/reachy-mini-emotions-library
---

# 📱 Judgy Reachy No Phone 🤖

**A Reachy Mini app that uses NVIDIA-accelerated computer vision to detect phone usage and deliver personalized robot interventions through 8 distinct AI personalities.**

Built for the **NVIDIA GTC 2026 Golden Ticket Contest** (Jan 27 - Feb 15, 2026) in partnership with Pollen Robotics & Hugging Face.

[![Demo Video](https://img.shields.io/badge/Watch-Demo-red?style=for-the-badge&logo=youtube)](https://www.linkedin.com/feed/update/urn:li:activity:7420180578961907712/)
[![Try it Live](https://img.shields.io/badge/Try-Live%20Demo-blue?style=for-the-badge&logo=huggingface)](https://huggingface.co/spaces/yozkut/judgy_reachy_no_phone)
[![Tech Stack](https://img.shields.io/badge/NVIDIA%20%2B%20Partners-Tech%20Stack-green?style=for-the-badge&logo=nvidia)](#nvidia-gpu-acceleration)
[![Reachy Mini Bronze Maker](reachy-maker-badge.svg)](https://huggingface.co/spaces/pollen-robotics/reachy-mini-makers?u=yozkut)

<div align="center">

<img src="quick_demo.gif" alt="Judgy Reachy No Phone Demo" width="700">

*Real-time phone detection with YOLO26m + TensorRT, 8 AI personalities, and expressive robot reactions*

</div>

---

## Quick Start

**Want to try it right now?**
- 🌐 **[Try Web Demo](https://huggingface.co/spaces/yozkut/judgy_reachy_no_phone#demo)** - No installation, runs in browser (Transformers.js + ONNX)
- 🚀 **[Install Locally](#installation)** - Full experience with all 8 personalities (multiple install options)

📖 **[Usage Instructions](#usage)** • ⚙️ **[Configuration](#configuration)**

---

## Why

Phone addiction is a growing productivity killer, and app blockers fail because they're easy to bypass or disable. Judgy Reachy puts a physical robot on your desk instead: it spots you picking up your phone and reacts with personalized, funny, emotionally engaging feedback. Built for home offices and study sessions.

---

## Key Features

- **NVIDIA Technologies**: TensorRT (2-3x speedup) + ONNX Runtime Web (browser inference)
- **Advanced Object Tracking**: ByteTrack algorithm with adaptive confidence thresholds
- **8 AI Personalities + Pure Reachy**: From Angry Boss to British Butler, plus a robot-sounds-only mode
- **Browser-Based Demo**: Transformers.js + ONNX Runtime Web with WebGPU/WASM
- **Multi-Voice TTS**: ElevenLabs premium or Edge TTS free tier
- **Smart Detection**: Robust phone pickup/putdown with anti-flicker
- **Behavior Tracking**: Streaks, pickup counts, session stats
- **Expressive Animations**: Personality-matched robot reactions
- **Customizable**: Add your own personalities, voices, animations

---

## Installation

### Prerequisites

- **Python 3.10+**
- **[Reachy Mini SDK](https://github.com/pollen-robotics/reachy_mini/blob/develop/docs/SDK/installation.md)**
- **Reachy Mini robot**, or simulation mode with a laptop webcam
- **(Optional)** NVIDIA GPU with CUDA for TensorRT acceleration
- Internet connection for the first-time model download and the cloud LLM/TTS APIs

### Choose Your Installation Method

#### **Option 1: Clone the Repository** (Recommended for Development)

```bash
# Clone from GitHub (or from Hugging Face: https://huggingface.co/spaces/yozkut/judgy_reachy_no_phone)
git clone https://github.com/yaseminozkut/judgy_reachy_no_phone
cd judgy_reachy_no_phone

# Install base (free tier)
pip install .

# OR install everything (LLM + Premium TTS)
pip install .[llm,premium-tts]
```

Both repositories are kept in sync automatically, so either source is up to date.

#### **Option 2: Install via Reachy Mini SDK App Store** (Easiest!)

1. Start Reachy Mini daemon ([see guide](https://github.com/pollen-robotics/reachy_mini?tab=readme-ov-file#user-guides))
2. Go to **http://localhost:8000** (Reachy Mini dashboard)
3. Check **"Community Apps"** box
4. Find **"Judgy Reachy No Phone"**
5. Click **Install**
6. Toggle **ON** to start
7. Access at **http://localhost:8042**

#### **Option 3: Install via Reachy Mini Desktop App**

1. Download [Reachy Mini Desktop App](https://github.com/pollen-robotics/reachy-mini-desktop-app)
2. Open the app and go to **App Store**
3. Find **"Judgy Reachy No Phone"**
4. Click **Install**
5. Start the app
6. Access at **http://localhost:8042**

### Dependencies

**Core** (always required):
```
reachy_mini
ultralytics
opencv-python
torch
numpy
edge-tts
fastapi
uvicorn
pydantic
```

**Optional**:
- `groq` - Cloud LLM (Groq-hosted Qwen3)
- `mlx-lm` - Local offline LLM (Apple Silicon only)
- `elevenlabs` - Premium TTS

### Optional: Get Free API Keys

- **Groq** (LLM): [console.groq.com](https://console.groq.com) - Free Qwen3-32B access (`qwen/qwen3.8-27b`)
- **ElevenLabs** (Premium TTS): [elevenlabs.io](https://elevenlabs.io) - 10k chars/month free

---

## Usage

### 1. Start Reachy Mini Daemon

See [Reachy Mini Quickstart](https://github.com/pollen-robotics/reachy_mini/blob/develop/docs/SDK/quickstart.md) for:
- **Simulation** vs. **Lite** vs. **Wireless** mode
- **macOS** vs. **Windows/Linux** setup

### 2. Launch the App

```bash
# App auto-detects simulation mode and uses appropriate camera:
# - Simulation: Laptop webcam
# - Real robot: Robot's camera
```

### 3. Access Web UI

Open **http://localhost:8042** in your browser

### 4. Configure & Start

1. **(Optional)** Enter API keys for LLM/Premium TTS
2. **Select personality** (Pure Reachy, Angry Boss, Sarcastic, etc.)
3. **Adjust cooldown** (10-120 seconds between shames)
4. **Enable/disable praise** for putting phone down
5. **Click "Start Monitoring"**

### 5. Get Judged!

Pick up your phone and watch Reachy react! 📱🤖

---

## Configuration

### Web UI Settings

| Setting | Options | Default |
|---------|---------|---------|
| **Personality** | 8 personalities + Pure Reachy | Pure Reachy |
| **Cooldown** | 10-120 seconds | 30s |
| **Praise Mode** | On/Off | On |
| **Groq API Key** | Optional (for LLM) | - |
| **ElevenLabs API Key** | Optional (premium TTS) | - |
| **Edge Voice** | Custom voice ID | Personality default |
| **ElevenLabs Voice** | Custom voice ID | Personality default |

### Advanced: Custom Personalities

Edit `config.py` to add your own personalities:

```python
PERSONALITIES = {
    "your_personality": {
        "name": "🎨 Your Personality",
        "voice": "Description of speaking style...",
        "default_voice": "en-US-VoiceName",
        "default_eleven_voices": ["voice_id_1", "voice_id_2"],
        "prewritten_shame": ["Line 1", "Line 2", ...],
        "shame": {
            "tone": "Description...",
            "examples": ["Example 1", ...]
        },
        # ... see config.py for full schema
    }
}
```

---

## Accessibility - Multiple Ways to Try It

**Anyone can try this right now, for free, without any hardware, API keys, or setup.**

### **100% Free Tier** (No API Keys Required)
- **Responses**: Pre-written personality lines (no LLM needed)
- **Voice**: Edge TTS (unlimited, free forever)
- **Cost**: $0 - Works completely offline for responses

### **Optional Premium Tier** (Free APIs Available)
- **LLM Responses**: Groq cloud API (any OS, free tier) or a local MLX model (offline, Apple Silicon only). See [AI-Powered Personality System](#ai-powered-personality-system).
- **Premium Voice**: ElevenLabs API - 10k chars/month free
- **Cost**: $0 with free API tiers

> **No Mac? No problem.** Groq works on any OS, and the free tier (pre-written lines, no API key) works everywhere, fully offline.

### **Hardware Flexibility** (GPU Optional)
- **NVIDIA GPU**: TensorRT acceleration (2-3x faster)
- **Apple Silicon**: MPS GPU support
- **CPU Only**: Full functionality, slightly slower inference
- **Auto-detection**: Automatically uses best available hardware

### **Robot Options** (Physical Robot Optional)
- **Web Demo**: No robot needed, runs in your browser (Pure Reachy mode only). Uses Transformers.js + ONNX Runtime Web (WebGPU/WASM).
- **Simulation Mode**: Full app with laptop webcam (all 8 personalities, no physical robot)
- **Reachy Mini Lite**: Complete experience with wired robot connection
- **Reachy Mini Wireless**: Full wireless robot experience

---

## AI-Powered Personality System

**8 Distinct Robot Personalities** powered by **Qwen3**. You can switch backends live in the UI:
- **Groq (cloud, any OS)** — Alibaba's **Qwen3-32B** via [Groq's free API](https://console.groq.com) (`qwen/qwen3.8-27b`). Works on macOS, Linux, and Windows.
- **Local MLX (offline, Apple Silicon only)** — **[Qwen2.5-3B-Instruct-4bit](https://huggingface.co/mlx-community/Qwen2.5-3B-Instruct-4bit)** running fully on-device via Apple's **[MLX](https://github.com/ml-explore/mlx)** framework — no API key, no internet (toggle with `USE_LOCAL_LLM=1` or the UI switch). **Requires an M1/M2/M3/M4 Mac**; MLX does not run on Linux, Windows, or Intel Macs.
- **Pre-written (no LLM, any OS)** — curated personality lines; the automatic fallback when no API key is set and no local model is available. If `mlx-lm` isn't installed or fails to load, the app falls back to Groq, then to pre-written lines.

Each personality has carefully selected Edge TTS and ElevenLabs voices:

| Personality | Example Shame | Example Praise |
|------------|---------------|----------------|
| 🤖 **Pure Reachy** | *disgusted1.wav* (robot sound) | *success1.wav* (robot sound) |
| 😠 **Angry Boss** | "We have deadlines!" | "About time." |
| 🎭 **Sarcastic** | "Work can wait, obviously." | "Shocking development." |
| 😔 **Disappointed Parent** | "Expected more from you." | "So proud of you." |
| 💪 **Motivational Coach** | "Champions don't quit!" | "YES! That's it!" |
| 🤡 **Absurdist** | "Screen goblins summon you?" | "The desk thanks you." |
| 🤖 **Corporate AI** | "Productivity declining." | "Status: compliant." |
| 🎩 **British Butler** | "If I may suggest..." | "Very good, sir." |
| 🐣 **Chaos Baby** | *Random personality each time* | *Unpredictable!* |

**Pure Reachy Mode**: Uses the [pollen-robotics/reachy-mini-emotions-library](https://huggingface.co/datasets/pollen-robotics/reachy-mini-emotions-library) dataset for emotion-based interactions without text-to-speech.

### Expressive Robot Animations

**TTS Personalities** (Angry Boss, Sarcastic, etc.):
- **Curious Look** (1st offense): Gentle head tilt with antenna twitch
- **Disappointed Shake** (2-3 offenses): Triple head shake with drooping antennas
- **Dramatic Sigh** (4+ offenses): Exasperated look-up, slump, and turn away
- **Approving Nod** (phone down): Enthusiastic double-nod celebration
- **Idle Breathing** (monitoring): Gentle antenna movements while watching

**Pure Reachy Mode** (pre-recorded emotions from the emotions library):
- **Shame emotions**: disgusted1, resigned1, displeased1/2, rage1, no1, reprimand1/3, dying1, surprised1/2
- **Praise emotions**: welcoming2, inquiring1/2, proud1/3, success1/2, enthusiastic1/2, grateful1, yes1, cheerful1
- Each emotion includes synchronized sound + animation

### Smart Behavior Tracking

- **Phone Pickup Counter**: Total pickups in current session
- **Shame Counter**: How many times robot intervened
- **Current Streak**: Time since last phone pickup
- **Best Streak**: Longest phone-free period achieved
- **Continue/Pause**: Preserve stats when stopping monitoring

### Multi-Voice TTS System

Each personality has carefully selected voices that match their speaking style and tone:

**Free Tier (Unlimited) - Edge TTS**:
- 🤖 **Pure Reachy**: Robot sounds only (no TTS)
- 😠 **Angry Boss**: `en-US-EricNeural` (deep, stern male)
- 🎭 **Sarcastic**: `en-US-AvaMultilingualNeural` (dry wit)
- 😔 **Disappointed Parent**: `en-US-AvaNeural` (soft, empathetic)
- 💪 **Motivational Coach**: `en-US-GuyNeural` (energetic male)
- 🤡 **Absurdist**: `en-US-AriaNeural` (playful, expressive)
- 🤖 **Corporate AI**: `en-US-MichelleNeural` (neutral, professional)
- 🎩 **British Butler**: `en-GB-RyanNeural` (polite British male)
- 🐣 **Chaos Baby**: `en-US-AnaNeural` (versatile)

**Premium Tier (Optional) - ElevenLabs**:
- 🤖 **Pure Reachy**: Robot sounds only (no ElevenLabs)
- 😠 **Angry Boss**: Jerry B. (Gruff Commander) → Eric (Smooth, Trustworthy)
- 🎭 **Sarcastic**: Laura (Enthusiast, Quirky Attitude)
- 😔 **Disappointed Parent**: Alice (Clear, Engaging)
- 💪 **Motivational Coach**: Charlie (Deep, Confident, Energetic)
- 🤡 **Absurdist**: Jessica (Playful, Bright, Warm)
- 🤖 **Corporate AI**: Eva (Futuristic Robot Helper) → Sarah (Mature, Reassuring)
- 🎩 **British Butler**: George (Warm, Captivating Storyteller)
- 🐣 **Chaos Baby**: Custom Voice → Candy (Young and Sweet) → Jessica (Playful)

*Note: Multiple voices per personality ensure fallback if one is unavailable. System tries voices in order, then falls back to Edge TTS.*

---

## Detection & Tracking

- **YOLO26m** from Ultralytics, trained on COCO (class 67: "cell phone"). Links: [Ultralytics/YOLO26](https://huggingface.co/Ultralytics/YOLO26), [ONNX version](https://huggingface.co/onnx-community/yolo26m-ONNX)
- **ByteTrack** keeps persistent track IDs, so the phone isn't lost when it's briefly hidden
- **Adaptive confidence**: 0.5 for a new detection, 0.2 while tracking an existing one
- **Every frame** (~100 FPS) goes through detection, so ByteTrack sees a continuous stream
- **Smart Pickup Detection**: 3 consecutive frames to confirm (avoids false positives)
- **Smart Putdown Detection**: 15 frames to confirm (avoids flicker)
- **Adaptive Cooldown**: Configurable time between interventions (10-120s)
- **Periodic Reminders**: Continuous shaming while phone in hand
- **Praise Mode**: Optional celebration when phone is put down

---

## NVIDIA GPU Acceleration

### **TensorRT Optimization** (2-3x Speed Boost!)
- **Auto-detection** of NVIDIA GPUs with CUDA support
- **One-time export** to TensorRT engine for maximum performance (~1-2 min)
- **Automatic fallback** to Apple Silicon (MPS) or CPU if no NVIDIA GPU
- **FP16 precision** for faster inference without accuracy loss

### **Performance Benchmarks**

Measured on **NVIDIA Tesla T4** (Google Colab) for YOLO26m:

| Backend | Hardware | FPS | Latency | TensorRT Speedup | vs CPU |
|---------|----------|-----|---------|------------------|--------|
| **TensorRT** | NVIDIA T4 GPU | **132.7** | 7.5ms | **2.69x** | 121.4x |
| PyTorch | NVIDIA T4 GPU | 49.4 | 20.3ms | 1.0x | 45.1x |
| PyTorch | CPU | 1.1 | 914.3ms | - | 1.0x |

**Key Insights:**
- **TensorRT optimization provides 2.69x speedup** over PyTorch on the same NVIDIA GPU
- **NVIDIA GPU acceleration** provides 45x speedup over CPU (PyTorch)
- **Combined effect**: 121x faster than CPU inference

*Real-time phone detection at 132+ FPS enables responsive, sub-8ms reaction times.*

---

## Architecture

![Architecture: camera → YOLO26m + ByteTrack → state machine → event queue → personality → LLM line → text to speech → Reachy Mini](architecture.png)

### Performance & Design Parameters

| Component | Configuration | Notes |
|-----------|--------------|-------|
| **Camera Capture** | Laptop/Robot Camera | Max ~100 FPS (0.01s sleep) |
| **Detection Rate** | Every frame | ByteTrack needs continuity — ~100 FPS detection |
| **TensorRT Speedup** | NVIDIA GPU optimization | **2-3x faster vs PyTorch** |
| **Pickup Detection** | 3 consecutive frames | Fast response (~30ms at 100 FPS) |
| **Putdown Detection** | 15 consecutive frames | Anti-flicker delay (~150ms) |
| **LLM Response (Cloud)** | Groq (Qwen3-32B, `qwen/qwen3.8-27b`) | Varies by API load |
| **LLM Response (Local)** | MLX (`Qwen2.5-3B-Instruct-4bit`) | On-device, offline — latency depends on Apple Silicon |
| **TTS Generation** | Edge TTS / ElevenLabs | Varies by text length |

*Note: Actual FPS depends on hardware (camera quality, CPU/GPU), lighting conditions, and system load.*

---

## Project Structure

```
judgy_reachy_no_phone/
├── judgy_reachy_no_phone/
│   ├── __init__.py
│   ├── main.py              # Main app loop, UI endpoints
│   ├── detection.py         # YOLO + TensorRT + ByteTrack
│   ├── audio.py             # LLM + TTS (Groq, ElevenLabs, Edge)
│   ├── animations.py        # Robot movements
│   └── config.py            # Personalities, settings
├── README.md                # This file
├── pyproject.toml           # Package config
└── .github/
    └── workflows/
        └── sync-hf-space.yml  # Auto-sync to Hugging Face
```

---

## Contributing

This project was built for the NVIDIA GTC 2026 Golden Ticket Contest. Contributions welcome after contest ends!

### Ideas for Future Enhancements
- [ ] Multi-person tracking (shame multiple people!)
- [ ] Gesture recognition (phone in pocket vs. actively using)
- [ ] Dashboard analytics (daily/weekly reports)
- [ ] Mobile app integration (sync with phone screen-time data)
- [ ] Custom shame schedules (stricter during work hours)
- [ ] Gamification (achievements, leaderboards)
- [ ] Voice recognition (personalized responses per user)
- [ ] Integration with productivity tools (Slack, Calendar)

---

## License

**Apache 2.0** - Feel free to use, modify, and distribute!

---

## Acknowledgments

### Technologies
- **NVIDIA**: CUDA, TensorRT optimization
- **Ultralytics**: YOLO26m object detection model
- **ByteTrack**: Multi-object tracking algorithm
- **Groq**: Free Qwen3-32B API
- **Alibaba Qwen team**: Qwen3-32B and Qwen2.5-3B-Instruct models
- **Apple MLX**: On-device inference framework for the offline local LLM backend
- **mlx-community**: 4-bit MLX quantization of Qwen2.5-3B-Instruct
- **ElevenLabs**: High-quality TTS voices
- **Microsoft**: Edge TTS (free tier)
- **ONNX Runtime Web + Transformers.js**: Browser-side inference for the web demo
- **[huggingface-sync-action](https://github.com/alozowski/huggingface-sync-action)**: GitHub → Hugging Face sync, via a [custom fork](https://github.com/yaseminozkut/huggingface-sync-action)
- **webml-community**: WebGPU demo implementation inspired by [YOLO26-WebGPU](https://huggingface.co/spaces/webml-community/YOLO26-WebGPU)

### Partners
- **Pollen Robotics**: Reachy Mini robot platform and the emotions library dataset
- **Hugging Face**: Hosting & model distribution
- **NVIDIA**: GTC Golden Ticket Contest sponsor

---

## Author & Contact

**Yasemin Ozkut**

- **GitHub**: [yaseminozkut/judgy_reachy_no_phone](https://github.com/yaseminozkut/judgy_reachy_no_phone)
- **Hugging Face**: [@yozkut](https://huggingface.co/yozkut)
- **Contest**: [NVIDIA GTC Golden Ticket](https://www.nvidia.com/gtc)

---

<div align="center">

**Built with ❤️ using NVIDIA TensorRT, YOLO26m, Qwen3 (Groq + local MLX), and Reachy Mini**

*Get off your phone and get back to work!*

</div>
