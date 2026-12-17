<p align="right"><strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a></p>

# tongchou · orchestrate

An orchestrator skill for Claude Code. Claude owns the goal, the plan, review and the report to you; the actual work is handed to other models through one dispatcher. In the free edition, code goes to Codex and every change is reviewed by a model from a different vendor.

Part of [ai-practice](../). `zhixing` in [build-software](https://github.com/indie-dev-kevin/build-software) dispatches its coding tasks through it.

## When to use it

- You want Claude to plan and check, while a cheaper or more specialised model writes the code.
- You want hand-offs you can undo: a snapshot before every dispatch, deletes that go to a trash, and a ledger of what each worker did.

## What it looks like in use

```text
/tongchou You orchestrate. Add CSV export to the orders page:
plan it, send the coding to Codex, then have a different
vendor review the diff before you report back.
```

One round: Claude writes a goal card and plan (`.tongchou/` in the project), writes a task brief, dispatches it, reads the worker's report and audit, runs the tests itself, sends the diff to an independent reviewer, and only then reports.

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

Needs Python 3.10+ with `pyyaml` and `requests`, and at least one worker: [Codex CLI](https://github.com/openai/codex), Claude Code (`claude -p`) or Gemini via `agy`.

## Free and Pro

The free edition covers the main line: code to Codex, review by a different vendor, recoverable deletes, the ledger and audit. Pro adds routing by task type to several workers (research and screenshot review to Gemini, copy to headless Claude, bulk jobs to a cheap model), automatic fallback when a worker runs out of quota, parallel dispatch, pinning a worker to a task, and tuning the split from the ledger. Tianda Pro is ¥9.9, paid once: [ai.tianda.studio/me](https://ai.tianda.studio/me/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=skill-tongchou-pro).

## Recent changes

**v2026.12.14** · 2026-12-14

- Reviews now go to a model from a different vendor automatically, so the model that wrote the code never reviews itself.
- Added the clean-review brief and an example Codex configuration.

Full history: [CHANGELOG.md](../CHANGELOG.md)

## Read more

- The guide chapter this comes from: [My AI setup](https://ai.tianda.studio/guides/ai-practice/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=skill-tongchou-guide) (in Chinese)
- How to adapt it to your own setup: [How to use this repo](../README.md#how-to-use-this-repo)
