# 主流 AI 平台地区可用性排查清单

1. **先测出口再登录**：使用免登录 [AI 地区与网络自检](https://gravity.cheesecat.app/tools/network-check?utm_source=github&utm_medium=readme&utm_campaign=202612_w1_backlink) 确认出口位于 `US / JP / SG / GB / TW` 等支持区，切勿在 `HK / MO / CN` 出口下登录 Claude 或 Gemini。
2. **固定单一低风控地区**：避免早美午日夜新频繁跳区触发异常登录拦截。
3. **核对 Google 付款资料**：若 Gemini 家庭组报「不在同一国家/地区」，先排查 `pay.google.com` 是否残留旧区付款资料与 12 个月换组冷却期。

延伸排障文章：
- [Claude 防封号与风控排查指南](https://gravity.cheesecat.app/blog/claude-account-ban-prevention?utm_source=github&utm_medium=readme&utm_campaign=202612_w1_backlink)
- [Google Antigravity 地区限制排查与解决](https://gravity.cheesecat.app/blog/google-antigravity-region-fix?utm_source=github&utm_medium=readme&utm_campaign=202612_w1_backlink)
- [Gemini 家庭组不在同一国家/地区解决步骤](https://gravity.cheesecat.app/blog/gemini-family-group-region-error?utm_source=github&utm_medium=readme&utm_campaign=202612_w1_backlink)
