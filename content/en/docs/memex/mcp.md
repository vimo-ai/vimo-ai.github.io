---
title: MCP Tools
description: Using Memex as an MCP server for AI coding assistants
navigation:
  order: 5
---

Memex implements the [Model Context Protocol](https://modelcontextprotocol.io/) (MCP), allowing AI coding assistants to search your conversation history.

## Setup

See [Quick Start](/docs/memex#full-recommended) for MCP configuration commands.

Verify MCP is working:

```bash
curl -X POST http://localhost:10013/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

---

## Tools

### search_history

Search conversation history. It always searches the original messages.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | Yes | Search keywords |
| `order` | string | No | `relevance` (default) or `time` (see below) |
| `hits_per_session` | number | No | Relevance order on this machine: how many of each session's best-matching messages to show (default: 3, max: 20) |
| `user_speaking` | boolean | No | `true`: only messages where the user is speaking — typed prompts, slash commands with arguments, `!` shell input. Leaves out tool results, injected context, skill expansions, notifications and summaries |
| `source` | string | No | `local` (default), `peers`, `remote`, `all` (see below) |
| `cwd` | string \| string[] | No | Filter to specific project(s). Supports exact path, prefix, or glob patterns (e.g. `*/ETerm*`) |
| `exclude_cwd` | string \| string[] | No | Exclude specific project(s). Supports exact path, prefix, or glob patterns (e.g. `*memex*`) |
| `sessionId` | string \| string[] | No | Filter to specific session(s); prefixes match |
| `time` | string | No | Time shortcut: `3h`, `1d`, `3d`, `1w`, `1m` |
| `from` | string | No | Start, local time: `YYYY-MM-DD` or `YYYY-MM-DD HH:MM` (mutually exclusive with `time`) |
| `to` | string | No | End, local time: `YYYY-MM-DD` or `YYYY-MM-DD HH:MM` (mutually exclusive with `time`) |
| `limit` | number | No | Max results (default: 5) |
| `peer` | string | No | `source=remote` only: only this person's sessions |
| `before` | number | No | `source=remote` only: next page, pass `nextBefore` from the previous page |

**Order:**

| Order | Each result is | Ranking |
|-------|----------------|---------|
| `relevance` | One session: `{ session, sessionMatches, hits }` | Sessions ranked by their single best hit, so one session with many hits does not push the others out |
| `time` | One session's newest hit: `{ session, role, snippet, at, sessionMatches, time }` | Newest first. Every whitespace-separated word must appear as written; memex's own tool calls are skipped. Local source only |

In a relevance result, `sessionMatches` is how many of the session's messages contain the search words (0 for a session found only by meaning), and `hits` are its best-matching messages, each with `role`, `snippet`, `at` and `time`. `hasMore` says whether more matching sessions exist beyond the ones returned.

**Sources:**

| Source | Searches |
|--------|----------|
| `local` | This machine's history (default; an unknown value also searches here) |
| `peers` | Other people's sessions in the local `peers.db`, pulled with `memex pull`. Each result is one message |
| `remote` | The sync server: other people's sessions this account may read, newest first, one result per message, paged with `before` |
| `all` | This machine only, with a notice |

`hits_per_session` only applies to relevance order on this machine; elsewhere it is ignored and the response carries a notice.

**Project filtering examples:**

```json
// Single project (exact match or prefix)
{ "cwd": "/Users/me/projects/myapp" }

// Multiple projects
{ "cwd": ["/Users/me/projects/app1", "/Users/me/projects/app2"] }

// Glob pattern
{ "cwd": "*/ETerm*" }

// Exclude projects
{ "exclude_cwd": "*memex*" }

// Combined: include some, exclude others
{ "cwd": "*/vimo/*", "exclude_cwd": ["*test*", "*archive*"] }
```

### get_session

Get session messages. Three modes:

| Mode | Parameters | Returns |
|------|------------|---------|
| Single message | `at` | One message, full content |
| Around a position | `around` + `context` | Messages before/after the position (content may be truncated) |
| Pagination | `limit` + `offset` + `order` | A page of messages (content truncated when `limit > 5`) |

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `sessionId` | string | Yes | Session ID (full or prefix) |
| `at` | number | No | Position from a `search_history` hit's `at` |
| `around` | number | No | Position from a `search_history` hit's `at` |
| `context` | number | No | Messages before/after `around` (default: 5, max: 20) |
| `limit` | number | No | Messages to return (default: 10) |
| `offset` | number | No | Skip N messages (from the start for `asc`, from the end for `desc`) |
| `order` | string | No | `asc` (from start, default) or `desc` (from end) |
| `view` | string | No | `default` or `text` (see below) |
| `from` | string | No | Only messages at or after this local time: `YYYY-MM-DD` or `YYYY-MM-DD HH:MM` |
| `to` | string | No | Only messages at or before this local time |
| `time` | string | No | Shortcut for `from`: `3h`, `1d`, `3d`, `1w`, `1m` ago until now (exclusive with `from`/`to`) |
| `source` | string | No | `local` (default), `peers` (a session from `search_history` with `source=peers`) or `remote` (the sync server) |

`from`, `to`, `time`, `limit`, `offset` and `order` are ignored when `at` or `around` is set. Every message carries its local time.

**`view=text`** reads a whole session at the lowest cost: every message with prose comes in full, runs of tool calls and results are folded into one placeholder (tool names and counts, errors, and the `at` to drill into), and pages are cut by size instead of `limit`. Keep paging with `pagination.next_offset` until `has_more` is false. It works with pagination and `around`, for every source.

Add `from` / `to` to page only through the messages inside a time window — for example `to` + `order=desc` shows where the session stood at that moment.

With `source=remote`, positions are strings: pass the `at` from a remote search hit.

### get_recent_sessions

Get recent sessions. Each result has `ref` (session ID), `project`, `messages` (count) and `time` (local).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `cwd` | string \| string[] | No | Filter to specific project(s). Supports exact path, prefix, or glob patterns |
| `exclude_cwd` | string \| string[] | No | Exclude specific project(s). Supports exact path, prefix, or glob patterns |
| `limit` | number | No | Max results (default: 5; 20 top-level sessions with a time window) |
| `from` | string | No | Window start, local time: `YYYY-MM-DD` or `YYYY-MM-DD HH:MM` |
| `to` | string | No | Window end. Needs `from`; omit for "until now" |
| `time` | string | No | Window from `3h`, `1d`, `3d`, `1w`, `1m` ago until now (exclusive with `from`/`to`) |

With a time window it answers "which sessions had messages in this window": each session carries its slice of the window (messages inside, first/last message time, the last message inside, messages after the window), agents are folded under their parent, and `total` / `has_more` tell whether `limit` cut the list. Open a session at that moment with `get_session` and the same `from` / `to`.

See [search_history](#search_history) for project filtering examples.

### list_projects

List all projects: name, path, session count, time. No parameters.

### extract_knowledge

Extract L4 knowledge nodes from sessions. Requires `knowledge.enabled=true` in config and a strong chat model.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `project` | string | No | Project path or glob pattern (e.g. `*ETerm*`) |
| `limit` | number | No | Max sessions to process (default: 10) |
| `dry_run` | boolean | No | Preview only, don't write to the database |
| `desc` | string | No | Project description for LLM prompts |

---

## Typical Workflow

```
1. search_history "anything you want" → find relevant sessions
2. get_session sessionId=xxx around=42 → get context around a hit
```

The `at` field of a search hit can be passed directly to `get_session`'s `around` or `at` parameter.

---

## Usage

In your AI CLI:

```
search my history for "anything you want"
```

The AI will call `search_history` and return relevant conversations.
