# termgpt

`termgpt` is a ChatGPT-style terminal chat app that works with multiple LLM providers through a unified interface.

## Project outline

### Core goals
- Terminal-first chat UX with persistent local chat history.
- Provider-agnostic architecture for any OpenAI-compatible API endpoint.
- First-class custom integrations for non-OpenAI-compatible APIs.
- Multimodal context support (files, images, and videos when supported by model/provider).

### Functional requirements
- Chat like a regular assistant in a terminal session.
- Store chats locally and reload them on startup.
- Search historical chats with fuzzy search.
- Auto-generate chat titles from early conversation context.
- Add context by:
  - Drag-and-drop files into terminal
  - Pasting file paths
  - Pasting images/videos (when model supports it)

### Provider support requirements
- OpenAI-compatible endpoints (base URL + API key configurable).
- Built-in setup profiles for:
  - OpenAI API
  - OpenRouter API
  - Gemini API
  - Claude API
  - Grok API
  - Existing ChatGPT Codex subscription connection
  - OpenCode Zero/Go and similar OpenAI-compatible providers

## Suggested architecture

### 1) CLI app layer
- REPL loop for interactive chat.
- Commands for new/list/open/delete/search chat sessions.
- Attachment handling pipeline for text/files/media.

### 2) Provider adapter layer
- `OpenAICompatibleAdapter` for all OpenAI-style APIs.
- Dedicated adapters for providers with custom auth/payload formats (e.g., Gemini/Grok if needed).
- Unified interface:
  - `sendMessage(messages, options)`
  - `listModels()`
  - `validateConfig()`

### 3) Local storage layer
- SQLite or JSONL-backed chat persistence.
- Indexed metadata for fast retrieval and fuzzy search:
  - Chat ID
  - Title
  - Timestamps
  - Provider/model
  - Message/attachment records

### 4) Search and title generation
- Fuzzy title/content search (e.g., Fuse-style scoring).
- Auto-title generation after first user/assistant exchange.
- Optional background re-title command for old chats.

## Setup instructions by provider

> Store secrets in environment variables and never commit API keys.

### OpenAI API
```bash
export TERMGPT_PROVIDER=openai
export OPENAI_API_KEY=your_key
export OPENAI_BASE_URL=https://api.openai.com/v1
```

### OpenRouter API
```bash
export TERMGPT_PROVIDER=openrouter
export OPENAI_API_KEY=your_openrouter_key
export OPENAI_BASE_URL=https://openrouter.ai/api/v1
```

### Gemini API
```bash
export TERMGPT_PROVIDER=gemini
export GEMINI_API_KEY=your_key
```

### Claude API
```bash
export TERMGPT_PROVIDER=claude
export CLAUDE_API_KEY=your_key
```

### Grok API
```bash
export TERMGPT_PROVIDER=grok
export GROK_API_KEY=your_key
```

### Existing ChatGPT Codex subscription
Use a `codex` provider profile that maps to your authenticated subscription/session configuration and exposes it through the same provider interface as other backends.

### OpenCode Zero/Go (or similar OpenAI-compatible providers)
```bash
export TERMGPT_PROVIDER=opencode
export OPENAI_API_KEY=your_key
export OPENAI_BASE_URL=https://your-provider.example/v1
```

## Non-functional expectations
- Cross-platform terminal support (Linux/macOS/Windows terminals).
- Secure-by-default config handling.
- Graceful failures for unsupported multimodal inputs per model.
- Minimal startup and chat latency with streaming output support.
