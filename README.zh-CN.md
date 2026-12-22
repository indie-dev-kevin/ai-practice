<p align="right"><a href="./README.md">English</a> · <strong>简体中文</strong></p>

# AI 最佳使用实践

[![Stars](https://img.shields.io/github/stars/indie-dev-kevin/ai-practice?style=flat-square&color=FF6B5B&labelColor=0D1030)](https://github.com/indie-dev-kevin/ai-practice) [![Version](https://img.shields.io/github/v/tag/indie-dev-kevin/ai-practice?sort=date&style=flat-square&label=version&color=A5B4FC&labelColor=0D1030)](https://github.com/indie-dev-kevin/ai-practice/tags) [![License: MIT](https://img.shields.io/badge/license-MIT-8B8496?style=flat-square&labelColor=0D1030)](LICENSE) [![指南](https://img.shields.io/badge/%E6%8C%87%E5%8D%97-ai.tianda.studio-5EEAD4?style=flat-square&labelColor=0D1030)](https://ai.tianda.studio/guides/ai-practice/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=badge-guide-zh)

指南《AI 最佳使用实践》背后的工具：用哪个 AI、怎么用、花多少钱，随我自己的用法一起更新。第一个是 **`tongchou`**，我每天在用的统筹 Skill：**Antigravity（Gemini 4 Neon High）** 或 **Codex（GPT-6.3 Astra）** 负责目标、计划和复核，活交给别的模型干。放在这里给你参考和学习，挑适合你自己配置的部分拿走。

**[看指南 →](https://ai.tianda.studio/guides/ai-practice/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=hero-cta-guide-zh)** · **[tongchou](#tongchou一个主控负责想和验别的模型干活)** · **[用起来是什么样](#用起来是什么样)** · **[怎么用这个仓库](#怎么用这个仓库)** · **[免费版和 Pro](#免费版和-pro)** · **[更新记录](CHANGELOG.zh-CN.md)**

<p align="center">
  <a href="https://ai.tianda.studio/guides/ai-practice/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=hero-image-zh"><img src="./assets/readme/hero.zh.webp" width="100%" alt="tongchou 怎么派活：Antigravity 或 Codex 双主控统筹（目标、计划、复核、汇报），把任务交给 dispatch.py；代码派给 Codex，Pro 版里海外调研与看图走 Gemini 分档、中文调研和文案走火山方舟与阿里百炼、大批量文本走 Qwen Flash / DeepSeek。每次派活先存快照，删除进 14 天回收站，全部记账。一个模型写的代码由另一家的模型复核。"></a>
</p>

---

| 目录 | 是什么 | 指南章节 |
|---|---|---|
| [`tongchou`](tongchou/) | 兼容 Antigravity 与 Codex 的双主控统筹 Skill：一个统筹，别的模型干活 | 我的 AI 使用方案 |

指南写到哪，这里就加到哪。

## tongchou：一个主控负责想和验，别的模型干活

用 `tongchou`，**Antigravity（`gemini-4-neon-high`）** 或 **Codex（`gpt-6.3-astra`）** 任选一边当统筹，负责目标、计划、复核和最后的汇报，同一项目还可以通过 `.tongchou/` 随时跨主控无缝接力。具体的活通过一个派活入口交给别的模型：Codex 写代码和英文文案，Gemini 按档位做海外调研、看截图和视频盲评，火山方舟和阿里百炼跑中文调研与中文文案，Qwen Flash / DeepSeek 关思考模式跑大批量文本。一个模型额度用完，下一个自动接上。

敢把活放出去，靠这三条：

- **严格换一家复核。** 一个模型写的代码，由另一家公司的模型检查（`review --of <任务>`），默认不受点名覆盖，不让同一套盲区给自己打分。
- **删除可恢复。** 每次派活先存快照，`rm` 进 14 天回收站，危险的 git 命令直接拒绝，`dispatch.py restore` 一键回滚。
- **结果驱动与账本审计。** 任务书只写清目标、必读上下文、硬不变量和边界反例验收；同一技术前提连续两次失败先停改、用 `--plan-only` 验前提再返工。每次派活都记账并审计。

## 用起来是什么样

把 Skill 放进技能目录后，在 Antigravity（`/tongchou`）或 Codex（`$tongchou`）里这样说：

```text
/tongchou 你来统筹。给订单页加导出 CSV：先定计划，代码派给 Codex，
改完让另一家的模型复核 diff，再向我汇报。
```

```text
/tongchou 上一个任务删的文件比预期多。
把账本里标出来的列给我看，不该删的恢复回来。
```

主控全程在场：开工先自检模型、写结果驱动任务书、看执行者的报告和审计、自己跑测试，确认过了才告诉你做完了。

## 怎么用这个仓库

这是一份参考，不是安装包。`tongchou` 是按我自己的配置写的：买了哪些模型、活怎么分、哪些事坚决不让它们做。改成你自己的才最好用。

1. **先看指南章节**[我的 AI 使用方案](https://ai.tianda.studio/guides/ai-practice/tongchou/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=howto-guide-zh)，弄清为什么这么配。
2. **再读 `tongchou/SKILL.md`** 和 `tongchou/routing.yaml`，后者决定什么活派给谁。
3. **复制或软链接**到你自己的技能目录（如 `~/.agents/skills/tongchou/` 或 `~/.claude/skills/tongchou/`），把分工改成你手上真有的模型。`scripts/doctor.py` 会检查还缺什么。

### 兼容性和依赖

- 双主控兼容：**Antigravity**（`gemini-4-neon-high`，`/tongchou`）和 **Codex**（`gpt-6.3-astra`，`$tongchou`），同样兼容 Claude Code。
- **为什么主控不用 Claude？** 因为账号风控太严、太容易被封号。这套统筹方式不绑定特定厂商，主控只需要一个理解力强、能派活的模型即可。
- 执行者：[Codex CLI](https://github.com/openai/codex)、通过 `agy` 调用的 Gemini、以及国内按量 API（阿里百炼、火山方舟、DeepSeek），至少配一个。没有的从 `routing.yaml` 里删掉。
- Python 3.10+，装 `pyyaml` 和 `requests`。按量付费模型的密钥放环境变量或 `~/.config/workflows/keys.env`（`chmod 600`，可用 `TONGCHOU_KEYS_FILE` 指定路径）。
- **Windows 电脑提示**：本套脚本在 macOS 下开发验证，暂不做原生 Windows 适配。Windows 上可能遇到软链接、路径写法及 `shims/` 里 bash 回收站包装脚本的差异，建议直接放在 **WSL2** 里运行或自行适配。

## 免费版和 Pro

| | 免费版 | Pro |
|---|---|---|
| Antigravity / Codex 双主控定计划、复核、汇报；代码派给 Codex | ✓ | ✓ |
| 严格换一家复核（`review --of <任务>`，不受点名覆盖） | ✓ | ✓ |
| 结果驱动任务书、`--plan-only` 先交方案、`--input` 附带参考文件、连败两次先攻前提 | ✓ | ✓ |
| 删除可恢复：每次派活先存快照，`rm` 进 14 天回收站，危险 git 命令拒绝，`dispatch.py restore` | ✓ | ✓ |
| 账本和审计：每次派活都记录，删文件和写到项目外的标出来 | ✓ | ✓ |
| 按活的性质分给多个执行者（Gemini 分档看图/海外调研、火山方舟中文调研、百炼中文文案、Qwen Flash / DeepSeek 批量文本） | | ✓ |
| 执行者额度用完自动换下一个；切换执行者池，给任务点名执行者 | | ✓ |
| 互不依赖的任务并行派（`dispatch.py batch`） | | ✓ |
| 按账本里的返工率和 token 用量调整分工（`dispatch.py stats`） | | ✓ |

免费版和 Pro 的脚本是同一套，Pro 的 `SKILL.md` 多教了主控怎么按性价比调动多个执行者。

**添达 Pro**：¥99，一次付清（微信支付），两个仓库的全部 Skill 都包含，以后的新版本也包含。在 [ai.tianda.studio/me](https://ai.tianda.studio/me/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=pro-table-zh) 开通，开通后在同一页下载最新的 Pro 版。

## 这个仓库是怎么来的

这个仓库是生成的，不手工修改。每次发版时，私有 Pro 仓库里的脚本从 Pro 版生成免费版，出现像个人信息、密钥的内容，发版直接失败。每次发版都打上版本标签，按 Skill 写进 [CHANGELOG.zh-CN.md](CHANGELOG.zh-CN.md)，并发布成 [GitHub Release](https://github.com/indie-dev-kevin/ai-practice/releases)；在仓库右上角 Watch 里勾上 Releases 就能收到通知。每个 Skill 文件夹里有自己的说明和最近更新。欢迎在这里提 Issue 和 PR，修改在上游做，随下一次发版同步过来。

## 相关

- [indie-dev-kevin/build-software](https://github.com/indie-dev-kevin/build-software)：《用 AI 从零开发一个可长期维护的软件项目》的配套仓库，有需求拆解、设计、执行、验收四个 Skill；其中 `zhixing`（执行）通过 `tongchou` 派活。
- [tianda.studio](https://tianda.studio/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=related-zh)：作者是谁、怎么联系。

## 许可

[MIT](LICENSE)
