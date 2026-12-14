# Hi, I'm Du Lei (杜雷)

**高级测试工程师 · AI 应用评测 / Vibe Testing 测试工程化 / 多端质量负责人 | Senior QA Engineer**  
`Beijing, China` · [Personal Site (1dulei.github.io)](https://1dulei.github.io) · [Email](mailto:a1437699690@163.com) · `6+ Years in Multi-Platform QA`

> **务实防漏测 · 低维护巡检 · 明确边界与局限。**  
> 6 年+ 多端软件质量保障与 AI 应用测试实战（**龙湖集团 → 红本科技**）：独立负责多端（Android 平板 / 微信小程序 / 双 Web 后台 / 服务端）100+ 版本平稳交付（0 起少儿内容合规与资损级重大事故）、沉淀 300+ 条教育问答与 AI 生图评测用例（上线前拦截 20+ 次退化）并完成内部 MCP 工具服务验收；日常用 `Codex / Antigravity` 落地 Vibe Testing。以下三个仓库均基于日常测试痛点脱敏后独立实现的个人开源工具，不含任何公司代码或数据。

---

### Personal Open-Source QA Tools

| Repository | Focus | What Problem It Solves | Status & Verification |
| :--- | :--- | :--- | :--- |
| **[EvalGate](https://github.com/1dulei/evalgate)** | **大模型功能上线评测与红队检查** | 面向教育问答助手与 AI 生图等场景（脱敏示例），提供确定性断言、可选 `llm_judge` 逻辑矛盾复核、按「泄露优先于拒绝」顺序判定的红队检查与版本对比（`evalgate diff`）。 | `11 项单测（含 6 条自查 bug 回归）` · 含设计取舍与已知局限 |
| **[SpecGate](https://github.com/1dulei/specgate)** | **提测前 PRD 契约与 Diff 风险检查** | 从需求文档提取带 SHA-256 摘要的非可执行测试契约；11 条规则同时检查 diff 新增行与删除行（含删除权限/事务注解、多行空 catch、离线覆盖等），每条带 `file:line`。 | `10 例评测（4 种子全过 / 6 难例 3 过）` · 盲区透明记录 |
| **[TracePilot](https://github.com/1dulei/tracepilot)** | **浏览器流程巡检 + 后台被动接口检查** | 用例只写可见业务文字，采用「语义定位优先 + 组件兼容降级」并接管 `window.open` 新页签；后台被动检查敏感字段泄露、`localStorage` 明文密码与 HTTP 200 假成功（可配置）。 | `7 项测试（5 守卫单测 + E2E + 契约衔接）` · 输出截图证据报告 |

---

### Core QA Stack

- **AI 功能测试与 Vibe Testing**：问答助手准确性与合规验收 · AI 生图敏感词过滤 · MCP 工具权限与写操作二次确认测试 · `Codex / Antigravity` 辅助测试提效与 AI 脚本假断言审查
- **多端测试与左移**：Android 双代学习平板 / 微信小程序 / 双 Web 后台 / 服务端测试交付 · 状态流转梳理 · 提测代码 Diff 浏览与公共页面多分支防漏
- **接口、数据与代码辅助排障**：RESTful 接口测试（双账号越权/幂等/假 200） · `Charles / Mitmproxy` 抓包弱网模拟 · `MySQL / Redis` 落库核查 · 结合前后端代码辅助定位疑难问题
- **自动化巡检与工具**：`Python 3.11` · `Playwright` · `Pytest` · 后台被动接口检查 · `Linux` 日志排查 · `GitHub Actions` CI 集成
