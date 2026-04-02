---
name: local-model-setup
description: Mac miniでのローカルLLM/Visionモデルのセットアップ手順
category: mlops
---

# Local Model Setup for Hiro's Mac mini

## Ollama + Vision Model (qwen3-vl:2b)

### Install
```bash
brew install ollama
brew services start ollama
```

### Download Vision Model
```bash
ollama pull qwen3-vl:2b
```
- Size: ~1.9 GB
- Apple Silicon optimized
- Use via API: POST localhost:11434/api/generate with base64 image

### API Usage Example
```python
import base64, json, urllib.request
with open("image.jpg", "rb") as f:
    b64 = base64.b64encode(f.read()).decode()
payload = json.dumps({
    "model": "qwen3-vl:2b",
    "prompt": "Describe the image",
    "images": [b64],
    "stream": False
})
req = urllib.request.Request("http://localhost:11434/api/generate",
    data=payload.encode(), headers={"Content-Type": "application/json"})
with urllib.request.urlopen(req, timeout=180) as resp:
    result = json.loads(resp.read())
```

## Whisper.cpp (Audio Transcription)

### Build
```bash
cd /tmp && git clone https://github.com/ggerganov/whisper.cpp.git
cd whisper.cpp && mkdir -p build && cd build && cmake ..
make -j$(sysctl -n hw.ncpu)
```

### Download Model (Small = Japanese)
```bash
bash models/download-ggml-model.sh small
```
- Model path: models/ggml-small.bin (~461MB)
- Japanese support: excellent

### Usage
```bash
# Convert OGG/MP3 to WAV first
ffmpeg -y -i input.ogg -ar 16000 -ac 1 -c:a pcm_s16le output.wav

# Transcribe
./build/bin/whisper-cli -m models/ggml-small.bin -f output.wav -l ja --output-txt
```

## Playwright (Browser Automation)
```bash
# In hermes-agent venv
cd ~/.hermes/hermes-agent
uv pip install playwright
uv run python -m playwright install chromium
```

## Key Architecture
- Main agent (El): Commander, API-based operations
- Sub-agent: Browser vision control via qwen3-vl:2b + Playwright
- Audio: whisper.cpp local transcription
- All local models run on Mac mini (Apple Silicon)
