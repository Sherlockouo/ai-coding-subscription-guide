# Claude Code 5 小时滚动窗口与周度限额省额度实操

## 核心计费逻辑

Claude Code 的消耗不是按消息条数，而是按 **单次请求的累计输入上下文 Token × 模型倍率** 计入 5 小时滚动窗口与周度上限。

## 5 条高收益省额度习惯

1. **按子任务及时 `/compact` 或 `/clear`**：避免在一个 120k+ Token 的旧会话里继续做小修改。
2. **配置 `.claudeignore`**：屏蔽 `node_modules`、`dist`、`coverage`、大型日志与静态资源目录。
3. **模型分岗**：日常读代码与写单测用 Sonnet；仅在复杂架构决策或卡壳 Debug 时切 Opus。
4. **精准指路**：提问时直接给出目标文件路径与函数名，减少盲目全库扫描。
5. **算清回本临界点**：如果每周编码 > 15 小时且频繁撞线，使用 [AI 订阅成本计算器](https://gravity.cheesecat.app/tools/ai-cost-calculator?utm_source=github&utm_medium=readme&utm_campaign=202612_w1_backlink) 对比按量 API 与 Max 5x/20x。

更多细节见在线完整版：[Claude Code 额度机制完整指南](https://gravity.cheesecat.app/blog/claude-code-usage-limits-guide?utm_source=github&utm_medium=readme&utm_campaign=202612_w1_backlink)。
