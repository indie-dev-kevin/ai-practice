<p align="right"><strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a></p>

# AI practice

[![Stars](https://img.shields.io/github/stars/indie-dev-kevin/ai-practice?style=flat-square&color=FF6B5B&labelColor=0D1030)](https://github.com/indie-dev-kevin/ai-practice) [![Version](https://img.shields.io/github/v/tag/indie-dev-kevin/ai-practice?sort=date&style=flat-square&label=version&color=A5B4FC&labelColor=0D1030)](https://github.com/indie-dev-kevin/ai-practice/tags) [![License: MIT](https://img.shields.io/badge/license-MIT-8B8496?style=flat-square&labelColor=0D1030)](LICENSE) [![Guide](https://img.shields.io/badge/guide-ai.tianda.studio-5EEAD4?style=flat-square&labelColor=0D1030)](https://ai.tianda.studio/guides/ai-practice/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=badge-guide)

The tools behind my guide *AI best practices*: which AI to use, how to use it and what it costs, updated as my own setup changes. First up is **`tongchou`**, the orchestrator skill I run every day: **Antigravity (Gemini 4 Neon High)** or **Codex (GPT-6.3 Astra)** owns the goal, the plan and the review, and other models do the work. Shared for you to read and learn from; take the parts that fit your own setup.

**[Read the guide →](https://ai.tianda.studio/guides/ai-practice/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=hero-cta-guide)** · **[tongchou](#tongchou-let-one-lead-plan-and-review)** · **[Example prompts](#what-it-looks-like-in-use)** · **[How to use this repo](#how-to-use-this-repo)** · **[Free and Pro](#free-and-pro)** · **[Changelog](CHANGELOG.md)**

<p align="center">
  <a href="https://ai.tianda.studio/guides/ai-practice/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=hero-image"><img src="./assets/readme/hero.en.webp" width="100%" alt="How tongchou works: Antigravity or Codex leads (goal, plan, review, report) and hands tasks to dispatch.py, which sends code to Codex and, in Pro, overseas research and visual checks to tiered Gemini, Chinese research and copy to Volcengine and Bailian, and bulk jobs to Qwen Flash / DeepSeek. Every dispatch takes a snapshot first, moves deletes to a 14-day trash and is logged. Code written by one model is reviewed by another vendor."></a>
</p>

---

| Folder | What it is | Guide chapter |
|---|---|---|
| [`tongchou`](tongchou/) | Dual-lead orchestrator skill for Antigravity & Codex: one model leads, other models do the work | 我的 AI 使用方案 (My AI setup) |

More will be added here as the guide grows.

## tongchou: let one lead plan and review

With `tongchou` (统筹, "orchestrate"), either **Antigravity (`gemini-4-neon-high`)** or **Codex (`gpt-6.3-astra`)** owns the goal, the plan, review and the final report, and you can hand off between them mid-project via `.tongchou/`. The actual work goes to other models through one dispatcher: Codex writes code and English copy, tiered Gemini handles overseas research, screenshots and video blind reviews, Volcengine and Alibaba Bailian handle Chinese research and copywriting, and Qwen Flash / DeepSeek handle bulk text without wasting thinking tokens. When a model runs out of quota, the next one takes over.

Three things make it safe to hand work off:

- **Strict cross-vendor review.** Code written by one model is checked by a model from another company (`review --of <task>`), protected from accidental pin overrides, so the same blind spots don't grade their own work.
- **Recoverable deletes.** Each dispatch takes a snapshot first, `rm` goes to a 14-day trash, destructive git commands are refused, and `dispatch.py restore` rolls back.
- **Outcome-driven briefs & ledger.** Task briefs focus on verifiable outcomes, hard invariants and edge-case checks; two consecutive failures on the same assumption trigger a `--plan-only` rethink instead of blind retries. Every dispatch is logged and audited.

## What it looks like in use

Typed into Antigravity (`/tongchou`) or Codex (`$tongchou`) once the skill is in your skills folder. The instructions are in Chinese, but you can talk to it in any language.

```text
/tongchou You orchestrate. Add CSV export to the orders page:
plan it, send the coding to Codex, then have a different
vendor review the diff before you report back.
```

```text
/tongchou The last task deleted more files than expected.
Show me what the ledger flagged and restore anything
that shouldn't have gone.
```

The lead stays in the loop: it self-checks its model at startup, writes an outcome-driven task brief, reads the worker's report and audit, runs the tests itself and only then tells you it's done.

## How to use this repo

This repo is a reference, not an installer. `tongchou` encodes my own setup: which models I pay for, how I route work between them, what I refuse to let them do. It works best once you've made it yours.

1. **Read the guide chapter** [我的 AI 使用方案](https://ai.tianda.studio/guides/ai-practice/tongchou/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=howto-guide) for why it's set up this way.
2. **Read `tongchou/SKILL.md`** (in Chinese; ask your lead agent to walk you through it) and `tongchou/routing.yaml`, which decides who gets which kind of work.
3. **Copy or symlink it** into your skills folder (e.g. `~/.agents/skills/tongchou/` or `~/.claude/skills/tongchou/`) and change the routing to the models you actually have. `scripts/doctor.py` checks what's missing.

### Compatibility and requirements

- Dual-lead ready: **Antigravity** (`gemini-4-neon-high`, `/tongchou`) and **Codex** (`gpt-6.3-astra`, `$tongchou`), and compatible with Claude Code.
- **Why not Claude as the default lead?** Frequent account bans. This orchestration setup does not depend on a specific vendor—the lead only needs strong comprehension and the ability to dispatch tasks.
- Workers: at least one of [Codex CLI](https://github.com/openai/codex), Gemini via `agy`, or OpenAI-compatible pay-per-use APIs (Alibaba Bailian, Volcengine Ark, DeepSeek). Remove the ones you don't have from `routing.yaml`.
- Python 3.10+ with `pyyaml` and `requests`. Keys for pay-per-use models go in environment variables or `~/.config/workflows/keys.env` (`chmod 600`, overridable via `TONGCHOU_KEYS_FILE`).
- **Windows note:** Developed and verified on macOS; native Windows is not maintained. On Windows, symlinks, shell paths and the bash `shims/` wrappers (`rm` / `git`) may need adjustment—using **WSL2** is recommended.

## Free and Pro

| | Free | Pro |
|---|---|---|
| Dual-lead support (Antigravity / Codex) to plan, review and report; coding goes to Codex | ✓ | ✓ |
| Strict independent review by a different vendor (`review --of <task>`) | ✓ | ✓ |
| Outcome-driven task briefs, `--plan-only` exploration, `--input` files, attack-assumptions stop rule | ✓ | ✓ |
| Recoverable deletes: snapshot before each dispatch, `rm` to a 14-day trash, destructive git commands refused, `dispatch.py restore` | ✓ | ✓ |
| Ledger and audit: every dispatch logged, deletions and writes outside the project flagged | ✓ | ✓ |
| Route work by type to tiered Gemini (Hydrogen / Neon Medium / High) and domestic APIs (Volcengine, Bailian, DeepSeek) | | ✓ |
| Automatic fallback when a worker runs out of quota; switch pools, pin a worker to a task | | ✓ |
| Dispatch independent tasks in parallel (`dispatch.py batch`) | | ✓ |
| Tune routing from the ledger's rework rates and token usage (`dispatch.py stats`) | | ✓ |

The free and Pro editions share the same scripts; the Pro `SKILL.md` teaches the lead the full multi-worker routing workflow.

**Tianda Pro** is ¥99, paid once (WeChat Pay), and covers every skill in both repos, including future releases. Buy it and download the latest Pro edition from your account page at [ai.tianda.studio/me](https://ai.tianda.studio/me/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=pro-table).

## How this repo is made

This repo is generated, not edited by hand. On every release, a script in the private Pro repo builds the free edition from Pro and fails the release if anything looks like personal info or a secret. Each release is tagged with its version, listed in [CHANGELOG.md](CHANGELOG.md) skill by skill, and published as a [GitHub Release](https://github.com/indie-dev-kevin/ai-practice/releases); watch the repo for releases to get notified. Each skill folder has its own README with its recent changes. Issues and pull requests are welcome here; fixes are made upstream and arrive with the next release.

## Related

- [indie-dev-kevin/build-software](https://github.com/indie-dev-kevin/build-software): companion repo for the guide *Building maintainable software with AI*, with skills for spec, design, build and client acceptance. Its `zhixing` (build) dispatches coding through `tongchou`.
- [tianda.studio](https://tianda.studio/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=related): who made these, and how to reach me.

## License

[MIT](LICENSE)
