<p align="right"><strong>English</strong> · <a href="./CHANGELOG.zh-CN.md">简体中文</a></p>

# Changelog

What changed in each release, newest first. Items marked **Pro** are only in the Pro edition ([Tianda Pro](https://ai.tianda.studio/me/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=changelog-pro)); everything else is in this repo too.

## v2026.12.22.3 · 2026-12-22

Added notes in public READMEs explaining why Claude is not the default lead (account ban risk; any strong model that can dispatch works) and noting Windows users should use WSL2 or adapt symlinks/shims.

## v2026.12.22.2 · 2026-12-22

**`tongchou` · orchestrate**

- Upgraded to dual-lead orchestration compatible with both Antigravity (Gemini 4 Neon High) and Codex (GPT-6.3 Astra), with startup model self-check and seamless handoff.
- Upgraded the task brief to an outcome-driven template (results, focused context, hard invariants, edge-case acceptance), added conditional 10x–100x plan-only exploration and an attack-assumptions stop rule after two consecutive failures, and added same-baseline verification to independent review.
- Added --input reference file pre-checks with cross-type fallback and --no-thinking to dispatch.py, protected cross-vendor reviews from accidental pin overrides, tightened batch concurrency/read-only guards, and fixed ledger/verdict tracking for read-only and plan-only runs.
- **Pro** · Re-tiered multi-model routing for cost efficiency—Gemini Hydrogen for routine visual checks and Neon Medium for overseas research and video reviews, plus Volcengine, Alibaba Bailian and DeepSeek for Chinese research, copywriting and no-thinking bulk text jobs.

## v2026.12.20 · 2026-12-20

Updated the Tianda Pro price in public repository READMEs to ¥99.

## v2026.12.19.2 · 2026-12-19

Fixed broken links in the public documentation and added checks for packaged links, anchors and HTML assets in both editions.

## v2026.12.19 · 2026-12-19

Nothing changed in this repo's skills.

## v2026.12.17 · 2026-12-17

Each skill now has its own overview and change history. Every skill folder on GitHub has an English and a Chinese README, each repo has a changelog, and every release gets a GitHub Release page. The ai.tianda.studio pack list and account page show what changed per skill.

## v2026.12.16 · 2026-12-16

Public READMEs redone: English and Chinese versions, a hero image, example prompts and Pro pricing. The public repos are now tagged with each version. No change to the skills.

## v2026.12.14 · 2026-12-14

First release: Pro members download the full bundle or single skills from their account page on ai.tianda.studio; the free edition is split into two public repos, one per guide.

**`tongchou` · orchestrate**

- Reviews now go to a model from a different vendor automatically, so the model that wrote the code never reviews itself.
- Added the clean-review brief and an example Codex configuration.
