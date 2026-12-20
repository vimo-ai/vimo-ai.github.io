---
title: API 参考
description: Memex REST API 端点
navigation:
  order: 4
---

Memex 在端口 `10013` 上暴露 REST API。所有响应都是 JSON。

## 健康检查和统计

```bash
GET /health              # 返回 "OK"
GET /api/stats           # 数据库统计信息
```

---

## 会话

```bash
GET /api/sessions                    # 列出会话
GET /api/sessions/{id}/read          # 读一个会话（同 MCP get_session）
```

**`/api/sessions` 的查询参数：**

| 参数 | 默认值 | 描述 |
|-----------|---------|-------------|
| `projectId` | - | 按项目筛选 |
| `limit` | 50 | 最大结果数 |

`/api/sessions/{id}/read` 的查询参数与 MCP [`get_session`](/docs/memex/mcp#get_session) 工具相同，返回同样的 JSON。

---

## 搜索

```bash
GET /api/search?q=keyword            # 全文搜索 (FTS5)
GET /api/search/hybrid?q=keyword     # 混合搜索
GET /api/search/semantic/status      # 检查语义搜索状态
```

**查询参数：**

| 参数 | 默认值 | 描述 |
|-----------|---------|-------------|
| `q` | 必需 | 搜索查询 |
| `limit` | 20 | 最大结果数 |
| `projectId` | - | 按项目筛选 |
| `mode` | - | `fts`、`vector`、`hybrid`（仅混合搜索）|
| `startDate` | - | 筛选开始日期（仅混合搜索）|
| `endDate` | - | 筛选结束日期（仅混合搜索）|

---

## RAG 问答

```bash
GET /api/ask?q=question              # 问答
GET /api/ask/status                  # 检查 AI 问答状态
```

**`/api/ask` 的查询参数：** `q`（必需）、`contextWindow`、`maxSources`、`projectId`。

---

## 收集和索引

```bash
POST /api/collect                    # 触发会话收集
POST /api/index                      # 索引特定会话
POST /api/index/all                  # 完整向量索引
POST /api/index/batch?limit=100      # 批量索引
```

---

## 嵌入

```bash
GET /api/embedding/status            # 服务状态
GET /api/embedding/stats             # 索引统计信息
POST /api/embedding/trigger          # 触发批量索引
POST /api/embedding/trigger-all      # 开始完整索引
GET /api/embedding/failed            # 列出失败的尝试
POST /api/embedding/reset-failed     # 重置以重新索引
POST /api/embedding/compact          # 压缩 LanceDB
```

---

## 备份

```bash
POST /api/backup                     # 创建备份
GET /api/backup/list                 # 列出备份
```

---

## MCP

```bash
POST /api/mcp                        # MCP JSON-RPC 端点
GET /api/mcp/info                    # 服务器信息和工具
```

详见 [MCP 工具](/docs/memex/mcp)。
