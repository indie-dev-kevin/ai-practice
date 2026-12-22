<p align="right"><strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a></p>

# tongchou · orchestrate

A dual-lead orchestrator skill compatible with **Antigravity (Gemini 4 Neon High)** and **Codex (GPT-6.3 Astra)** (as well as Claude Code). The lead owns the goal, the plan, review and the report to you; the actual work is handed to other models through one dispatcher. In the free edition, code goes to Codex and every change is reviewed by a model from a different vendor.

Part of [ai-practice](../). `zhixing` in [build-software](https://github.com/indie-dev-kevin/build-software) dispatches its coding tasks through it.

## When to use it

- You want a strong lead model (Antigravity `gemini-4-neon-high` or Codex `gpt-6.3-astra`) to plan and check, while specialized or cheaper models do the execution.
- You want hand-offs you can undo and verify: a snapshot before every dispatch, deletes that go to a trash, outcome-driven briefs, cross-vendor review, and a ledger of what each worker did.

## What it looks like in use

```text
/tongchou You orchestrate. Add CSV export to the orders page:
plan it, send the coding to Codex, then have a different
vendor review the diff before you report back.
```

One round: the lead checks its model, writes a goal card and plan (`.tongchou/` in the project), writes an outcome-driven task brief, dispatches it (with optional `--plan-only`, `--input`, or `--no-thinking`), reads the worker's report and audit, runs the tests itself, sends the diff to a strict cross-vendor reviewer, and only then reports.

## What's in this folder

| Path | What it is |
|---|---|
| `SKILL.md` | How a round works, who does what, the safety rules (in Chinese) |
| `routing.yaml` | Which worker gets which kind of task |
| `scripts/dispatch.py` | The dispatcher: sends a task brief to a worker and records the result |
| `scripts/restore.py` | Snapshot before each dispatch, the 14-day trash, one-step restore |
| `scripts/audit.py` | Reads the worker's event log and flags deletions and writes outside the project |
| `scripts/doctor.py` | Checks that the workers, models, keys and routing are set up (`--ping` tests them for real) |
| `scripts/init.py` | Creates `.tongchou/` in a project: goal card, plan, progress |
| `shims/` | `rm` that moves to the trash, `git` that refuses commands which throw work away |
| `clean-qa.md` | Brief for the independent reviewer: fresh context, assume it's broken, only trust evidence it produced |
| `codex-operator.example.toml` | Example Codex profile for unattended runs |
| `templates/`, `tests/` | Goal, plan, progress and task templates; tests |

Needs Python 3.10+ with `pyyaml` and `requests`, and at least one worker: [Codex CLI](https://github.com/openai/codex), Gemini via `agy`, or OpenAI-compatible domestic APIs (Alibaba Bailian, Volcengine Ark, DeepSeek). Claude is not used as the default lead due to strict account bans—any strong model that understands context and can dispatch tasks works. Scripts are verified on macOS without native Windows support; on Windows, WSL2 is recommended (symlinks, paths and bash `shims/` wrappers may otherwise need adjustment).

## Free and Pro

The free edition covers the main line: dual-lead planning and handoff, code to Codex, strict cross-vendor review, outcome-driven briefs (`--plan-only` / `--input` / attack-assumptions stop rule), recoverable deletes, the ledger and audit. Pro adds cost-tiered routing across multiple workers (tiered Gemini for overseas research, screenshots and video blind reviews; Volcengine and Bailian for Chinese research and copywriting; Qwen Flash / DeepSeek without thinking tokens for bulk text), automatic fallback when a worker runs out of quota, parallel dispatch, pinning a worker to a task, and tuning the split from the ledger. Tianda Pro is ¥99, paid once: [ai.tianda.studio/me](https://ai.tianda.studio/me/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=skill-tongchou-pro).

## Recent changes

**v2026.12.22.2** · 2026-12-22

- Upgraded to dual-lead orchestration compatible with both Antigravity (Gemini 4 Neon High) and Codex (GPT-6.3 Astra), with startup model self-check and seamless handoff.
- Upgraded the task brief to an outcome-driven template (results, focused context, hard invariants, edge-case acceptance), added conditional 10x–100x plan-only exploration and an attack-assumptions stop rule after two consecutive failures, and added same-baseline verification to independent review.
- Added --input reference file pre-checks with cross-type fallback and --no-thinking to dispatch.py, protected cross-vendor reviews from accidental pin overrides, tightened batch concurrency/read-only guards, and fixed ledger/verdict tracking for read-only and plan-only runs.
- **Pro** · Re-tiered multi-model routing for cost efficiency—Gemini Hydrogen for routine visual checks and Neon Medium for overseas research and video reviews, plus Volcengine, Alibaba Bailian and DeepSeek for Chinese research, copywriting and no-thinking bulk text jobs.

**v2026.12.14** · 2026-12-14

- Reviews now go to a model from a different vendor automatically, so the model that wrote the code never reviews itself.
- Added the clean-review brief and an example Codex configuration.

Full history: [CHANGELOG.md](../CHANGELOG.md)

## Read more

- The guide chapter this comes from: [My AI setup](https://ai.tianda.studio/guides/ai-practice/tongchou/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=skill-tongchou-guide) (in Chinese)
- How to adapt it to your own setup: [How to use this repo](../README.md#how-to-use-this-repo)
