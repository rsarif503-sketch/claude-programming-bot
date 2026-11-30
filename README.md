# Claude AI Programming Telegram Bot

## Features
- Public Telegram bot using Claude API
- HTML/CSS, JavaScript, Python, Java coding help
- Code explanation and debugging prompts
- Reads text-based `.html`, `.htm`, `.py`, `.js`, `.css`, `.java`, `.txt`, `.json` files (up to 200 KB)
- Per-user short conversation memory (in RAM)
- Basic request cooldown and output splitting

**Important:** Uploaded code is analyzed as text only. It is never executed.
The bot does not guarantee that generated code is correct or secure.

## 1. Create credentials
1. Create a Telegram bot with BotFather and copy its bot token.
2. Create an API key in Anthropic Console.
3. Never share either key in chats or commit them to GitHub.

## 2. Deploy on a cloud server
Use a Python 3.11+ host that supports a long-running worker/container.
Upload `bot.py`, `requirements.txt`, and `Dockerfile`.
Set these environment variables in the host dashboard:
- `BOT_TOKEN`
- `ANTHROPIC_API_KEY`
- `CLAUDE_MODEL` (optional; default `claude-sonnet-4-5`)

Build and run the Dockerfile. Keep exactly one running bot instance when using polling;
multiple polling instances with the same token can conflict.

## 3. Run locally for testing
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export BOT_TOKEN='your-telegram-token'
export ANTHROPIC_API_KEY='your-anthropic-key'
python bot.py
```

On Windows PowerShell use `$env:BOT_TOKEN="..."` and
`$env:ANTHROPIC_API_KEY="..."`.

## Notes
- Claude API usage may incur charges and has rate limits. Set spending limits/alerts
  in the provider dashboard and monitor usage.
- Public bots can be abused. Add stronger per-user quotas, moderation, and admin
  controls before large-scale launch.
- In-memory chat history resets when the process restarts.
- The bot uses Telegram long polling; use one instance only.
