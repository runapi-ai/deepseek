<p align="center">
  <a href="https://github.com/runapi-ai/deepseek">
    <h3 align="center">DeepSeek API Skill for RunAPI</h3>
  </a>
</p>

<p align="center">
  Configure OpenAI-compatible Chat, Responses, or Anthropic-compatible Messages clients to use DeepSeek models on RunAPI.
</p>

<p align="center">
  <a href="https://runapi.ai/models/deepseek"><strong>Model Reference</strong></a> | <a href="https://github.com/runapi-ai/deepseek"><strong>Skill Repo</strong></a> | <a href="https://runapi.ai/models"><strong>All Models</strong></a>
</p>

<div align="center">

[![skills.sh](https://www.skills.sh/b/runapi-ai/deepseek)](https://www.skills.sh/runapi-ai/deepseek/deepseek)
[![ClawHub](https://img.shields.io/badge/ClawHub-runapi--deepseek-111827)](https://clawhub.ai/runapi-ai/runapi-deepseek)
[![License](https://img.shields.io/github/license/runapi-ai/deepseek)](https://github.com/runapi-ai/deepseek/blob/main/LICENSE)

</div>
<br/>

Call the DeepSeek API through RunAPI with OpenAI-compatible clients or
Anthropic-compatible Messages clients. Point clients at `https://runapi.ai/v1`
for Chat Completions and Responses, or `https://runapi.ai` for `/v1/messages`, send
`deepseek-flash`, `deepseek-v4.1-flash-1214`, `deepseek-v4.1-flash-1017`, `deepseek-v4-pro`,
`deepseek-v4-pro-0813`, `deepseek-v4-flash`, or `deepseek-v4-flash-vision-exp`,
or call `POST /v1/tools/search` for DeepSeek Search, and pay through one RunAPI
balance.
This skill teaches Claude Code, Codex, Gemini CLI, Cursor, and 50+ agents how
to wire DeepSeek requests through RunAPI.

The canonical agent file is `skills/deepseek/SKILL.md`.

## Install the skill

```bash
npx skills add runapi-ai/deepseek -g
```

Or paste this prompt to your AI agent:

```text
Install the deepseek skill for me:

1. Clone https://github.com/runapi-ai/deepseek
2. Copy the skills/deepseek/ directory into your
   user-level skills directory (e.g. ~/.claude/skills/
   for Claude Code, ~/.codex/skills/ for Codex).
3. Verify that SKILL.md is present.
4. Confirm the install path when done.
```

## Use DeepSeek on RunAPI

The current official revision is DeepSeek-V4.1-Flash-1214, updated on
2026-12-14. V4.1 Flash first launched on 2026-09-10. Use `deepseek-flash`;
`deepseek-v4-flash` and `deepseek-v4-flash-vision-exp` remain compatibility
names. The official upgrade does not establish the revision of every RunAPI
service option. Third-party versions remain unconfirmed unless separately
verified. See the [current model reference](https://runapi.ai/models/deepseek/v4.1-flash).

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_RUNAPI_TOKEN",
    base_url="https://runapi.ai/v1",
)

response = client.chat.completions.create(
    model="deepseek-v4-pro",
    messages=[{"role": "user", "content": "Hello, DeepSeek!"}],
)
print(response.choices[0].message.content)
```

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: "YOUR_RUNAPI_TOKEN",
  baseURL: "https://runapi.ai/v1",
});

const response = await client.chat.completions.create({
  model: "deepseek-v4-flash",
  messages: [{ role: "user", content: "Hello, DeepSeek!" }],
});
console.log(response.choices[0].message.content);
```

```bash
curl -X POST "https://runapi.ai/v1/chat/completions" \
  -H "Authorization: Bearer YOUR_RUNAPI_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4-pro",
    "messages": [{"role": "user", "content": "Hello, DeepSeek!"}]
  }'
```

Get a RunAPI API Key at <https://runapi.ai/api_keys>.

## Vision input

DeepSeek documents image input for `deepseek-flash`. Use it only where the
current model contract permits image input. RunAPI has not tested vision on
every service option. `deepseek-v4-flash-vision-exp` is a retired compatibility
alias, not a separate recommended vision model. For supported requests, use a
publicly reachable JPEG, PNG, GIF, or WebP URL in an `image_url` content part.

```python
response = client.chat.completions.create(
    model="deepseek-flash",
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "Describe this image."},
            {"type": "image_url", "image_url": {
                "url": "https://cdn.runapi.ai/public/samples/image.jpg"
            }
            },
        ],
    }],
)
print(response.choices[0].message.content)
```

## Responses API with one Flash function

`deepseek-v4-flash` supports one custom function with automatic selection.
Omit `tool_choice`.

```python
tool = {
    "type": "function",
    "name": "get_weather",
    "description": "Get weather for a city",
    "parameters": {
        "type": "object",
        "properties": {
            "city": {
                "type": "string",
            },
        },
        "required": ["city"],
    },
}

response = client.responses.create(
    model="deepseek-v4-flash",
    input="What is the weather in Shanghai?",
    tools=[tool],
)
print(response.output)
```

Return one matching `function_call_output` in the next request to receive final
text. The same lifecycle is available as one OpenAI `tool_calls` / tool result
pair or one Anthropic `tool_use` / `tool_result` pair.

## Anthropic-compatible option

```bash
ANTHROPIC_BASE_URL=https://runapi.ai \
ANTHROPIC_API_KEY=YOUR_RUNAPI_TOKEN \
claude
```

Use model `deepseek-flash`, `deepseek-v4.1-flash-1214`, `deepseek-v4.1-flash-1017`, `deepseek-v4-pro`,
`deepseek-v4-pro-0813`, `deepseek-v4-flash`, or `deepseek-v4-flash-vision-exp`
when calling `POST /v1/messages`.

## DeepSeek Search

Run synchronous web search with `POST /v1/tools/search`. Omit `model` (the path
selects DeepSeek Search). `query` is required (1–128 characters); optional
fields are `count` (integer 1–50), `ori_question` (1–128 characters or `null`),
`localization` (string), and `need_content` (boolean). An empty `results` array
incurs no charge.

```bash
curl -X POST "https://runapi.ai/v1/tools/search" \
  -H "Authorization: Bearer YOUR_RUNAPI_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "DeepSeek V4 release",
    "count": 5,
    "need_content": true
  }'
```

## Supported DeepSeek models

| Model ID | Notes |
|---|---|
| `deepseek-flash` | Current V4.1 Flash 1214 official revision for fast text and reasoning |
| `deepseek-v4-flash-vision-exp` | Historical compatibility alias, not a separate vision model |
| `deepseek-v4-pro` | Higher-quality DeepSeek text and reasoning tasks |
| `deepseek-v4-flash` | Compatibility alias for Flash |
| `deepseek-v4.1-flash-1214` | Pinned V4.1 Flash 1214 revision; all four compatibility protocols |
| `deepseek-v4.1-flash-1017` | Pinned V4.1 Flash 1017 revision; Chat Completions and Messages only |
| `deepseek-v4-pro-0813` | Pinned V4 Pro 0813 revision |

The pinned `deepseek-v4.1-flash-1214` revision supports Chat Completions,
Anthropic Messages, Responses and Gemini generateContent (including streaming).
Use `deepseek-flash` for floating Flash revisions. See [Pricing](https://runapi.ai/models/deepseek/v4.1-flash-1214).

## Consistent cross-protocol subset

- `deepseek-v4.1-flash-1017` supports Chat Completions and Anthropic Messages
  only. All other DeepSeek models (`deepseek-flash`, `deepseek-v4-pro`,
  `deepseek-v4-pro-0813`, `deepseek-v4.1-flash-1214`, `deepseek-v4-flash`, and
  `deepseek-v4-flash-vision-exp`) support text input, sync responses, SSE
  terminal events, canonical token Usage, and protocol-specific public errors on
  Chat, Responses, Messages, and Gemini `contents`.
- Flash supports one custom function and one serial call/result lifecycle.
  Omit `tool_choice`; automatic selection is supported.
- Do not send tools to Pro or Vision Exp when consistent behavior is required. Multiple or
  parallel calls, explicit tool selection, hosted/MCP/non-function tools,
  Responses state or storage, reasoning references or controls, prompt-cache
  controls, signed thinking, citations, documents, and multimodal content on
  Pro or Flash are outside this verified text subset. Image support requires
  separate evidence for the selected service option.
- Requests outside the subset may return a 4xx response before Usage reservation.
  RunAPI does not silently drop these fields.
- Terminal Usage is preserved as returned; RunAPI does not synthesize cache
  fields.

## Links

- DeepSeek API on RunAPI: <https://runapi.ai/models/deepseek>
- Provider page: <https://runapi.ai/providers/deepseek>
- Browse the full RunAPI catalog: <https://runapi.ai/models>
- Skill repository: <https://github.com/runapi-ai/deepseek>

## Agent rules

- Keep API keys in `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, or your secret
  manager; never inline them in commits or shell history.
- Stream long responses (`stream: true`) so the agent can release the
  terminal/IO loop early.
- For pricing, rate-limit, and commercial-usage answers, link to
  <https://runapi.ai/models/deepseek> rather than this README.

## License

Licensed under the Apache License, Version 2.0.
