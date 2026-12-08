# Hermes Agent

A small local chat agent that runs entirely on your own machine. It talks to a
local [Ollama](https://ollama.com) model, keeps a running memory of the
conversation on disk, and exposes that through two front-ends: an HTTP API and
a Discord bot.

No API keys, no cloud inference.

## How it works

```
Discord (!ask)  ─┐
                 ├─▶  run_agent()  ─▶  Ollama /api/generate  (phi3, streamed)
HTTP (POST /chat)┘         │
                           ├─ reads last 5 entries from memory.json for context
                           └─ appends the exchange back to memory.json
```

Memory is a flat JSON file of timestamped entries. On each turn the agent
replays the five most recent entries into the prompt as context, so it carries
continuity across restarts.

## Layout

| File | Role |
|------|------|
| `agent.py` | Builds the prompt, streams the Ollama response, records the exchange. |
| `memory.py` | Load/save the timestamped JSON memory file. |
| `main.py` | FastAPI app exposing `POST /chat`. |
| `discord_bot.py` | Discord client that answers messages beginning with `!ask`. |

## Prerequisites

[Ollama](https://ollama.com) running locally with the model pulled:

```bash
ollama pull phi3
```

## Setup

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

## Run

**HTTP API**

```bash
uvicorn main:app --reload        # http://localhost:8000
curl -X POST "http://localhost:8000/chat?message=hello"
```

Interactive docs at http://localhost:8000/docs.

**Discord bot**

Create a `.env` file with a bot token from the
[Discord developer portal](https://discord.com/developers/applications):

```
DISCORD_TOKEN=your-token-here
```

The bot needs the **Message Content** privileged intent enabled. Then:

```bash
python discord_bot.py
```

Ask it anything with `!ask how do I reverse a list in python`.

## Configuration

Model and endpoint are currently constants at the top of `agent.py`
(`OLLAMA_URL`, and `"model": "phi3"`). Change them there to use a different
local model.

## Limitations

- Memory is a single global file, not per-user or per-channel — every Discord
  user shares one conversation history, and it grows without bound.
- Context is a fixed window of the last 5 entries; there is no summarisation
  or retrieval.
- The agent has no tool or function calling — it only generates text.
- `POST /chat` takes `message` as a query parameter and has no auth.

## Possible next steps

Per-channel memory keyed by Discord channel ID, a request-body schema for
`/chat`, and tool calling so the agent can act rather than only answer.
