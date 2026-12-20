---
title: MCP 工具
description: 将 Memex 用作 AI 编程助手的 MCP 服务器
navigation:
  order: 5
---

Memex 实现了 [Model Context Protocol](https://modelcontextprotocol.io/) (MCP)，允许 AI 编程助手搜索你的对话历史。

## 设置

查看 [快速开始](/docs/memex#full-recommended) 了解 MCP 配置命令。

验证 MCP 是否工作：

```bash
curl -X POST http://localhost:10013/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

---

## 工具

### search_history

搜索对话历史。始终搜索原始消息。

| 参数 | 类型 | 必需 | 描述 |
|-----------|------|----------|-------------|
| `query` | string | 是 | 搜索关键词 |
| `order` | string | 否 | `relevance`（默认）或 `time`（见下文）|
| `hits_per_session` | number | 否 | 本机按相关度搜索时，每个会话展示几条最匹配的消息（默认：3，最大：20）|
| `user_speaking` | boolean | 否 | `true`：只要用户在说话的消息——输入的提示、带参数的斜杠命令、`!` shell 输入。不含工具结果、注入的上下文、技能展开、通知和摘要 |
| `source` | string | 否 | `local`（默认）、`peers`、`remote`、`all`（见下文）|
| `cwd` | string \| string[] | 否 | 筛选到特定项目。支持精确路径、前缀或 glob 模式（例如 `*/ETerm*`）|
| `exclude_cwd` | string \| string[] | 否 | 排除特定项目。支持精确路径、前缀或 glob 模式（例如 `*memex*`）|
| `sessionId` | string \| string[] | 否 | 筛选到特定会话，支持前缀匹配 |
| `time` | string | 否 | 时间快捷方式：`3h`、`1d`、`3d`、`1w`、`1m` |
| `from` | string | 否 | 开始，本地时间：`YYYY-MM-DD` 或 `YYYY-MM-DD HH:MM`（与 `time` 互斥）|
| `to` | string | 否 | 结束，本地时间：`YYYY-MM-DD` 或 `YYYY-MM-DD HH:MM`（与 `time` 互斥）|
| `limit` | number | 否 | 最大结果数（默认：5）|
| `peer` | string | 否 | 仅 `source=remote`：只看这个人的会话 |
| `before` | number | 否 | 仅 `source=remote`：下一页，传上一页的 `nextBefore` |

**排序：**

| 排序 | 每条结果 | 排名方式 |
|-------|----------|----------|
| `relevance` | 一个会话：`{ session, sessionMatches, hits }` | 按会话里最好的那条命中排，一个会话命中再多也不会挤掉别的会话 |
| `time` | 一个会话的最新一条命中：`{ session, role, snippet, at, sessionMatches, time }` | 最新的在前。每个空格分隔的词都要原样出现；memex 自己的工具调用会被跳过。仅本机来源 |

按相关度时，`sessionMatches` 是这个会话里含搜索词的消息条数（只靠语义找到的会话为 0），`hits` 是它最匹配的几条消息，每条带 `role`、`snippet`、`at`、`time`。`hasMore` 表示返回的会话之外是否还有匹配的会话。

**来源：**

| 来源 | 搜索范围 |
|--------|----------|
| `local` | 本机历史（默认；不认识的值也搜这里）|
| `peers` | 本地 `peers.db` 里别人的会话（用 `memex pull` 拉取）。每条结果是一条消息 |
| `remote` | 同步服务器：本账号可读的别人的会话，最新的在前，每条结果是一条消息，用 `before` 翻页 |
| `all` | 只搜本机，响应里附带提示 |

`hits_per_session` 只在本机按相关度时起作用；其他情况下会被忽略，响应里附带提示。

**项目筛选示例：**

```json
// 单个项目（精确匹配或前缀）
{ "cwd": "/Users/me/projects/myapp" }

// 多个项目
{ "cwd": ["/Users/me/projects/app1", "/Users/me/projects/app2"] }

// Glob 模式
{ "cwd": "*/ETerm*" }

// 排除项目
{ "exclude_cwd": "*memex*" }

// 组合：包含一些，排除其他
{ "cwd": "*/vimo/*", "exclude_cwd": ["*test*", "*archive*"] }
```

### get_session

获取会话消息。三种模式：

| 模式 | 参数 | 返回 |
|------|------|------|
| 单条消息 | `at` | 一条消息，完整内容 |
| 围绕位置 | `around` + `context` | 该位置前后的消息（内容可能被截断）|
| 分页 | `limit` + `offset` + `order` | 一页消息（`limit > 5` 时内容被截断）|

| 参数 | 类型 | 必需 | 描述 |
|-----------|------|----------|-------------|
| `sessionId` | string | 是 | 会话 ID（完整或前缀）|
| `at` | number | 否 | 来自 `search_history` 命中的 `at` |
| `around` | number | 否 | 来自 `search_history` 命中的 `at` |
| `context` | number | 否 | `around` 前后的消息数（默认：5，最大：20）|
| `limit` | number | 否 | 返回的消息数（默认：10）|
| `offset` | number | 否 | 跳过 N 条消息（`asc` 从开头跳，`desc` 从末尾跳）|
| `order` | string | 否 | `asc`（从开始，默认）或 `desc`（从结束）|
| `view` | string | 否 | `default` 或 `text`（见下文）|
| `from` | string | 否 | 只要这个本地时间及之后的消息：`YYYY-MM-DD` 或 `YYYY-MM-DD HH:MM` |
| `to` | string | 否 | 只要这个本地时间及之前的消息 |
| `time` | string | 否 | `from` 的快捷方式：从 `3h`、`1d`、`3d`、`1w`、`1m` 前到现在（与 `from`/`to` 互斥）|
| `source` | string | 否 | `local`（默认）、`peers`（`search_history` 用 `source=peers` 找到的会话）或 `remote`（同步服务器）|

设置了 `at` 或 `around` 时，`from`、`to`、`time`、`limit`、`offset`、`order` 被忽略。每条消息都带本地时间。

**`view=text`** 以最低成本通读整个会话：有正文的消息完整给出，连续的工具调用和结果折叠成一个占位（工具名和次数、报错数、下钻用的 `at`），按字数而不是 `limit` 分页。用 `pagination.next_offset` 一直翻到 `has_more` 为 false。可与分页和 `around` 一起用，所有来源都支持。

加上 `from` / `to` 只翻时间窗口内的消息——例如 `to` + `order=desc` 看会话在那一刻进行到哪里。

`source=remote` 时位置是字符串：传远程搜索命中的 `at`。

### get_recent_sessions

获取最近的会话。每条结果有 `ref`（会话 ID）、`project`、`messages`（条数）、`time`（本地时间）。

| 参数 | 类型 | 必需 | 描述 |
|-----------|------|----------|-------------|
| `cwd` | string \| string[] | 否 | 筛选到特定项目。支持精确路径、前缀或 glob 模式 |
| `exclude_cwd` | string \| string[] | 否 | 排除特定项目。支持精确路径、前缀或 glob 模式 |
| `limit` | number | 否 | 最大结果数（默认：5；带时间窗口时为 20 个顶层会话）|
| `from` | string | 否 | 窗口开始，本地时间：`YYYY-MM-DD` 或 `YYYY-MM-DD HH:MM` |
| `to` | string | 否 | 窗口结束。需要 `from`；不给表示到现在 |
| `time` | string | 否 | 从 `3h`、`1d`、`3d`、`1w`、`1m` 前到现在的窗口（与 `from`/`to` 互斥）|

带时间窗口时，它回答「这段时间里哪些会话有消息」：每个会话带上它在窗口内的那一段（窗口内的条数、第一条和最后一条的时间、窗口内最后一条消息、窗口之后的条数），子代理折叠在父会话下，`total` / `has_more` 表示列表是否被 `limit` 截断。用 `get_session` 加同样的 `from` / `to` 打开那一刻的会话。

项目筛选示例见 [search_history](#search_history)。

### list_projects

列出所有项目：名称、路径、会话数、时间。无参数。

### extract_knowledge

从会话中提取 L4 知识节点。需要在配置中设置 `knowledge.enabled=true`，并使用较强的对话模型。

| 参数 | 类型 | 必需 | 描述 |
|-----------|------|----------|-------------|
| `project` | string | 否 | 项目路径或 glob 模式（例如 `*ETerm*`）|
| `limit` | number | 否 | 最多处理的会话数（默认：10）|
| `dry_run` | boolean | 否 | 仅预览，不写数据库 |
| `desc` | string | 否 | 给 LLM 提示用的项目描述 |

---

## 典型工作流

```
1. search_history "anything you want" → 找到相关会话
2. get_session sessionId=xxx around=42 → 获取命中周围的上下文
```

搜索命中的 `at` 字段可以直接传给 `get_session` 的 `around` 或 `at` 参数。

---

## 使用

在你的 AI CLI 中：

```
use memex find "你想搜什么搜什么"
```

AI 将调用 `search_history` 并返回相关对话。
