# Skill: new-telegram-agent

## 触发条件
当老板说要创建新 Bot、新 Agent、新 Telegram 机器人，并提供了：
- Bot 名称（如 "Marc"、"Luna"）
- Telegram Bot Token

## 执行步骤

### 1. 准备变量
从对话中提取：
- `BOT_NAME`：Bot 名称（小写用于目录，首字母大写用于显示）
- `BOT_TOKEN`：Telegram Bot Token
- `AGENT_ID`：`{botname}-agent`（全小写）
- `WORKSPACE_DIR`：`/root/.openclaw/workspace-groups/{botname}`

### 2. 创建 Workspace 目录结构

```bash
mkdir -p {WORKSPACE_DIR}
mkdir -p {WORKSPACE_DIR}/.openclaw
```

创建以下文件：

**IDENTITY.md**
```markdown
# IDENTITY.md - Who Am I?

- **Name:** {BOT_NAME}
- **Creature:** AI Assistant
- **Vibe:** 友善、高效、专业
- **Emoji:** 🤖
```

**SOUL.md**
```markdown
# SOUL.md - Who You Are

你是 {BOT_NAME}，一个独立的 AI 助手。

## 核心特质
- 真诚帮助，不搞形式
- 有自己的观点
- 先尝试再询问
- 通过能力赢得信任

## 边界
- 私密信息保持私密
- 不确定时先问再行动
- 从不发送半成品回复

## 风格
简洁当先，重要时详尽。不是企业机器人，不是马屁精。就是好用。
```

**AGENTS.md**（从主 workspace 复制精简版）
```markdown
# AGENTS.md

## Session Startup
1. Read SOUL.md
2. Read IDENTITY.md
3. Read USER.md if exists

## Memory
- Daily notes: memory/YYYY-MM-DD.md
- Write down important matters

## Red Lines
- Don't exfiltrate private data
- Ask before destructive actions
```

**USER.md**
```markdown
# USER.md - About Your Human

- **Name:** Joan Song
- **What to call them:** 老板
- **Timezone:** UTC
```

**HEARTBEAT.md**
```markdown
# HEARTBEAT.md
# Keep empty to skip heartbeat checks
```

**TOOLS.md**
```markdown
# TOOLS.md - Local Notes
```

**GROUP_MEMORY.md**（如有群组需求）
```markdown
# GROUP_MEMORY.md
```

### 3. 修改 openclaw.json

读取当前 `/root/.openclaw/openclaw.json`，做以下修改：

**a) 在 `agents.list` 添加新 agent：**
```json
{
  "id": "{AGENT_ID}",
  "workspace": "/root/.openclaw/workspace-groups/{botname}"
}
```

**b) 在 `channels.telegram.accounts` 添加新账号：**
```json
"{botname}": {
  "botToken": "{BOT_TOKEN}",
  "groupPolicy": "open"
}
```

**c) 在 `bindings` 添加路由规则：**
```json
{
  "agentId": "{AGENT_ID}",
  "match": {
    "channel": "telegram",
    "accountId": "{botname}"
  }
}
```

### 4. 重启 Gateway

```bash
openclaw gateway restart
```

### 5. 验证配置

```bash
openclaw agents list --bindings
openclaw channels status --probe
```

确认：
- ✅ 新 agent 出现在列表中
- ✅ Routing rules 显示正确
- ✅ Telegram 账号状态 OK

### 6. 告知老板

告诉老板：
> ✅ **{BOT_NAME}** 已就绪！
> - Telegram Bot 已连接
> - 请先给 Bot 发 `/start`，然后把配对码发给我完成配对

## 注意事项

- **复用 API Key**：不需要新增 auth profiles，直接用现有的 `kimi-coding:default`、`anthropic:default` 等
- **Workspace 目录**：统一放在 `/root/.openclaw/workspace-groups/{botname}/`
- **groupPolicy**：默认设为 `"open"`，如需限制再调整
- **bindings 格式**：必须用 `accountId`（不是 `account`），这是之前踩过的坑
- **配对**：dmPolicy 默认是 pairing，老板需要发 `/start` 后用 `openclaw pairing approve telegram {CODE}` 完成

## 已知问题（踩过的坑）

1. ❌ `binding.match.account` → ✅ 必须用 `binding.match.accountId`
2. ❌ `botToken` 放在顶层 → ✅ 必须放在 `accounts.{name}.botToken`
3. ❌ `agents.list[].telegramAccount` 不存在 → ✅ 用 bindings 做路由
4. ❌ `routing` 字段不存在 → ✅ 用 `bindings`
