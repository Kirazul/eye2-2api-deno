# eye2-2api-deno

A Deno server that provides an OpenAI-compatible API for eye2.ai models.

## Features

- OpenAI-compatible `/v1/chat/completions` endpoint
- Streaming responses (SSE)
- Multiple model support: GPT-4, Claude, Gemini, Grok, Mistral, Qwen, DeepSeek, Llama, and more
- Built-in Web UI for testing

## Requirements

- [Deno](https://deno.land/) 1.40+

## Usage

```bash
deno run --allow-net --allow-env server.ts
```

Server runs on `http://localhost:8000`

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Web UI |
| `/v1/models` | GET | List available models |
| `/v1/chat/completions` | POST | Chat completions (OpenAI format) |

## Available Models

- `chat_gpt` (default)
- `claude`
- `gemini`
- `grok_ai`
- `mistral_ai`
- `qwen`
- `deepseek`
- `llama`
- `ai21`
- `amazon_nova`
- `glm`
- `moonshot`

## Example Request

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude",
    "messages": [{"role": "user", "content": "Hello!"}],
    "stream": true
  }'
```

## Environment Variables

- `API_MASTER_KEY` - Optional API key for authentication (default: "1" = no auth)

## License

MIT
