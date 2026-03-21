# New Agent

> **⚡ One-line install:**
> ```bash
> clawhub install new-agent
> ```

Create a new OpenClaw agent and connect it to any messaging channel — with an interactive guided workflow.

## Supported Channels

| Channel | How to Connect |
|---------|---------------|
| **Telegram** | Create a bot via @BotFather |
| **Discord** | Create an app in Developer Portal |
| **Slack** | Create an app with Socket Mode |
| **Feishu / Lark** | Create an app in the Open Platform |
| **WhatsApp** | QR code scan |
| **Signal** | QR code scan |
| **Google Chat** | Service account setup |

## How It Works

Just tell your agent:
> "Create a new agent" / "Add a bot"

The skill guides you step by step:

1. 🤖 **Pick a name & channel** — Choose from 7 supported platforms
2. 🔑 **Get credentials** — Platform-specific instructions
3. 📁 **Workspace created** — Identity, personality, and memory files auto-generated
4. ⚙️ **Registered & configured** — Gateway config updated automatically
5. ✅ **Verify & go live** — Restart, pair, done!

No extra model credentials needed — all agents share your existing setup.

## Manual Setup

You can also use the helper script directly:

```bash
./scripts/setup-agent.sh luna telegram
```

## Tags

`new-agent` · `create-agent` · `multi-agent` · `add-agent` · `bot-setup`

## License

MIT-0
