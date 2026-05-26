# 🧠 Dream Skill — Zero-Embedding Memory Distillation

**Turn your LLM into a brain: file-based + SQLite memory distillation, no vector DB required.**

An OpenClaw skill that replaces traditional vector-based dream mode with a practical, low-cost alternative. Two editions in one repo:

| Edition | Storage | Retrieval | Dependencies | Best For |
|---------|---------|-----------|--------------|----------|
| **Lite** | Filesystem | grep + random sampling | None | < 1000 entries, offline environments |
| **Pro** | SQLite + FTS5 | Vector search + full-text search | Embedding API | 1000+ entries, precise recall |

---

# 🧠 Dream Skill — 零嵌入梦境沉淀

**把你的 LLM 当成大脑：纯文件 + SQLite 的梦境沉淀方案。**

## 两版可选

| 版本 | 存储 | 检索 | 依赖 | 适合 |
|------|------|------|------|------|
| **Lite** | 文件系统 | grep + 随机抽样 | 无 | < 1000 条，离线环境 |
| **Pro** | SQLite + FTS5 | 向量检索 + 全文检索 | Embedding API | 千条以上，精确召回 |

## 数据流

### Lite
```
Session → inbox/ → cron 蒸馏 → daily-summary/ → weekly-digest/ → 随机唤醒
```

### Pro
```
Session → memory/*.md → 自动分块 → Embedding API → SQLite(chunks + FTS5) → 向量检索 → session 注入
```

## 核心能力

- **零 embedding 可用**：不依赖任何向量模型/数据库
- **带 embedding 更强**：通义/OpenAI embedding + FTS5 双路检索，~500ms
- **SQLite 承载一切**：不需要 ES、Chroma、Pinecone
- **全自动索引**：文件放进去，memory-core 插件自动扫描分块

## Quick Start

```bash
# 1. 把 skill 放入 OpenClaw
cp -r dream-skill /path/to/openclaw/skills/

# 2. 配置 cron（Lite 版需要）
crontab -e
# 添加：
0 2 * * * /path/to/distill.sh

# 3. 或启用 memorySearch（Pro 版）
# 在 openclaw.json 中设置 memorySearch.enabled = true

# 4. 重启 OpenClaw
# 5. 开始沉淀
```

## 查询

```bash
# 随时检索记忆
memorySearch query="你的问题" corpus=memory

# 手动查看 chunks
sqlite3 memory/main.sqlite "SELECT text FROM chunks WHERE path LIKE '%rag/%' LIMIT 5;"
```

## License

MIT
