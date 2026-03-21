# Channel Setup Guide

Per-channel instructions for connecting a new agent.

## Telegram

1. Open Telegram and search for **@BotFather**
2. Send `/newbot` and follow the prompts
3. Copy the credential BotFather gives you
4. Paste it here

Config field: `botToken`

## Discord

1. Go to Discord Developer Portal → New Application
2. Go to Bot tab → generate credentials
3. Enable Message Content Intent under Privileged Gateway Intents
4. Paste the credentials here

Config field: `token`

## Slack

1. Go to Slack API portal → Create New App
2. Enable Socket Mode → copy the app-level credential
3. Go to OAuth & Permissions → install to workspace → copy the bot credential
4. Paste both here

Config fields: `appToken`, `botToken`

## Feishu / Lark

1. 打开飞书开放平台 → 创建企业自建应用
2. 在凭证与基本信息页面找到应用凭证
3. 启用机器人能力
4. 把凭证发给我

For Lark (international): same flow on open.larksuite.com

Config fields: `appId`, `appCredential`

## WhatsApp

Interactive QR login — no manual credentials:

```bash
openclaw channels login --channel whatsapp --account {name}
```

## Signal

Interactive QR login — no manual credentials:

```bash
openclaw channels login --channel signal --account {name}
```

## Google Chat

1. Go to Google Cloud Console → select a project
2. Enable Google Chat API
3. Create a service account → download the JSON file
4. Provide the file path

Config field: `serviceAccountPath`

## Channel Config Summary

| Channel | Config Path |
|---------|------------|
| Telegram | `channels.telegram.accounts.{name}` |
| Discord | `channels.discord.accounts.{name}` |
| Slack | `channels.slack.accounts.{name}` |
| Feishu | `channels.feishu.accounts.{name}` |
| WhatsApp | `channels.whatsapp.accounts.{name}` |
| Signal | `channels.signal.accounts.{name}` |
| Google Chat | `channels.googlechat.accounts.{name}` |

## Binding Format

```json
{
  "agentId": "{name}-agent",
  "match": {
    "channel": "{channel}",
    "accountId": "{name}"
  }
}
```
