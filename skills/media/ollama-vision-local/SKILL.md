---
name: ollama-vision-local
description: Run vision-language models locally via Ollama for image analysis. Uses qwen3-vl:2b (1.9GB) as the recommended lightweight vision model.
version: 1.0.0
author: hermes
metadata:
  hermes:
    tags: [Vision, Image Analysis, Local, Ollama, Multimodal]
prerequisites:
  commands: [ollama]
---

# Ollama Local Vision Models

Run vision-language models locally on macOS via Ollama. No API calls needed.

## Ollama Installation

```bash
brew install ollama
brew services start ollama
```

## Vision Models

### Qwen3-VL 2B (Recommended — Lightweight)

```bash
ollama pull qwen3-vl:2b  # ~1.9GB
```

- Apple Silicon optimized
- ~19秒 for a detailed description (2B model)
- Supports Japanese and English responses

### Usage via API (Recommended)

The CLI `--image` flag is NOT supported in some ollama versions. Use the API instead:

```bash
# Convert image to base64
base64 -i /path/to/image.jpg | tr -d '\n'

# API call
curl -X POST http://localhost:11434/api/generate \
  -d '{
    "model": "qwen3-vl:2b",
    "prompt": "Describe this image",
    "images": ["base64_encoded_image_here"],
    "stream": false
  }'
```

### Using from Python

```python
import json, base64, urllib.request

with open(image_path, "rb") as f:
    image_b64 = base64.b64encode(f.read()).decode("utf-8")

payload = {
    "model": "qwen3-vl:2b",
    "prompt": "Describe this image in detail.",
    "images": [image_b64],
    "stream": False
}

req = urllib.request.Request(
    "http://localhost:11434/api/generate",
    data=json.dumps(payload).encode("utf-8"),
    headers={"Content-Type": "application/json"}
)

with urllib.request.urlopen(req, timeout=120) as resp:
    result = json.loads(resp.read().decode("utf-8"))
    print(result.get("response", "No response"))
```

## Model Naming Gotcha

**The model registry naming changed.** `qwen2.5-vl` does NOT exist on Ollama. The correct name is:
- ✅ `qwen3-vl:2b` (latest)
- ❌ `qwen2.5-vl:2b` (404 Not Found)
- ❌ `qwen2.5vl` (404 Not Found)

Always check `https://ollama.com/search?v=vision` for current model names.

## Subagent Delegation Pattern

For Hermes, delegate vision tasks to subagents to offload from the main model:

```python
# delegate_task to subagent with local ollama context
subagent runs: ollama API call → gets image description → returns to main agent
```

## ⚠️ Pitfalls & Gotchas

### CLI vs API for Images
`ollama run model --image file.jpg` may not work in all versions. Use the API `/api/generate` endpoint with base64-encoded images for reliability.

### macOS base64 Encoding
On macOS, use `base64 -i file | tr -d '\n'` (not `base64 file`). The `-i` flag is required on macOS.

### First-Run Warm-Up
The first inference with a vision model takes ~10-20 seconds to load into memory. Subsequent runs are faster due to model caching.

### Ollama Registry 404s
API endpoints like `registry.ollama.ai/v2/library/` may not work for vision models. Use the website `ollama.com/search?v=vision` to discover available models.