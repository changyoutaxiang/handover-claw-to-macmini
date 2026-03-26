# openclaw.json 补丁指南

> **执行者**：Mac Mini 龙虾母亲分身
> **操作**：在 `~/.openclaw/openclaw.json` 中**追加/合并**以下内容
> **原则**：不替换现有内容，只追加新的 key 或 array 元素

---

## 1. auth.profiles — 追加 2 条

在 `auth.profiles` 对象中追加：

```json
"openai:minimax": {
  "provider": "openai",
  "mode": "api_key"
},
"minimax-portal:default": {
  "provider": "minimax-portal",
  "mode": "oauth"
}
```

---

## 2. models.providers — 追加 3 个 provider

在 `models.providers` 对象中追加：

```json
"moonshot": {
  "baseUrl": "https://api.moonshot.cn/v1",
  "api": "openai-completions",
  "models": [
    {
      "id": "kimi-k2.5",
      "name": "Kimi K2.5",
      "reasoning": false,
      "input": ["text", "image"],
      "cost": { "input": 0, "output": 0, "cacheRead": 0, "cacheWrite": 0 },
      "contextWindow": 256000,
      "maxTokens": 8192
    }
  ]
},
"minimax": {
  "baseUrl": "https://api.minimax.io/anthropic",
  "apiKey": "sk-cp-YDYHinOAJh4YYe02pIxjR_oZbY566XHDBCq5tBxXNT0Pq2fZ2PKGK_Z99KTuCJZTfmj0i_t1n1VdcVEJXhwx4Dq8OUvRb7Hd40mVdExc0F_6owdRzKt42O4",
  "api": "anthropic-messages",
  "authHeader": true,
  "models": [
    {
      "id": "MiniMax-M2.7",
      "name": "MiniMax M2.5",
      "reasoning": true,
      "input": ["text"],
      "cost": { "input": 0.3, "output": 1.2, "cacheRead": 0.03, "cacheWrite": 0.12 },
      "contextWindow": 200000,
      "maxTokens": 8192
    }
  ]
},
"minimax-portal": {
  "baseUrl": "https://api.minimax.io/anthropic",
  "apiKey": "minimax-oauth",
  "api": "anthropic-messages",
  "models": [
    {
      "id": "MiniMax-M2.7",
      "name": "MiniMax M2.5",
      "reasoning": true,
      "input": ["text"],
      "cost": { "input": 0, "output": 0, "cacheRead": 0, "cacheWrite": 0 },
      "contextWindow": 200000,
      "maxTokens": 8192
    }
  ]
}
```

---

## 3. agents.list — 追加 4 个 agent

在 `agents.list` 数组中追加：

```json
{
  "id": "auto",
  "name": "自动虾",
  "workspace": "~/.openclaw/workspace/auto",
  "model": {
    "primary": "minimax/MiniMax-M2.7",
    "fallbacks": [
      "openai-codex/gpt-5.4",
      "openrouter/google/gemini-3.1-flash-lite-preview"
    ]
  },
  "heartbeat": { "every": "0m" },
  "identity": { "name": "自动虾", "emoji": "🤖" }
},
{
  "id": "health",
  "name": "养生虾",
  "workspace": "~/.openclaw/workspace/health",
  "model": {
    "primary": "minimax/MiniMax-M2.7",
    "fallbacks": [
      "openai-codex/gpt-5.4",
      "openrouter/google/gemini-3.1-flash-lite-preview"
    ]
  },
  "heartbeat": { "every": "0m" },
  "identity": { "name": "养生虾", "emoji": "🌿" }
},
{
  "id": "intel",
  "name": "情报虾",
  "workspace": "~/.openclaw/workspace/intel",
  "model": {
    "primary": "minimax/MiniMax-M2.7",
    "fallbacks": [
      "openai-codex/gpt-5.4",
      "openrouter/google/gemini-3.1-flash-lite-preview"
    ]
  },
  "heartbeat": { "every": "0m" },
  "identity": { "name": "情报虾", "emoji": "🔍" }
},
{
  "id": "code",
  "name": "编程虾",
  "workspace": "~/.openclaw/workspace/code",
  "model": {
    "primary": "minimax/MiniMax-M2.7",
    "fallbacks": [
      "openai-codex/gpt-5.4",
      "openrouter/google/gemini-3.1-flash-lite-preview"
    ]
  },
  "heartbeat": { "every": "0m" },
  "identity": { "name": "编程虾", "emoji": "💻" }
}
```

---

## 4. tools.agentToAgent.allow — 追加 4 个

在 `tools.agentToAgent.allow` 数组中追加（如不存在则新建）：

```json
"auto", "health", "intel", "code"
```

---

## 5. bindings — 追加 8 条

在 `bindings` 数组中追加：

```json
{ "agentId": "auto", "match": { "channel": "slack", "accountId": "auto", "peer": { "kind": "channel", "id": "C0ALJRU4BQ8" } } },
{ "agentId": "health", "match": { "channel": "slack", "accountId": "health", "peer": { "kind": "channel", "id": "C0AH3VCRWCR" } } },
{ "agentId": "intel", "match": { "channel": "slack", "accountId": "intel", "peer": { "kind": "channel", "id": "C0AJU7H2KQR" } } },
{ "agentId": "code", "match": { "channel": "slack", "accountId": "code", "peer": { "kind": "channel", "id": "C0AKS11FCT0" } } },
{ "agentId": "auto", "match": { "channel": "slack", "peer": { "kind": "channel", "id": "C0ALJRU4BQ8" } } },
{ "agentId": "health", "match": { "channel": "slack", "peer": { "kind": "channel", "id": "C0AH3VCRWCR" } } },
{ "agentId": "intel", "match": { "channel": "slack", "peer": { "kind": "channel", "id": "C0AJU7H2KQR" } } },
{ "agentId": "code", "match": { "channel": "slack", "peer": { "kind": "channel", "id": "C0AKS11FCT0" } } }
```

---

## 6. channels.slack.channels — 追加 4 条

在 `channels.slack.channels` 对象中追加：

```json
"C0ALJRU4BQ8": { "requireMention": false },
"C0AH3VCRWCR": { "requireMention": false },
"C0AJU7H2KQR": { "requireMention": false },
"C0AKS11FCT0": { "requireMention": false }
```

---

## 7. channels.slack.accounts — 追加 4 条

在 `channels.slack.accounts` 对象中追加：

```json
"auto": {
  "name": "auto-claw",
  "enabled": true,
  "botToken": "<BOT_TOKEN — 从 MacBook openclaw.json 同名账号复制>",
  "appToken": "<APP_TOKEN — 从 MacBook openclaw.json 同名账号复制>",
  "userTokenReadOnly": true,
  "groupPolicy": "allowlist",
  "streaming": "off",
  "nativeStreaming": false,
  "dmPolicy": "disabled",
  "allowFrom": ["C0ALJRU4BQ8", "U076SA32UHF"]
},
"health": {
  "name": "health-claw",
  "enabled": true,
  "botToken": "<BOT_TOKEN — 从 MacBook openclaw.json 同名账号复制>",
  "appToken": "<APP_TOKEN — 从 MacBook openclaw.json 同名账号复制>",
  "userTokenReadOnly": true,
  "groupPolicy": "allowlist",
  "streaming": "off",
  "nativeStreaming": false,
  "dmPolicy": "disabled",
  "allowFrom": ["C0AH3VCRWCR", "U076SA32UHF"]
},
"intel": {
  "name": "intel-claw",
  "enabled": true,
  "botToken": "<BOT_TOKEN — 从 MacBook openclaw.json 同名账号复制>",
  "appToken": "<APP_TOKEN — 从 MacBook openclaw.json 同名账号复制>",
  "userTokenReadOnly": true,
  "groupPolicy": "allowlist",
  "streaming": "off",
  "nativeStreaming": false,
  "dmPolicy": "disabled",
  "allowFrom": ["C0AJU7H2KQR", "U076SA32UHF"]
},
"code": {
  "name": "code-claw",
  "enabled": true,
  "botToken": "<BOT_TOKEN — 从 MacBook openclaw.json 同名账号复制>",
  "appToken": "<APP_TOKEN — 从 MacBook openclaw.json 同名账号复制>",
  "userTokenReadOnly": true,
  "groupPolicy": "allowlist",
  "streaming": "off",
  "nativeStreaming": false,
  "dmPolicy": "disabled",
  "allowFrom": ["C0AKS11FCT0", "U076SA32UHF"]
}
```

---

## 8. plugins — 追加

### plugins.allow 追加（如不存在）

```json
"minimax-portal-auth",
"minimax"
```

### plugins.entries 追加

```json
"minimax-portal-auth": {
  "enabled": true
},
"minimax": {
  "enabled": true
}
```

---

## 9. memory-lancedb-pro 配置 — 追加 scopes

在 `plugins.entries.memory-lancedb-pro.config.scopes` 中追加：

### scopes.definitions 追加

```json
"mac-global": {
  "description": "九虾共享知识池（统一后）"
},
"agent:auto": {
  "description": "自动虾私有记忆"
},
"agent:health": {
  "description": "养生虾私有记忆（健康数据，最高隔离）"
},
"agent:intel": {
  "description": "情报虾私有记忆"
},
"agent:code": {
  "description": "编程虾私有记忆"
}
```

> 注：原 VPS 用 `cloud-global`，Mac Mini 可以继续用此名字，或改为 `mac-global`。
> 如果 Mac Mini 已有 `global` scope，可以将 auto/intel/code 都访问 `global` 而不是新建 `mac-global`。
> **养生虾只能访问 `agent:health`，不能访问任何共享 scope。**

### scopes.agentAccess 追加

```json
"auto": ["mac-global", "agent:auto"],
"health": ["agent:health"],
"intel": ["mac-global", "agent:intel"],
"code": ["mac-global", "agent:code"]
```

---

## 10. memory-lancedb-pro — Jina API Key

如果 Mac Mini 上的 lancedb-pro 还没有配置 Jina embedding，追加以下配置：

```json
"embedding": {
  "apiKey": "jina_8d4459b826ba44ddadf3f91358f695d8BMt7XDFaPReDYZDufQdQnNp5OZiC",
  "model": "jina-embeddings-v5-text-small",
  "baseURL": "https://api.jina.ai/v1",
  "dimensions": 1024,
  "taskQuery": "retrieval.query",
  "taskPassage": "retrieval.passage",
  "normalized": true
},
"retrieval": {
  "mode": "hybrid",
  "vectorWeight": 0.7,
  "bm25Weight": 0.3,
  "minScore": 0.3,
  "rerank": "cross-encoder",
  "rerankApiKey": "jina_8d4459b826ba44ddadf3f91358f695d8BMt7XDFaPReDYZDufQdQnNp5OZiC",
  "rerankModel": "jina-reranker-v3",
  "filterNoise": true,
  "hardMinScore": 0.35,
  "recencyHalfLifeDays": 14,
  "recencyWeight": 0.1,
  "timeDecayHalfLifeDays": 60
}
```

---

## ⚠️ 注意事项

1. **不要整体替换** openclaw.json，只追加
2. **先备份**：`cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.bak`
3. **JSON 合法性**：修改后用 `node -e "JSON.parse(require('fs').readFileSync('~/.openclaw/openclaw.json','utf8'))"` 验证
4. **workspace 路径**：Mac Mini 上路径从 `/root/.openclaw/` 变为 `/Users/<你的用户名>/.openclaw/`，OpenClaw 会自动解析 `~`
5. **MiniMax OAuth**：minimax-portal 需要单独 OAuth 认证，参考 OpenClaw 文档
