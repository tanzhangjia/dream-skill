---
name: dream-skill
description: "Zero-embedding dream distillation — inbox → LLM digest → random recall, no vector DB needed. Also supports Pro edition with SQLite + FTS5 + Embedding RAG."
---

# 🧠 Dream Skill — Zero-Embedding Memory Distillation

**Turn your LLM into a brain: file-based + SQLite memory distillation, no vector DB required.**

## Principle

Traditional dream mode relies on embedding + vector search. This skill bypasses that entirely, using only:
1. **Filesystem** for raw content
2. **LLM's own reading ability** for distillation
3. **Keyword grep + random sampling** for recall

Two editions in one repo:

| Edition | Storage | Retrieval | Dependencies | Best For |
|---------|---------|-----------|--------------|----------|
| **Lite** | Filesystem (markdown) | grep + random sampling | None | < 1000 entries, offline environments |
| **Pro** | SQLite + FTS5 + Embedding | Vector search + full-text search | Embedding API | 1000+ entries, precise recall |

---

# 🧠 Dream Skill — 零嵌入梦境沉淀

把你的 LLM 当成大脑：不需要向量数据库的梦境沉淀方案。

## 概览

两个版本，一个 repo：

| 版本 | 存储 | 检索 | 适合 |
|------|------|------|------|
| **Lite** | 文件系统 (markdown) | grep + 随机抽样 | 千条以下，追求极简 |
| **Pro** | SQLite + FTS5 + Embedding | 向量检索 + 全文检索 | 千条以上，需要精确召回 |

---

## Lite 版（零 embedding）

### 数据流

```
Session → inbox/ → cron 蒸馏 → daily-summary/ → weekly-digest/ → 随机唤醒
```

### 实现

所有文件在 workspace 下：

```
memory/
├── inbox/              # 原始内容（按 session 写入）
├── daily-summary/      # 每日蒸馏（cron 触发 LLM 总结）
├── weekly-digest/      # 每周深度（交叉关联 + 提炼）
└── dream-mode-zero-embedding.md  # 方案说明
```

检索靠 `grep` + `shuf`，不依赖任何向量组件。

### 目录结构

```
memory/
├── inbox/                    # 原始内容收集（session 结束后写入）
├── daily-summary/            # 每日蒸馏 YYYY-MM-DD.md
├── weekly-digest/            # 每周深层蒸馏 YYYY-WW.md
└── .dreams/                  # 标记已唤醒的记录（防重复）
```

### 三条链路

#### 链路 1：日常收集（自动）

每次 session 结束，`session-memory` hook 自动写入 `memory/YYYY-MM-DD-HHMM.md`。
这是输入源，不需要手动操作。

#### 链路 2：定时蒸馏（cron）

| 频率 | 输入 | 输出 | 触发器 |
|------|------|------|--------|
| 每日 02:00 | inbox/ 当天内容 | daily-summary/YYYY-MM-DD.md | cron + agentTurn |
| 每周日 02:00 | daily-summary/ 本周各天 | weekly-digest/YYYY-WW.md | cron + agentTurn |

蒸馏任务就是一条 prompt，让 LLM 读内容后总结成要点。

#### 链路 3：随机唤醒（session 启动时）

每次 session 启动，按 HEARTBEAT.md 规则：

```go
// 伪逻辑
files = listFiles("memory/daily-summary/*.md", "memory/weekly-digest/*.md")
selected = random(files)
record = read(randomLine(selected))
inject("梦境唤醒：你曾经总结过——「${record}」现在看还成立吗？有什么需要补充？")
```

### 为什么不需要 embedding

- 蒸馏是**大模型在 read 内容后做总结**，不是检索
- 关联靠的是**大模型自身的推理能力**，不是向量相似度
- 回忆靠的是**关键词 grep + 随机抽样**，不是向量数据库
- 沉淀质量取决于**蒸馏频率和迭代次数**，不是 embedding 精度

---

## Pro 版（带 RAG）

### 架构

```
                          ┌──────────────────────┐
                          │  memory/main.sqlite    │
                          │                        │
                          │  chunks 表             │
                          │  - 原文片段             │
                          │  - embedding 向量       │
                          │  - path/source 元数据    │
                          │                        │
                          │  chunks_fts            │
                          │  - FTS5 全文索引         │
                          │                        │
                          │  embedding_cache        │
                          │  - 向量缓存避免重复调用    │
                          └───────────┬────────────┘
                                      │
                    ┌─────────────────┼──────────────┐
                    │                 │              │
          memorySearch(remote)   FTS5 全文检索   关键词 grep
          Tongyi Embedding API    BM25 算法      传统匹配
```

### 存储

| 组件 | 实现 | 位置 |
|------|------|------|
| 向量存储 | SQLite + JSON embedding | `memory/main.sqlite` → `chunks` 表 |
| 全文索引 | SQLite FTS5 | `chunks_fts` 虚拟表 |
| 向量模型 | 通义千问 embedding API | `tongyi-embedding-vision-plus` |
| 检索速度 | ~500ms | 千条级别 |
| 外部依赖 | 无 | 不需要 ES/Chroma |

### 数据流

```
写入 memory/*.md
  ↓
memory-core 插件自动检测文件变更
  ↓
智能分块 (chunking)
  ↓
调用 embedding API 生成向量
  ↓
写入 SQLite (原文 + 向量 + 元数据)
  ↓
写入 FTS5 全文索引
  ↓
查询时：向量检索 + FTS5 混合排序
  ↓
Top-N 结果注入 session 上下文
```

---

## 配置

### Lite 版配置

不需要修改 OpenClaw 配置。只需要两个 cron：

```json
{
  "name": "dream-daily-distill",
  "schedule": { "kind": "cron", "expr": "0 2 * * *", "tz": "Asia/Shanghai" },
  "sessionTarget": "isolated",
  "payload": {
    "kind": "agentTurn",
    "message": "__openclaw_dream_skill_daily_distill__",
    "lightContext": true
  },
  "delivery": { "mode": "announce" }
}
```

```json
{
  "name": "dream-weekly-distill",
  "schedule": { "kind": "cron", "expr": "0 2 * * 0", "tz": "Asia/Shanghai" },
  "sessionTarget": "isolated",
  "payload": {
    "kind": "agentTurn",
    "message": "__openclaw_dream_skill_weekly_distill__",
    "lightContext": true
  },
  "delivery": { "mode": "announce" }
}
```

### Pro 版配置

需要在 `openclaw.json` 中启用 memorySearch：

```json
{
  "agents": {
    "defaults": {
      "memorySearch": {
        "enabled": true,
        "provider": "openai",
        "model": "text-embedding-v3",
        "remote": {
          "baseUrl": "https://dashscope.aliyuncs.com/compatible-mode/v1",
          "apiKey": "sk-xxx"
        }
      }
    }
  },
  "plugins": {
    "entries": {
      "memory-core": {
        "enabled": true,
        "config": {
          "dreaming": {
            "enabled": true
          }
        }
      }
    }
  }
}
```

---

## 验证

### 检查索引状态

```bash
sqlite3 /root/.openclaw/memory/main.sqlite "SELECT COUNT(*) FROM chunks;"
sqlite3 /root/.openclaw/memory/main.sqlite "SELECT path, COUNT(*) FROM chunks GROUP BY path;"
```

### 测试检索

```bash
# 直接在 session 中 query
memorySearch query="你的查询" corpus=memory
```

---

## 什么时候用哪个

| 场景 | 推荐版本 | 原因 |
|------|----------|------|
| 个人笔记 < 1000 条 | Lite | 零依赖，grep 够用 |
| 项目文档 1000-10000 条 | Pro | 向量检索提升精度 |
| 团队知识库 > 10万条 | 需要 Chroma/ES | SQLite 不够用 |
| 离线环境/内网 | Lite | 不需要调用外部 API |
| 需要模糊语义匹配 | Pro | embedding 能理解"意思相近" |

## 边界

| 维度 | 本方案 | embedding 方案 |
|------|--------|---------------|
| 检索精度 | 低（grep） | 高（语义向量） |
| 检索速度 | 慢（grep 全文扫描） | 快（近似最近邻） |
| 规模 | 千条级别 | 百万级别 |
| 成本 | 0 额外依赖 | embedding 模型 + 向量库 |
| 跨领域联想 | 靠 LLM 阅读 | 靠向量空间距离 |

---

## License

MIT
