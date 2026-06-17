# Changelog

All notable changes to `Better_AI-PM` are documented here by version.

本文件按版本记录 `Better_AI-PM` 的重要变更。

## v1.0 - Initial AIPM Interview Retro Skill Group / 首发：AIPM 面试复盘 Skill 组

### Added / 新增

- Three Claude Code / Codex compatible skills, all designed as loop-engineered agent loops:
  - `aipm-retro` — interview retro core loop: per-question diagnosis against a 10-dimension rubric + resume-grounded model answers (elevator + full), persisted into the KB.
  - `aipm-resume` — resume rewrite (XYZ bullets) and talking-point distillation (self-intro / project pitch / AI-value lines), targeting accumulated weak spots.
  - `aipm-prep` — pre-interview sprint brief: must-drill weak spots + likely questions + reusable stories + opening pitch + mock follow-ups.
- 三个 Claude Code / Codex 兼容 skill，均按 loop engineering 设计为可靠的智能体循环。
- Shared `aipm-coach/` knowledge base with six templates: `_rubric.md` (10-dimension AIPM rubric), `profile.md`, `resume-current.md`, `star-stories.md`, `weak-spots.md`, `question-bank.md`.
- 共享知识库 `aipm-coach/`，含六个模板文件，作为跨面试累积数据的起点。
- `aipm-coach-builder.prompt.md` — a generator meta-prompt that can rebuild / migrate the entire skill group, written to be idempotent and non-destructive to accumulated data.
- 生成器元提示词 `aipm-coach-builder.prompt.md`，可重建/迁移整套系统，幂等且不破坏已累积数据。
- Bilingual README (`README.md` / `README.en.md`), MIT `LICENSE`, and this changelog.
- 双语 README、MIT 协议与本变更记录。

### Design highlights / 设计要点

- Machine-checkable completion criteria for every skill (no "feels good enough").
- Guards against the two main long-task failure modes: over-ambition (one increment per iteration) and false completion (mandatory self-verification).
- No fabrication: model answers use only real resume / STAR material; missing facts are marked `[需你补充：xxx]`.
- Crash-safe + idempotent persistence: interrupted runs lose nothing; repeated questions merge-update instead of duplicating.
- Compounding value: `weak-spots.md` accumulates and counts recurring issues so `/aipm-prep` always drills your most frequent misses first.
