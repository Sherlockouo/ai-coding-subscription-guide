# 2026 AI Coding 订阅选型、成本测算与地区排障开源手册

> 面向全职开发者、独立开发者与小团队的实战笔记：对比 **Claude Code / OpenAI Codex / Cursor / Gemini / Grok** 的真实工程体验、额度计费机制、按量 API vs 包月账单临界点，以及主流 AI 平台地区可用性排查方法。

## 免费在线实用工具（免登录 · 无广告）

- **AI 地区与网络环境一键自检**：[https://gravity.cheesecat.app/tools/network-check](https://gravity.cheesecat.app/tools/network-check?utm_source=github&utm_medium=readme&utm_campaign=202612_w1_backlink)
  - 基于 Cloudflare 边缘节点实时回显当前出口国家、CF PoP 与脱敏 IP（不记录明文 IP），一键核对 OpenAI / Anthropic / Google Gemini & Antigravity / xAI 四大平台兼容性，支持一键复制纯文本排障报告。
- **AI 订阅与按量 API 成本对比计算器**：[https://gravity.cheesecat.app/tools/ai-cost-calculator](https://gravity.cheesecat.app/tools/ai-cost-calculator?utm_source=github&utm_medium=readme&utm_campaign=202612_w1_backlink)
  - 输入每日任务数、每周 AI 编程时长、预估月 API 消耗与个人时薪，自动对比按量 API 中转、ChatGPT Plus/Pro 5x/10x、Claude Pro/Max 5x/20x 与 Gemini Ultra 的月成本和回本工时。
- **30 秒 AI 模型选型匹配器**：[https://gravity.cheesecat.app/tutorial](https://gravity.cheesecat.app/tutorial?utm_source=github&utm_medium=readme&utm_campaign=202612_w1_backlink)

---

## 一、2026 主流 AI 编程工具快速选型矩阵

| 开发者画像 | 推荐主力组合 | 关键原因 | 参考月预算区间 |
| :--- | :--- | :--- | :--- |
| 轻度日常（每周编程 < 5h） | ChatGPT Plus 或 Gemini AI Pro | 覆盖日常问答、查文档、轻度写脚本，性价比最高 | ¥140 – ¥158/月 |
| 重度全职编码（15–30h/周） | Claude Code（Max 5x）+ Cursor | 跨文件重构理解力强，避免按量 API 动辄破千的上下文账单焦虑 | ¥900/月档 |
| 多任务/科研/高并发代理 | ChatGPT Pro 5x / 10x + Codex 额度包 | 高配深度推理 + 异步后台修 Bug 与跑单测 | ¥750 – ¥1,400/月 |
| 多模态/长文档/大云盘需求 | Gemini AI Pro / Ultra（含 2TB–30TB） | 超长上下文 + NotebookLM Plus + Google One 空间 | ¥140 – ¥1,400/月 |
| 偶发高峰调用 | 按量 API 中转 | 用多少付多少，适合月消耗稳定在 $20 以下的间歇用户 | 按量计费 |

---

## 二、专题实操笔记（本仓库文档）

1. [Claude Code 5 小时滚动窗口与周度限额省额度实操](./docs/claude-code-usage-limits.md)
2. [Codex vs Claude Code vs Cursor 2026 工程横评](./docs/codex-vs-claude-code-cursor.md)
3. [ChatGPT / Claude / Gemini / Grok 锁区与账号风控排查清单](./docs/ai-region-troubleshooting.md)

---

## 三、延伸在线指南与 RSS 订阅

- 全站深度指南索引：[Gravity Pass AI 博客指南（16 篇）](https://gravity.cheesecat.app/blog?utm_source=github&utm_medium=readme&utm_campaign=202612_w1_backlink)
- RSS 2.0 订阅源：`https://gravity.cheesecat.app/rss.xml`
- LLM/Agent 结构化索引：`https://gravity.cheesecat.app/llms.txt`

## License

MIT — 欢迎 PR 补充各国节点实测兼容数据与省额度工程技巧。
