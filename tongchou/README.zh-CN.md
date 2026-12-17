<p align="right"><a href="./README.md">English</a> · <strong>简体中文</strong></p>

# tongchou · 统筹

给 Claude Code 用的统筹 Skill。Claude 负责目标、计划、复核和给你的汇报，具体的活通过一个派活脚本交给别的模型。免费版里，代码派给 Codex，每次改动都由另一家公司的模型复核。

属于 [ai-practice](../README.zh-CN.md)。[build-software](https://github.com/indie-dev-kevin/build-software) 里的 `zhixing` 也通过它派代码任务。

## 什么时候用

- 想让 Claude 只做计划和把关，代码交给更便宜或更擅长的模型写。
- 希望派出去的活能撤回：每次派活前留快照，删除进回收站，每个执行者做了什么都记账。

## 用起来是什么样

```text
/tongchou 你来统筹。给订单页加 CSV 导出：先出计划，
代码派给 Codex，改完让另一家模型复核 diff，再向我汇报。
```

一轮的走法：Claude 写目标卡和计划（放在项目的 `.tongchou/`）→ 写任务书 → 派出去 → 看执行者的报告和审计 → 自己跑测试 → 把 diff 交给独立复核 → 最后才汇报。

## 文件夹里有什么

| 路径 | 是什么 |
|---|---|
| `SKILL.md` | 一轮怎么走、谁做什么、安全规矩 |
| `routing.yaml` | 哪类活交给哪个执行者 |
| `scripts/dispatch.py` | 派活脚本：把任务书交给执行者，记录结果 |
| `scripts/restore.py` | 派活前留快照、14 天回收站、一键恢复 |
| `scripts/audit.py` | 读执行者的事件日志，标出删除和项目目录外的写入 |
| `scripts/doctor.py` | 体检执行者、模型、密钥和路由配置（`--ping` 真发一句试） |
| `scripts/init.py` | 在项目里建 `.tongchou/`：目标卡、计划、进度 |
| `shims/` | 把删除移进回收站的 `rm`，拦住会丢内容的命令的 `git` |
| `clean-qa.md` | 独立复核者的任务书：全新上下文、默认怀疑、只认自己跑出来的证据 |
| `codex-operator.example.toml` | 无人值守运行的 Codex 配置示例 |
| `templates/`、`tests/` | 目标、计划、进度、任务书模板；测试 |

要 Python 3.10+、`pyyaml` 和 `requests`，以及至少一个执行者：[Codex CLI](https://github.com/openai/codex)、Claude Code（`claude -p`）或通过 `agy` 用 Gemini。

## 免费版和 Pro

免费版覆盖主线：代码派给 Codex、换一家复核、删除可恢复、账本和审计。Pro 加上：按活的性质分给多个执行者（调研和看图给 Gemini，文案给 Claude 无头模式，批量小活给便宜模型）、额度用完自动换人、批量并行派活、点名执行者、看账本调分工。添达 Pro 一次 ¥9.9：[ai.tianda.studio/me](https://ai.tianda.studio/me/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=skill-tongchou-pro-zh)。

## 最近更新

**v2026.12.14** · 2026-12-14

- 复核自动换另一家模型，不让写代码的模型复核自己。
- 新增干净复核说明和 Codex 配置示例。

完整记录：[CHANGELOG.zh-CN.md](../CHANGELOG.zh-CN.md)

## 延伸阅读

- 出自指南章节：[我的 AI 使用方案](https://ai.tianda.studio/guides/ai-practice/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=skill-tongchou-guide-zh)
- 怎么改成适合你自己的：[怎么用这个仓库](../README.zh-CN.md#怎么用这个仓库)
