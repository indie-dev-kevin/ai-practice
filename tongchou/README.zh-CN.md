<p align="right"><a href="./README.md">English</a> · <strong>简体中文</strong></p>

# tongchou · 统筹

兼容 **Antigravity（Gemini 4 Neon High）** 与 **Codex（GPT-6.3 Astra）** 双主控的统筹 Skill（同样兼容 Claude Code）。主控负责目标、计划、复核和给你的汇报，具体的活通过一个派活脚本交给别的模型。免费版里，代码派给 Codex，每次改动都由另一家公司的模型复核。

属于 [ai-practice](../README.zh-CN.md)。[build-software](https://github.com/indie-dev-kevin/build-software) 里的 `zhixing` 也通过它派代码任务。

## 什么时候用

- 想让强主控模型（Antigravity `gemini-4-neon-high` 或 Codex `gpt-6.3-astra`）只做计划和把关，把执行交给更擅长或性价比更高的模型。
- 希望派出去的活能撤回、可核验：每次派活前留快照，删除进回收站，结果驱动任务书，严格跨家复核，每个执行者做了什么都记账。

## 用起来是什么样

```text
/tongchou 你来统筹。给订单页加 CSV 导出：先出计划，
代码派给 Codex，改完让另一家模型复核 diff，再向我汇报。
```

一轮的走法：主控先自检模型、写目标卡和计划（放在项目的 `.tongchou/`）→ 写结果驱动任务书 → 派出去（支持 `--plan-only`、`--input`、`--no-thinking`）→ 看执行者的报告和审计 → 自己跑测试 → 把 diff 交给跨家独立复核 → 最后才汇报。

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

要 Python 3.10+、`pyyaml` 和 `requests`，以及至少一个执行者：[Codex CLI](https://github.com/openai/codex)、通过 `agy` 用 Gemini，或国内按量 API（阿里百炼、火山方舟、DeepSeek）。主控默认不用 Claude 是因为太容易被封号，统筹模式只需要一个理解力强、能派活的模型即可。脚本在 macOS 下验证、暂不做原生 Windows 适配，Windows 用户建议使用 WSL2（软链接、路径与 `shims/` 的 bash 脚本可能需要自行适配）。

## 免费版和 Pro

免费版覆盖主线：双主控计划与交接、代码派给 Codex、严格换一家复核、结果驱动任务书与连败两次先攻前提、删除可恢复、账本和审计。Pro 加上：按性价比分给多个执行者（Gemini 分档做海外调研/看截图/视频盲评，火山方舟和阿里百炼跑中文调研与中文文案，Qwen Flash / DeepSeek 关思考跑大批量文本）、额度用完自动换人、批量并行派活、点名执行者、看账本调分工。添达 Pro 一次 ¥99：[ai.tianda.studio/me](https://ai.tianda.studio/me/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=skill-tongchou-pro-zh)。

## 最近更新

**v2026.12.22.2** · 2026-12-22

- 升级为 Antigravity（Gemini 4 Neon High）与 Codex（GPT-6.3 Astra）双主控兼容，支持开工模型自检与跨主控无缝交接。
- 任务书升级为结果驱动模板（目标与结果、必读上下文、硬不变量、边界反例验收），新增条件 10x–100x 方案探索与“攻击前提”连续两次失败停改机制；独立复核增加量化优化同条件核验。
- 派活脚本新增 --input 参考文件预检与跨类型兜底、--no-thinking 开关；加固跨家复核防点名覆盖、batch 并发与只读护栏，修复只读/方案记录对验收与账本统计的干扰。
- **Pro** · 按性价比重分多模型路由：Gemini 视觉常规审查降档到 Hydrogen、海外调研与视频盲评用 Neon Medium；全面接入火山方舟、阿里百炼与 DeepSeek，覆盖中文调研、中文文案与关思考模式的大批量文本处理。

**v2026.12.14** · 2026-12-14

- 复核自动换另一家模型，不让写代码的模型复核自己。
- 新增干净复核说明和 Codex 配置示例。

完整记录：[CHANGELOG.zh-CN.md](../CHANGELOG.zh-CN.md)

## 延伸阅读

- 出自指南章节：[我的 AI 使用方案](https://ai.tianda.studio/guides/ai-practice/tongchou/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=skill-tongchou-guide-zh)
- 怎么改成适合你自己的：[怎么用这个仓库](../README.zh-CN.md#怎么用这个仓库)
