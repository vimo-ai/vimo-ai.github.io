---
title: API Reference
description: Memex REST API endpoints
navigation:
  order: 4
---

Memex exposes a REST API on port `10013`. All responses are JSON.

## Health & Stats

```bash
GET /health              # Returns "OK"
GET /api/stats           # Database statistics
```

---

## Sessions

```bash
GET /api/sessions                    # List sessions
GET /api/sessions/{id}/read          # Read a session (same as MCP get_session)
```

**Query parameters for `/api/sessions`:**

| Parameter | Default | Description |
|-----------|---------|-------------|
| `projectId` | - | Filter by project |
| `limit` | 50 | Max results |

`/api/sessions/{id}/read` takes the same query parameters as the MCP [`get_session`](/docs/memex/mcp#get_session) tool and returns the same JSON.

---

## Search

```bash
GET /api/search?q=keyword            # Full-text search (FTS5)
GET /api/search/hybrid?q=keyword     # Hybrid search
GET /api/search/semantic/status      # Check semantic search status
```

**Query parameters:**

| Parameter | Default | Description |
|-----------|---------|-------------|
| `q` | required | Search query |
| `limit` | 20 | Max results |
| `projectId` | - | Filter by project |
| `mode` | - | `fts`, `vector`, `hybrid` (hybrid only) |
| `startDate` | - | Filter start date (hybrid only) |
| `endDate` | - | Filter end date (hybrid only) |

---

## RAG Q&A

```bash
GET /api/ask?q=question              # Q&A
GET /api/ask/status                  # Check AI Q&A status
```

**Query parameters for `/api/ask`:** `q` (required), `contextWindow`, `maxSources`, `projectId`.

---

## Collection & Indexing

```bash
POST /api/collect                    # Trigger session collection
POST /api/index                      # Index specific session
POST /api/index/all                  # Full vector indexing
POST /api/index/batch?limit=100      # Batch indexing
```

---

## Embedding

```bash
GET /api/embedding/status            # Service status
GET /api/embedding/stats             # Indexing statistics
POST /api/embedding/trigger          # Trigger batch indexing
POST /api/embedding/trigger-all      # Start full indexing
GET /api/embedding/failed            # List failed attempts
POST /api/embedding/reset-failed     # Reset for re-indexing
POST /api/embedding/compact          # Compact LanceDB
```

---

## Backup

```bash
POST /api/backup                     # Create backup
GET /api/backup/list                 # List backups
```

---

## MCP

```bash
POST /api/mcp                        # MCP JSON-RPC endpoint
GET /api/mcp/info                    # Server info & tools
```

See [MCP Tools](/docs/memex/mcp) for details.
