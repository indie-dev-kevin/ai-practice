<p align="right"><a href="./CHANGELOG.md">English</a> · <strong>简体中文</strong></p>

# 更新记录

每个版本改了什么，新的在上面。标 **Pro** 的只在 Pro 版里有（[添达 Pro](https://ai.tianda.studio/me/?utm_source=github&utm_medium=readme&utm_campaign=ai-practice&utm_content=changelog-pro-zh)），其余这个仓库里都有。

## v2026.12.22.2 · 2026-12-22

**`tongchou` · 统筹**

- 升级为 Antigravity（Gemini 4 Neon High）与 Codex（GPT-6.3 Astra）双主控兼容，支持开工模型自检与跨主控无缝交接。
- 任务书升级为结果驱动模板（目标与结果、必读上下文、硬不变量、边界反例验收），新增条件 10x–100x 方案探索与“攻击前提”连续两次失败停改机制；独立复核增加量化优化同条件核验。
- 派活脚本新增 --input 参考文件预检与跨类型兜底、--no-thinking 开关；加固跨家复核防点名覆盖、batch 并发与只读护栏，修复只读/方案记录对验收与账本统计的干扰。
- **Pro** · 按性价比重分多模型路由：Gemini 视觉常规审查降档到 Hydrogen、海外调研与视频盲评用 Neon Medium；全面接入火山方舟、阿里百炼与 DeepSeek，覆盖中文调研、中文文案与关思考模式的大批量文本处理。

## v2026.12.20 · 2026-12-20

同步公开仓库说明中的添达 Pro 价格为最新价格（¥99）。

## v2026.12.19.2 · 2026-12-19

修复公开说明的失效链接，发版增加免费版和 Pro 版包内链接、锚点与 HTML 资源检查。

## v2026.12.19 · 2026-12-19

这个仓库里的 Skill 没有变化。

## v2026.12.17 · 2026-12-17

每个 Skill 有了自己的说明页和更新记录：GitHub 上每个 Skill 文件夹都有中英文说明，仓库有更新记录，每次发版生成 GitHub Release；网站工具包和「我的」页按 Skill 显示改了什么。

## v2026.12.16 · 2026-12-16

公开仓库 README 改版：中英文两版、首图、用法示例、Pro 价格；公开仓库开始打版本标签。Skill 内容没变。

## v2026.12.14 · 2026-12-14

第一次发版：Pro 会员在 ai.tianda.studio「我的」页下载整包或单个 Skill，免费版按指南分到两个公开仓库。

**`tongchou` · 统筹**

- 复核自动换另一家模型，不让写代码的模型复核自己。
- 新增干净复核说明和 Codex 配置示例。
