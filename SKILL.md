---
name: dream-skill
description: "Zero-embedding dream distillation — inbox → LLM digest → random recall, no vector DB needed"
---

# 零嵌入梦境沉淀技能 (Dream Skill)

基于大模型（DeepSeek V4 Flash）的内容沉淀方案，不需要向量数据库。

## 原理

传统梦境模式依赖 embedding + 向量检索。本方案完全绕开，只靠：
1. **文件系统**存原始内容
2. **大模型自身阅读能力**做蒸馏
3. **关键词 grep + 随机抽样**做唤醒

## 目录结构

```
memory/
├── inbox/                    # 原始内容收集（session 结束后写入）
├── daily-summary/            # 每日蒸馏 YYYY-MM-DD.md
├── weekly-digest/            # 每周深层蒸馏 YYYY-WW.md
└── .dreams/                  # 标记已唤醒的记录（防重复）
```

## 三条链路

### 链路 1：日常收集（自动）

每次 session 结束，`session-memory` hook 自动写入 `memory/YYYY-MM-DD-HHMM.md`。
这是输入源，不需要手动操作。

### 链路 2：定时蒸馏（cron）

| 频率 | 输入 | 输出 | 触发器 |
|------|------|------|--------|
| 每日 02:00 | inbox/ 当天内容 | daily-summary/YYYY-MM-DD.md | cron + agentTurn |
| 每周日 02:00 | daily-summary/ 本周各天 | weekly-digest/YYYY-WW.md | cron + agentTurn |

蒸馏任务就是一条 prompt，让 LLM 读内容后总结成要点。

### 链路 3：随机唤醒（session 启动时）

每次 session 启动，按 HEARTBEAT.md 规则：

```go
// 伪逻辑
files = listFiles("memory/daily-summary/*.md", "memory/weekly-digest/*.md")
selected = random(files)
record = read(randomLine(selected))
inject("梦境唤醒：你曾经总结过——「${record}」现在看还成立吗？有什么需要补充？")
```

## 配置（cron）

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

## 为什么不需要 embedding

- 蒸馏是**大模型在 read 内容后做总结**，不是检索
- 关联靠的是**大模型自身的推理能力**，不是向量相似度
- 回忆靠的是**关键词 grep + 随机抽样**，不是向量数据库
- 沉淀质量取决于**蒸馏频率和迭代次数**，不是 embedding 精度

## 适用场景

- 个人知识沉淀（千条以内内容）
- 不能用 embedding 的服务器环境（国内服务器连不上 OpenAI/Gemini）
- 希望用现有 LLM（如 DeepSeek V4 Flash/V4 Pro）跑全部流程
- 不想依赖额外向量数据库

## 边界

| 维度 | 本方案 | embedding 方案 |
|------|--------|---------------|
| 检索精度 | 低（grep） | 高（语义向量） |
| 检索速度 | 慢（grep 全文扫描） | 快（近似最近邻） |
| 规模 | 千条级别 | 百万级别 |
| 成本 | 0 额外依赖 | embedding 模型 + 向量库 |
| 跨领域联想 | 靠 LLM 阅读 | 靠向量空间距离 |
