---
name: ollama-vision-setup
description: Set up lightweight vision-language models locally using Ollama for image analysis tasks
category: mlops
---

## Setup Ollama + Vision Model on macOS

### 1. Install Ollama
```bash
brew install ollama
brew services start ollama
```

### 2. Available Vision Models
**Do NOT use `qwen2.5-vl`** — it does NOT exist in the Ollama registry (returns 404).

The correct/current Ollama vision models are:

| Model | Tag | Size | Notes |
|-------|-----|------|-------|
| **qwen3-vl** | `:2b` | ~2.7GB | Best accuracy/size balance. OCR, receipt analysis, multi-modal |
| **qwen3-vl** | `:4b` | ~5GB | Higher accuracy, uses more RAM |
| **moondream** | `:latest` | ~1.8GB | Fastest, lightweight edge model |
| **qwen3.5** | `:2b` | ~2GB | Multimodal with thinking/tools. Newest family |
| **translategemma** | `:4b` | ~6GB | Translation-focused with vision |

### 3. Pull Model
```bash
ollama pull qwen3-vl:2b       # Recommended for accuracy + speed balance
# or
ollama pull moondream          # Ultra-lightweight alternative
# or
ollama pull qwen3.5:2b         # Newest family, multimodal + reasoning
```

### 4. Verify
```bash
ollama list
```

### Using with Hermes Subagents
Configure the subagent to use the local Ollama endpoint:
```
base_url: http://localhost:11434/v1
provider: openai  # Ollama has OpenAI-compatible API
model: qwen3-vl:2b
```

### Pitfalls
- **`qwen2.5-vl` doesn't exist on Ollama** — the model family moved to `qwen3-vl`
- **`ollama search` doesn't exist** — use `https://ollama.com/search` in browser instead
- **Ollama registry v2 API** (`registry.ollama.ai/v2/library/...`) returns 404 for most models — use `ollama pull` directly
- The Ollama OpenAI-compatible API is at `http://localhost:11434/v1`
