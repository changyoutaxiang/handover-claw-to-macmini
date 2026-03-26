# 龙虾帝国 VPS → Mac Mini 迁移总指南

> **执行者**：Mac Mini 上的龙虾母亲分身
> **目标**：将 VPS 云端四虾（自动虾🤖 / 养生虾🌿 / 情报虾🔍 / 编程虾💻）完整迁移到本机
> **前提**：Mac Mini 上 OpenClaw 已运行，Codex OAuth 已认证成功

---

## 本包含什么

| 文件 | 内容 |
|------|------|
| `01-auto.md` | 自动虾🤖 完整迁移包 |
| `02-health.md` | 养生虾🌿 完整迁移包（含健康档案） |
| `03-intel.md` | 情报虾🔍 完整迁移包（含 Cron 任务） |
| `04-code.md` | 编程虾💻 完整迁移包 |
| `05-openclaw-patch.md` | openclaw.json 需要添加的完整配置块 |

---

## 执行顺序

### Step 1：创建 workspace 文件（四虾并行）

从 01~04 文档中，在本机创建以下目录和文件：

```
~/.openclaw/workspace/auto/
~/.openclaw/workspace/health/
~/.openclaw/workspace/intel/
~/.openclaw/workspace/code/
```

每只虾的核心文件：`SOUL.md` / `HEARTBEAT.md` / `IDENTITY.md` / `USER.md` / `TOOLS.md` / `AGENTS.md`
特殊文件见各自文档说明。

### Step 2：修改 openclaw.json

按照 `05-openclaw-patch.md` 的指导，将对应配置块合并到 `~/.openclaw/openclaw.json`。
**不要整体替换**，是在现有配置基础上**追加/合并**。

涉及的 section：
- `auth.profiles` — 追加 2 条
- `models.providers` — 追加 3 个 provider
- `agents.list` — 追加 4 个 agent
- `tools.agentToAgent.allow` — 追加 4 个 id
- `bindings` — 追加 8 条
- `channels.slack.channels` — 追加 4 条
- `channels.slack.accounts` — 追加 4 条
- `plugins.allow` — 追加 2 个（如不存在）
- `plugins.entries` — 追加 2 个 entry
- `plugins.entries.memory-lancedb-pro.config.scopes` — 追加 5 个 scope 定义 + 4 条 agentAccess

### Step 3：重启 OpenClaw

```bash
openclaw restart
# 或者直接在 Gateway UI 重启
```

### Step 4：重建情报虾的 Cron 任务

情报虾有 4 个定时任务，在 OpenClaw 重启后通过 Slack 指令或 Gateway API 重建。
具体任务定义在 `03-intel.md` 的 Cron 部分。

### Step 5：为自动虾安装 agent-reach skill

自动虾使用了 agent-reach 技能包（网络搜索/信息采集）。
参考 `01-auto.md` 的 Skills 部分按需安装。

### Step 6：更新 shared workspace

更新以下文件以反映新的统一架构（不再有 VPS/本地之分）：

`~/.openclaw/workspace/shared/CONTEXT.md` — 参见本文档末尾的更新版本。

---

## 验证 Checklist

迁移完成后逐一确认：

- [ ] 四只虾在 Gateway UI 中出现（auto / health / intel / code）
- [ ] 在每只虾的 Slack 频道发送消息，收到回复
- [ ] 情报虾的 4 个 Cron 任务出现在 Gateway Cron 列表中
- [ ] 自动虾可以正常接收 `/log` 消息并写入 mobile-captures/
- [ ] 养生虾 MEMORY.md 数据完整

---

## shared/CONTEXT.md 更新版（迁移后替换）

```markdown
# CONTEXT.md — 公共上下文

## 系统架构（迁移后版本）

龙虾帝国已统一在 Mac Mini 上运行，共九虾：

**本地五虾**（原有）：效率虾🦞 / 架构虾🧬 / 外包虾⚙️ / 管理虾🧠 / 战役虾⚔️
**云端四虾**（迁移自 VPS）：自动虾🤖 / 养生虾🌿 / 情报虾🔍 / 编程虾💻

VPS 已退订。所有虾在同一台机器上运行，通过 Slack 频道协调。

## 当前状态

- 迁移完成日期：2026-03-XX
- 模型级联：Codex gpt-5.4 → MiniMax M2.7 → OpenRouter
- 情报虾特殊：Kimi K2.5 → Claude → Codex
```
