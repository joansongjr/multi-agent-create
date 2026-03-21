---
name: new-agent
description: Create new OpenClaw agents and connect them to messaging channels (Telegram, Discord, Slack, Feishu, WhatsApp, Signal, Google Chat). Guided interactive workflow with workspace scaffolding and channel configuration.
tags:
  - new-agent
  - create-agent
  - multi-agent
  - add-agent
  - bot-setup
---

# New Agent

> **⚡ One-line install:**
> ```bash
> clawhub install new-agent
> ```

Add a new AI agent to your OpenClaw gateway and connect it to any messaging channel.

---

## Interactive Workflow

When the user triggers this skill (e.g. "create a new agent", "add a bot"), follow this guided flow:

### Step 1: Ask for Agent Name & Channel

Prompt the user:

> 🤖 Let's create a new agent! First, tell me:
>
> 1. **Agent name** — What should this agent be called? (e.g. Luna, Marketing Bot)
> 2. **Which channel** do you want to connect it to?
>
> Supported channels:
> | # | Channel | Description |
> |---|---------|-------------|
> | 1 | Telegram | Telegram Bot |
> | 2 | Discord | Discord Bot |
> | 3 | Slack | Slack App |
> | 4 | Feishu / Lark | 飞书 / Lark Bot |
> | 5 | WhatsApp | WhatsApp (QR scan) |
> | 6 | Signal | Signal (QR scan) |
> | 7 | Google Chat | Google Workspace Bot |
>
> Reply with the agent name and channel number (or name), e.g. "Luna, Telegram"

Wait for the user's reply before proceeding.

### Step 2: Guide Credential Setup

Based on the user's chosen channel, **read** `references/channel-setup.md` and provide the corresponding credential instructions.

Wait for the user to provide credentials before proceeding.

### Step 3: Create Workspace

Run the helper script or create manually:

```bash
./scripts/setup-agent.sh {name} {channel}
```

This creates a workspace at `workspace-groups/{name}/` with standard files:
- `IDENTITY.md` — Name, role, emoji
- `SOUL.md` — Personality and behavior
- `AGENTS.md` — Startup instructions
- `USER.md` — Owner info
- `HEARTBEAT.md`, `TOOLS.md`

### Step 4: Register Agent

```bash
openclaw agents add {name}-agent
```

### Step 5: Configure Channel

Read `references/channel-setup.md` for the binding format and channel-specific config fields. Add the account entry and binding to the gateway config.

### Step 6: Verify & Restart

```bash
openclaw gateway restart
openclaw agents list --bindings
openclaw channels status --probe
```

### Step 7: Pairing

For DM-based channels, the owner sends the first message to the bot, then approves:

```bash
openclaw pairing approve {channel} {CODE}
```

Report completion:
> ✅ Agent **{name}** is live on **{channel}**!
>
> - Workspace: `~/.openclaw/workspace-groups/{name}/`
> - All agents share your existing model credentials — no extra setup needed
> - Add more channels anytime by running this skill again

---

## Notes

- All agents share existing model credentials — no extra setup needed
- One channel is enough to bring an agent online
- Add more channels later by repeating the workflow
