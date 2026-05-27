---
name: "vision-router"
description: "Auto-detect image/video recognition requests and route them to any configurable third-party multimodal API (OpenAI, MiMo, Claude, Gemini, Qwen-VL, or any OpenAI-compatible endpoint). Triggers: photo recognition, image analysis, OCR, video frame analysis, 'what's in this picture'"
---

# Vision Router — 第三方多模态视觉识别路由

Automatically detects when a user's request involves **photo recognition, video analysis, image understanding, or visual content analysis**, then routes the request to your chosen third-party multimodal model instead of using the built-in vision.

**Supports any multimodal API** that accepts base64 images — OpenAI GPT-4o, Anthropic Claude, Google Gemini, Xiaomi MiMo, Qwen-VL, DeepSeek-VL, or any OpenAI-compatible endpoint.

---

## 安装说明 / Installation

### 方式一：Cowork / Claude Desktop 用户（推荐）

1. 下载 `vision-router.skill.md` 到本地
2. 打开文件，找到 `API Configuration` 部分，填入你自己的 API Key 和模型信息
3. 在对话框中发送：`/vision-router` 或上传一张图片
4. 首次使用时会提示安装 skill，确认即可

```bash
# 或者用命令行直接创建 skill
# 将 vision-router.skill.md 复制到 skills 目录后重启即可
```

### 方式二：手动导入

将 `vision-router.skill.md` 中的内容通过 skill 管理界面粘贴导入，然后修改 API 配置部分填入你的密钥。

### 方式三：直接作为 Claude Code Custom Slash Command

```bash
# 放到项目的 .claude/commands/ 目录下
mkdir -p .claude/commands/
cp vision-router.skill.md .claude/commands/vision-router.md
# 然后在 Claude Code 中输入 /vision-router 即可调用
```

### 前置要求

- Python 3.7+（用于图片 base64 编码和 API 调用，bash curl 对大图片有参数长度限制）
- 一个支持多模态（vision）的 API Key，比如：
  - [OpenAI API](https://platform.openai.com/api-keys) — 模型 `gpt-4o`
  - [Anthropic API](https://console.anthropic.com/) — 模型 `claude-sonnet-4-20250514`
  - [Google Gemini API](https://aistudio.google.com/apikey) — 模型 `gemini-2.5-flash`
  - [Xiaomi MiMo](https://api.xiaomimimo.com) — 模型 `mimo-v2-omni`
  - [OpenRouter](https://openrouter.ai/keys) — 统一接入，支持多模型切换
  - 本地模型（Ollama/LM Studio 等）— 无需 API Key

---

## Quick Setup

Edit the **API Configuration** section below with your own credentials. Choose any provider:

| Provider | Vision Model | Auth Header | Auth Prefix | Base URL |
|----------|-------------|-------------|-------------|----------|
| OpenAI | `gpt-4o` | `Authorization` | `Bearer ` | `https://api.openai.com/v1` |
| Anthropic | `claude-sonnet-4-20250514` | `x-api-key` | *(raw key)* | `https://api.anthropic.com/v1` |
| Google Gemini | `gemini-2.5-flash` | `x-goog-api-key` | *(raw key)* | `https://generativelanguage.googleapis.com/v1beta/openai` |
| Xiaomi MiMo | `mimo-v2-omni` | `api-key` | *(raw key)* | `https://api.xiaomimimo.com/v1` |
| OpenRouter | `openai/gpt-4o` | `Authorization` | `Bearer ` | `https://openrouter.ai/api/v1` |
| Qwen-VL (DashScope) | `qwen-vl-max` | `Authorization` | `Bearer ` | `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| DeepSeek-VL | `deepseek-chat` | `Authorization` | `Bearer ` | `https://api.deepseek.com/v1` |
| Ollama (local) | `llava:latest` | *(omit)* | *(omit)* | `http://localhost:11434/v1` |

---

## API Configuration

> **⚠️ 使用前必须修改以下配置！Replace the placeholder values below with your own API key and endpoint.**

```yaml
# ═══════════════════════════════════════════════════════
# 选一个提供商，取消注释并填入你的 API Key
# Pick ONE provider, uncomment and fill in your credentials
# ═══════════════════════════════════════════════════════

# ── OpenAI ──
# VISION_PROVIDER: openai
# VISION_API_KEY: sk-your-openai-key
# VISION_BASE_URL: https://api.openai.com/v1
# VISION_MODEL: gpt-4o
# VISION_AUTH_HEADER: Authorization
# VISION_AUTH_PREFIX: "Bearer "

# ── Anthropic Claude ──
# VISION_PROVIDER: anthropic
# VISION_API_KEY: sk-ant-your-anthropic-key
# VISION_BASE_URL: https://api.anthropic.com/v1
# VISION_MODEL: claude-sonnet-4-20250514
# VISION_AUTH_HEADER: x-api-key
# VISION_AUTH_PREFIX: ""

# ── Google Gemini ──
# VISION_PROVIDER: gemini
# VISION_API_KEY: AIza-your-google-key
# VISION_BASE_URL: https://generativelanguage.googleapis.com/v1beta/openai
# VISION_MODEL: gemini-2.5-flash
# VISION_AUTH_HEADER: x-goog-api-key
# VISION_AUTH_PREFIX: ""

# ── Xiaomi MiMo ──
# VISION_PROVIDER: mimo
# VISION_API_KEY: sk-your-mimo-key
# VISION_BASE_URL: https://api.xiaomimimo.com/v1
# VISION_MODEL: mimo-v2-omni
# VISION_AUTH_HEADER: api-key
# VISION_AUTH_PREFIX: ""

# ── OpenRouter (统一接入，可切换多模型) ──
# VISION_PROVIDER: openrouter
# VISION_API_KEY: sk-or-your-openrouter-key
# VISION_BASE_URL: https://openrouter.ai/api/v1
# VISION_MODEL: openai/gpt-4o
# VISION_AUTH_HEADER: Authorization
# VISION_AUTH_PREFIX: "Bearer "

# ── 阿里云 Qwen-VL (DashScope) ──
# VISION_PROVIDER: qwen
# VISION_API_KEY: sk-your-dashscope-key
# VISION_BASE_URL: https://dashscope.aliyuncs.com/compatible-mode/v1
# VISION_MODEL: qwen-vl-max
# VISION_AUTH_HEADER: Authorization
# VISION_AUTH_PREFIX: "Bearer "

# ── 本地模型 Ollama ──
# VISION_PROVIDER: ollama
# VISION_API_KEY: not-needed
# VISION_BASE_URL: http://localhost:11434/v1
# VISION_MODEL: llava:latest
# VISION_AUTH_HEADER: Authorization
# VISION_AUTH_PREFIX: "Bearer "

# ═══════════════════════════════════════════════════════
# 通用设置 / Common settings
# ═══════════════════════════════════════════════════════
VISION_MAX_TOKENS: 1024
VISION_TIMEOUT_SECONDS: 60
```

---

## Triggers — When This Skill Activates

The skill activates automatically when **any** of the following is detected:

### File-based triggers
- User uploads an image file (PNG, JPG, JPEG, WebP, GIF, BMP)
- User uploads a video file or video screenshot/keyframe
- Image data is present in the conversation context

### Text-based triggers
- Messages containing: "look at this", "identify this photo", "analyze this image", "what's in this picture", "describe this image", "take a look"
- Chinese triggers: "看看这张图", "识别这张照片", "分析这个画面", "图里有什么", "描述这张图", "帮我看看"
- Video-related: "video", "frame", "screenshot", "画面中", "截图中", "照片里", "图片里", "图中"
- Any explicit request requiring visual understanding (OCR, chart interpretation, scene analysis, object detection)

---

## How It Works

```
User sends image + question
        │
        ▼
┌─────────────────────┐
│ 1. Detect trigger   │ ← Checks file type & message text
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐
│ 2. Read image file  │ ← Determine format (PNG/JPG/etc.)
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐
│ 3. Base64 encode    │ ← Encode raw bytes to base64 string
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐
│ 4. Build API request│ ← OpenAI Chat Completions format
│   (Python script)   │   with image_url content block
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐
│ 5. Call vision API  │ ← POST to /v1/chat/completions
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐      ┌──────────────────────┐
│ 6. Parse response   │─OK──▶│ Present to user      │
│                     │      └──────────────────────┘
│   On error ─────────┼──────▶ Fallback to built-in │
└─────────────────────┘       │ vision (if available)│
                              └──────────────────────┘
```

---

## API Call Templates

### Python (Recommended — handles large base64 payloads)

> **Why Python instead of bash curl:** Base64-encoded images can exceed 1MB of text. Bash has an argument length limit (~128KB–2MB depending on the system), so `curl -d "..."` will fail with "Argument list too long" for most photos. Python's `urllib.request` sends data through stdin/a pipe and has no such limit.

```python
import base64, json, urllib.request, sys

# ═══════════════════════════════════════════════════════
# 改这里！Edit these 5 lines for your provider
# ═══════════════════════════════════════════════════════
API_KEY     = "YOUR_API_KEY_HERE"        # 你的 API Key
BASE_URL    = "https://api.openai.com/v1" # API 地址
MODEL       = "gpt-4o"                   # 多模态模型名
AUTH_HEADER = "Authorization"            # 认证 Header 名
AUTH_PREFIX = "Bearer "                  # Key 前缀（无前缀则填 ""）
# ═══════════════════════════════════════════════════════
# Provider quick reference:
#   OpenAI:     BASE_URL="https://api.openai.com/v1"           AUTH_HEADER="Authorization"  AUTH_PREFIX="Bearer "
#   Anthropic:  BASE_URL="https://api.anthropic.com/v1"        AUTH_HEADER="x-api-key"      AUTH_PREFIX=""
#   Gemini:     BASE_URL="https://generativelanguage.googleapis.com/v1beta/openai"  AUTH_HEADER="x-goog-api-key"  AUTH_PREFIX=""
#   MiMo:       BASE_URL="https://api.xiaomimimo.com/v1"       AUTH_HEADER="api-key"        AUTH_PREFIX=""
#   OpenRouter: BASE_URL="https://openrouter.ai/api/v1"        AUTH_HEADER="Authorization"  AUTH_PREFIX="Bearer "
#   Qwen-VL:    BASE_URL="https://dashscope.aliyuncs.com/compatible-mode/v1"  AUTH_HEADER="Authorization"  AUTH_PREFIX="Bearer "
#   Ollama:     BASE_URL="http://localhost:11434/v1"           AUTH_HEADER="Authorization"  AUTH_PREFIX="Bearer "  (any key)
# ═══════════════════════════════════════════════════════

IMAGE_PATH = sys.argv[1] if len(sys.argv) > 1 else "/path/to/image.png"
USER_PROMPT = sys.argv[2] if len(sys.argv) > 2 else "Describe this image in detail."

# Detect media type from extension
ext = IMAGE_PATH.lower().rsplit(".", 1)[-1]
media_types = {"png": "image/png", "jpg": "image/jpeg", "jpeg": "image/jpeg",
               "webp": "image/webp", "gif": "image/gif", "bmp": "image/bmp"}
media_type = media_types.get(ext, "image/png")

with open(IMAGE_PATH, "rb") as f:
    img_b64 = base64.b64encode(f.read()).decode("utf-8")

payload = json.dumps({
    "model": MODEL,
    "max_tokens": 1024,
    "messages": [{
        "role": "user",
        "content": [
            {"type": "text", "text": USER_PROMPT},
            {"type": "image_url", "image_url": {
                "url": f"data:{media_type};base64,{img_b64}"
            }}
        ]
    }]
}).encode("utf-8")

auth_value = f"{AUTH_PREFIX}{API_KEY}"
req = urllib.request.Request(
    f"{BASE_URL}/chat/completions",
    data=payload,
    headers={
        "Content-Type": "application/json",
        AUTH_HEADER: auth_value
    },
    method="POST"
)

try:
    with urllib.request.urlopen(req, timeout=60) as resp:
        result = json.loads(resp.read().decode("utf-8"))
        content = result["choices"][0]["message"]["content"]
        print(content)
except urllib.error.HTTPError as e:
    error_body = e.read().decode("utf-8") if e.fp else ""
    print(f"API Error {e.code}: {error_body}", file=sys.stderr)
    sys.exit(1)
except Exception as e:
    print(f"Request failed: {e}", file=sys.stderr)
    sys.exit(1)
```

### Bash (text-only — for quick testing without images)

```bash
curl -s -X POST "https://api.openai.com/v1/chat/completions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "gpt-4o",
    "max_tokens": 256,
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

---

## Supported Vision Tasks

| Task | Example Prompt |
|------|---------------|
| Image description | "Describe everything visible in this image in detail." |
| OCR / Text extraction | "Extract and transcribe all text visible in this image." |
| Object detection | "List every object you can identify in this image." |
| Scene analysis | "Analyze the setting, mood, and composition of this image." |
| Chart interpretation | "Read and interpret the data shown in this chart or graph." |
| Screenshot reading | "Describe every UI element visible in this screenshot." |
| Document scanning | "Transcribe this scanned document. Preserve formatting." |
| Video frame analysis | "Describe what is happening in this video frame." |

---

## Error Handling & Fallbacks

The skill includes layered fallback behavior:

1. **Try the configured vision API** — primary path
2. **On 401/403 (auth error)** — report clearly: check your API key
3. **On 404 (endpoint not found)** — the model may not support images; try a different model
4. **On network/timeout errors** — retry once, then fall back
5. **On any unrecoverable error** — fall back to the assistant's built-in vision capability (if available), or explain the limitation to the user

### Edge cases handled

- **Large images (>20MB):** Resize/compress before encoding (use Python PIL/Pillow if available)
- **Base64 encoding failure:** Try reading the file in binary mode with a different approach
- **Response parsing failure:** Show the raw API response for debugging
- **Unsupported image formats:** Convert to PNG before sending (requires Pillow)

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| `401 Unauthorized` | Invalid or expired API key | Regenerate your key in the provider's dashboard |
| `403 Forbidden` | Key lacks permissions or endpoint blocked | Check key permissions; try through a proxy |
| `404 Not Found` | Wrong endpoint or model name | Verify `BASE_URL` and `MODEL` values |
| `Argument list too long` | Bash curl with large base64 image | Use the Python template instead |
| "No endpoints found that support image input" | Model doesn't support vision | Switch to a multimodal model (gpt-4o, mimo-v2-omni, etc.) |
| Empty/short response | `max_tokens` too low | Increase `VISION_MAX_TOKENS` to at least 512 |

---

## Customization — Provider Quick Reference

All supported providers and their exact configuration values:

| Provider | Model (example) | Base URL | Auth Header | Auth Prefix |
|----------|----------------|----------|-------------|-------------|
| **OpenAI** | `gpt-4o` | `https://api.openai.com/v1` | `Authorization` | `Bearer ` |
| **Anthropic** | `claude-sonnet-4-20250514` | `https://api.anthropic.com/v1` | `x-api-key` | *(none)* |
| **Google Gemini** | `gemini-2.5-flash` | `https://generativelanguage.googleapis.com/v1beta/openai` | `x-goog-api-key` | *(none)* |
| **Xiaomi MiMo** | `mimo-v2-omni` | `https://api.xiaomimimo.com/v1` | `api-key` | *(none)* |
| **OpenRouter** | `openai/gpt-4o` | `https://openrouter.ai/api/v1` | `Authorization` | `Bearer ` |
| **Qwen-VL (DashScope)** | `qwen-vl-max` | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `Authorization` | `Bearer ` |
| **DeepSeek** | `deepseek-chat` | `https://api.deepseek.com/v1` | `Authorization` | `Bearer ` |
| **Together AI** | `meta-llama/Llama-3.2-11B-Vision` | `https://api.together.xyz/v1` | `Authorization` | `Bearer ` |
| **Groq** | `llama-3.2-11b-vision-preview` | `https://api.groq.com/openai/v1` | `Authorization` | `Bearer ` |
| **Azure OpenAI** | *(your deployment)* | `https://<resource>.openai.azure.com/openai/deployments/<deployment>/chat/completions?api-version=2024-02-15-preview` | `api-key` | *(none)* |
| **Ollama (local)** | `llava:latest` | `http://localhost:11434/v1` | `Authorization` | `Bearer ` |
| **LM Studio (local)** | *(loaded model)* | `http://localhost:1234/v1` | `Authorization` | `Bearer ` |

> **Note on Anthropic / Gemini:** These providers have **native multimodal support in their OpenAI-compatible endpoints**. If using an endpoint that doesn't, the skill falls back gracefully and reports the error. Some providers (like Anthropic) may require a specific API version header — add `"anthropic-version": "2023-06-01"` to the headers if needed.

---

## License

MIT — use, modify, and share freely. Attribution appreciated but not required.
