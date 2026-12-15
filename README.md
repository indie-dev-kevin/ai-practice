# AI practice

Companion repo for the guide **[AI 最佳使用实践](https://ai.tianda.studio/guides/ai-practice/)** (AI best practices) at ai.tianda.studio: which AI to use, how to use it and what it costs, updated as my own setup changes. The guide explains the why; this repo holds the tools it uses, one folder each.

> **This is the free edition.** It is generated automatically from the Pro edition on every release, so it stays current. Parts marked 「Pro 版」 need [Tianda Pro](https://ai.tianda.studio/me/).

| Folder | What it is | Guide chapter |
|---|---|---|
| [`tongchou`](tongchou/) | Orchestrator skill for Claude Code: Claude leads, other models do the work | 我的 AI 使用方案 |

More will be added here as the guide grows.

The instructions (`SKILL.md`) and comments are in Chinese. Claude reads them fine whatever language you chat in.

## tongchou: let Claude be the lead, not the only worker

With `tongchou` (统筹, "orchestrate"), Claude owns the goal, the plan, review and the final report. The actual work goes to other models through one dispatcher: Codex writes code, Gemini does research and looks at screenshots and videos, headless Claude writes copy. When a model runs out of quota, the next one takes over automatically.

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

The free and Pro editions share the same scripts; the Pro `SKILL.md` teaches Claude the multi-worker workflow. Pro is downloaded from your account page at [ai.tianda.studio/me](https://ai.tianda.studio/me/); unzip its `tongchou` folder over this one to upgrade.

### Install

```bash
git clone https://github.com/indie-dev-kevin/ai-practice.git
mkdir -p ~/.claude/skills
ln -s "$PWD/ai-practice/tongchou" ~/.claude/skills/tongchou
python3 -m pip install pyyaml requests
python3 ~/.claude/skills/tongchou/scripts/doctor.py
```

The symlink lets `git pull` bring in updates. Then in Claude Code, type `/tongchou` or say "you orchestrate, send the coding to Codex".

You need at least one worker: [Codex CLI](https://github.com/openai/codex), Claude Code (`claude -p`) or Gemini via `agy`. Remove the ones you don't have from `routing.yaml`. Keys for pay-per-use models go in environment variables or `~/.config/tongchou/keys.env` (`chmod 600`).

## Related

[indie-dev-kevin/build-software](https://github.com/indie-dev-kevin/build-software): companion repo for the guide [用 AI 从零开发一个可长期维护的软件项目](https://ai.tianda.studio/guides/build-software/), with skills for spec, design, build and client acceptance. Its `zhixing` (build) dispatches coding through `tongchou`.

## How this repo is made

This repo is generated, not edited by hand. On every release, a script in the private Pro repo builds the free edition from Pro and fails the release if anything looks like personal info or a secret. Issues and pull requests are welcome here; fixes are made upstream and arrive with the next release.

## License

MIT
