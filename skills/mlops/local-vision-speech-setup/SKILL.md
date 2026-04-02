---
name: local-vision-speech-setup
description: Setup and usage of lightweight local vision (Ollama Qwen3-VL 2B) and speech (whisper.cpp small) models on macOS Apple Silicon.
tags: [mlops, ollama, vision, speech, macos]
---

# Local Vision & Speech Setup (macOS)

## 1. Vision Model (Ollama + Qwen3-VL 2B)

**Installation:**
```bash
brew install ollama
brew services start ollama
ollama pull qwen3-vl:2b  # ~1.9GB
```

**Testing an image (API method — preferred for reliability):**
```python
import urllib.request, json, base64

with open("/path/to/image.jpg", "rb") as f:
    img_b64 = base64.b64encode(f.read()).decode()

payload = {
    "model": "qwen3-vl:2b",
    "prompt": "Describe this image in detail.",
    "images": [img_b64],
    "stream": False
}
req = urllib.request.Request(
    "http://localhost:11434/api/generate",
    data=json.dumps(payload).encode(),
    headers={"Content-Type": "application/json"}
)
with urllib.request.urlopen(req, timeout=180) as resp:
    print(json.loads(resp.read())["response"])
```

## 2. Speech Recognition (whisper.cpp + small model)

**Installation:**
```bash
brew install cmake git
git clone https://github.com/ggerganov/whisper.cpp.git
cd whisper.cpp && mkdir build && cd build
cmake .. && make -j$(sysctl -n hw.ncpu)
cd .. && bash models/download-ggml-model.sh small
```

**Binary:** `whisper.cpp/build/bin/whisper-cli`
**Model:** `whisper.cpp/models/ggml-small.bin`

**Usage:**
```bash
# First convert audio to 16kHz mono WAV (required)
ffmpeg -y -i input.ogg -ar 16000 -ac 1 -c:a pcm_s16le output.wav

# Then transcribe
whisper-cli -m models/ggml-small.bin -f output.wav -l ja --output-txt
```

## 3. Sub-agent Delegation Pattern

When delegating image or speech tasks to sub-agents, use `delegate_task` with the Ollama API
or whisper-cli commands. Sub-agents have their own terminal sessions and can call
`localhost:11434` (Ollama) or local binaries directly.

```python
# Example: delegate image analysis to a sub-agent
delegate_task(
    goal="Analyze this image and return a detailed description",
    context="Use the Ollama API at localhost:11434/api/generate with model qwen3-vl:2b. Encode the image as base64 and send in the images array."
)
```

## Pitfalls
- **Ollama `--image` CLI flag** does NOT work reliably on v0.19.0. Always use the `/api/generate` endpoint with base64-encoded images.
- **Qwen2.5-VL** does not exist on Ollama. The current stable vision model is `qwen3-vl:2b`.
- **Whisper.cpp audio format**: Must be 16kHz, mono, PCM WAV (`pcm_s16le`). OGG/MP3 files will fail with "Unknown error". Always convert with ffmpeg first.
- **Model downloads**: `ollama pull` can fail if the tag is wrong. Use `ollama.com/search` for valid model names.
- **whisper.cpp build**: Requires `cmake`. Apple Silicon ARM NEON / Metal optimizations are enabled automatically by `cmake ..`.
