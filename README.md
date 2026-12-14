# tongchou: an orchestrator skill for Claude Code

> **This is the free edition.** It is generated automatically from the Pro edition on every release, so it stays current. Parts marked 「Pro 版」 in `SKILL.md` need [Tianda Pro](https://ai.tianda.studio/me/).

**Let Claude be the lead, not the only worker.** With `tongchou` (统筹, "orchestrate"), Claude owns the goal, the plan, review and the final report. The actual work goes to other models through one dispatcher: Codex writes code, Gemini does research and looks at screenshots and videos, headless Claude writes copy. When a model runs out of quota, the next one takes over automatically.

The skill's instructions (`SKILL.md`) and comments are in Chinese. Claude reads them fine whatever language you chat in.

## What it does

| | Free | Pro |
|---|---|---|
| Claude plans, reviews and reports; coding goes to Codex | ✓ | ✓ |
| Independent review by a different vendor (`review --of <task>`) | ✓ | ✓ |
| Recoverable deletes: snapshot before each dispatch, `rm` to a 14-day trash, destructive git commands refused, `dispatch.py restore` | ✓ | ✓ |
| Ledger and audit: every dispatch logged, deletions and writes outside the project flagged | ✓ | ✓ |
| Route work by type to several workers (research and screenshot review to Gemini, copy to headless Claude, bulk jobs to a cheap model) | | ✓ |
| Automatic fallback when a worker runs out of quota; switch pools, pin a worker to a task | | ✓ |
| Dispatch independent tasks in parallel (`dispatch.py batch`) | | ✓ |
| Tune routing from the ledger's rework rates (`dispatch.py stats`) | | ✓ |

The free and Pro editions share the same scripts; the Pro `SKILL.md` teaches Claude the multi-worker workflow. Pro is downloaded from your account page at [ai.tianda.studio/me](https://ai.tianda.studio/me/) and installed by unzipping over this folder.

## Install

```bash
git clone https://github.com/indie-dev-kevin/tongchou.git ~/.claude/skills/tongchou
python3 -m pip install pyyaml requests
python3 ~/.claude/skills/tongchou/scripts/doctor.py
```

To update, `git pull` in that folder. Then in Claude Code, type `/tongchou` or say "you orchestrate, send the coding to Codex".

You need at least one worker: [Codex CLI](https://github.com/openai/codex), Claude Code (`claude -p`) or Gemini via `agy`. Remove the ones you don't have from `routing.yaml`. Keys for pay-per-use models go in environment variables or `~/.config/tongchou/keys.env` (`chmod 600`).

## Works well with

[indie-dev-kevin/skills](https://github.com/indie-dev-kevin/skills): software development skills for spec, design, build and client acceptance. `zhixing` (build) dispatches its coding tasks through `tongchou`.

## License

MIT
