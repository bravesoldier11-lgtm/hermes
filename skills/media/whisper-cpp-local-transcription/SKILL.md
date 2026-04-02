---
name: whisper-cpp-local-transcription
description: Transcribe audio files locally using whisper.cpp with Apple Silicon optimization. No API calls needed. Supports Japanese and multiple languages.
version: 1.0.0
author: hermes
license: MIT
metadata:
  hermes:
    tags: [Audio, Transcription, Local, STT, Voice]
prerequisites:
  commands: [whisper-cli]
---

# Whisper.cpp Local Transcription

Fast, accurate audio transcription using whisper.cpp — optimized for Apple Silicon. Runs entirely locally, no API keys needed.

## Installation

```bash
# Clone and build
cd /tmp && git clone https://github.com/ggerganov/whisper.cpp.git
cd whisper.cpp && mkdir -p build && cd build
cmake .. && make -j$(sysctl -n hw.ncpu)

# Binaries end up in: /tmp/whisper.cpp/build/bin/
# Main command: whisper-cli
```

## Model Downloads

Models are stored in `/tmp/whisper.cpp/models/` (or wherever the repo was cloned).

| Model | Size | JP Accuracy | Speed | Command |
|-------|------|-------------|-------|---------|
| tiny | ~75MB | Low | Fastest | `bash models/download-ggml-model.sh tiny` |
| base | ~142MB | Medium | Fast | `bash models/download-ggml-model.sh base` |
| small | ~461MB | **High (recommended)** | Good | `bash models/download-ggml-model.sh small` |

**日本語向けは `small` モデル一択。** tiny/base は日本語の認識精度が著しく低い。

## Usage

### Basic Transcription (Japanese)

```bash
whisper-cli -m models/ggml-small.bin -f audio.wav -l ja --output-txt
# Output: audio.wav.txt
```

### Auto-detect Language

```bash
whisper-cli -m models/ggml-small.bin -f audio.wav -l auto --output-txt
# Output shows: "auto-detected language: ja (p = 0.986182)"
```

### OGG/Voice Message Conversion

whisper-cli は WAV (PCM 16-bit, 16kHz mono) しか受け付けない。OGG 等は ffmpeg で変換必須：

```bash
ffmpeg -y -i input.ogg -ar 16000 -ac 1 -c:a pcm_s16le output.wav
whisper-cli -m models/ggml-small.bin -f output.wav -l ja --output-txt
```

### With Timestamps

```bash
whisper-cli -m models/ggml-small.bin -f audio.wav -l ja \
  --output-txt --output-srt --output-vtt
```

## Integration Pattern for Hermes

```python
import subprocess

def transcribe(audio_path, lang="ja", model="small"):
    # Convert to WAV first
    wav_path = "/tmp/transcribe_input.wav"
    subprocess.run([
        "ffmpeg", "-y", "-i", audio_path,
        "-ar", "16000", "-ac", "1", "-c:a", "pcm_s16le", wav_path
    ], capture_output=True)
    
    # Run whisper
    model_path = "/tmp/whisper.cpp/models/ggml-small.bin"
    result = subprocess.run([
        "/tmp/whisper.cpp/build/bin/whisper-cli",
        "-m", model_path,
        "-f", wav_path,
        "-l", lang,
        "--output-txt"
    ], capture_output=True, text=True, timeout=120)
    
    # Read output txt
    with open(f"{wav_path}.txt", "r") as f:
        return f.read().strip()
```

## Performance (Apple Silicon M-series)

- `small` model, 13秒音声 → ~1.1秒（エンコード2回、デコード1回）
- `tiny` model → sub-0.5秒だが精度が低い

## ⚠️ Pitfalls & Gotchas

### OGG/M4A/MP3 Not Supported
whisper-cli ONLY accepts raw WAV (PCM 16kHz, mono). Always convert first with ffmpeg.

### Tiny Model is Useless for Japanese
tiny (39MB) and base (142MB) have extremely poor Japanese recognition. Use small (461MB) minimum for Japanese tasks.

### Language Detection is Usually Accurate
Using `-l auto` works well — whisper detects language with >95% confidence in most cases. But for voice messages where you know the language, pin it with `-l ja` for best results.

### Build Requires cmake
cmake may not be installed by default: `brew install cmake`