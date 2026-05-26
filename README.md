# 🧠 Dream Skill — Zero-Embedding Memory Distillation

**把你的 LLM 当成大脑：不需要向量数据库的梦境沉淀方案。**

## What is this?

An OpenClaw skill that replaces vector-based dream mode with a pure file-based approach:

1. **Collect** — session content auto-saves to `memory/inbox/`
2. **Distill** — cron-triggered LLM summaries → `daily-summary/` and `weekly-digest/`
3. **Recall** — random injection at session start ("you once said... is this still true?")

## Why no embedding?

- Distillation = LLM reads raw content and summarizes. No vectors needed.
- Recall = keyword grep + random sampling. No vector DB needed.
- Cross-domain connection = LLM's own reasoning, not vector distance.

Perfect for personal use, Chinese servers, or anyone who just wants their LLM to remember without extra infra.

## Requirements

- OpenClaw
- An LLM provider (tested with DeepSeek V4 Flash / V4 Pro)
- Two cron slots
- That's it.

## Install

1. Copy this skill to your `skills/` directory
2. Add two crons (see SKILL.md for config)
3. Restart OpenClaw
4. Dream on

## License

MIT
