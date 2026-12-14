# tongchou: an orchestrator skill for Claude Code

> **This public version is a December 2026 snapshot and is no longer updated.** The continuously updated version is in a private repo for Tianda Pro members ([join here](https://ai.tianda.studio/me/)).

**Let Claude be the lead, not the only worker.** With `tongchou` (统筹, "orchestrate"), Claude owns the goal, the plan, review and the final report. The actual work goes to other models through one dispatcher: Codex writes code, Gemini does research and looks at screenshots and videos, headless Claude writes copy. When a model runs out of quota, the next one takes over automatically.

The skill's instructions (`SKILL.md`) and comments are in Chinese. Claude reads them fine whatever language you chat in.

## What it does

- **Routes work by type, not by who's free.** `routing.yaml` maps each kind of work to an ordered list of workers:

  | Route | Default workers | For |
  |---|---|---|
  | `code` | Codex → Gemini → headless Claude | writing and changing code, tests, refactors |
  | `research` | Gemini | web research |
  | `look` | Gemini (read-only) | judging screenshots, designs and videos |
  | `read-long` | Gemini (read-only) | reading large amounts of material |
  | `write` | headless Claude | copywriting |
  | `review` | a different vendor from the author | independent review |
  | `bulk` | a cheap model | extraction, classification, conversion |

- **Falls back automatically.** If the first worker is out of quota, the dispatcher moves to the next one and logs it. Switch the whole pool with `dispatch.py use claude`, or pin one worker to a task with `dispatch.py pin <worker> --task T3`.
- **Reviews are independent.** `review --of <task>` picks a reviewer from a different vendor than the one that did the work, in a fresh process.
- **Deletes are recoverable.** Before each dispatch, the working tree (including uncommitted and untracked files) is saved to `refs/tongchou/…`. Workers' `rm` moves files to a 14-day trash, and destructive git commands (`reset --hard`, `clean`, force push…) are refused. `dispatch.py restore <task>` rolls back.
- **Everything is on the ledger.** Each dispatch is logged with its task id, worker and outcome, and `audit.py` flags deletions and writes outside the project, so Claude checks real diffs instead of trusting a worker's own report.

## Install

```bash
git clone https://github.com/indie-dev-kevin/tongchou.git ~/.claude/skills/tongchou
python3 -m pip install pyyaml requests
python3 ~/.claude/skills/tongchou/scripts/doctor.py
```

Then in Claude Code, type `/tongchou` or say "you orchestrate, send the coding to Codex".

You need at least one worker: [Codex CLI](https://github.com/openai/codex), Claude Code (`claude -p`) or Gemini via `agy`. Remove the ones you don't have from `routing.yaml`. Keys for pay-per-use models go in environment variables or `~/.config/tongchou/keys.env` (`chmod 600`).

## Works well with

[indie-dev-kevin/skills](https://github.com/indie-dev-kevin/skills): software development skills for spec, design, build and client acceptance. `zhixing` (build) dispatches its coding tasks through `tongchou`.

## License

MIT
