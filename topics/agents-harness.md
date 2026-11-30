# Agent 与 Harness

跟踪工具调用、多 Agent 协作、自主编程、长时任务、Agent 运行时、上下文管理、记忆、沙箱、评估与可靠性工程。

重点判断：演示任务与真实工作流差异；成功率、人工接管率、任务耗时、Token/调用成本、可复现性和安全边界。

| 日期 | 项目/机构 | 进展 | 证据与来源 |
|---|---|---|---|

## 2026-W48 更新

| 日期 | 项目/机构 | 进展 | 证据与来源 |
|---|---|---|---|
| 2026-11-23 | Anthropic Claude Ship | Code Review、PR Steward、Claude Approvals 串联 PR 审查、修复和策略审批；后两项 Beta | [Claude Ship](https://claude.com/resources/articles/introducing-claude-ship) |
| 2026-11-24 | Anthropic / MCP | Skills over MCP 公测；Tasks 与 Elicitation 在 Claude 产品 GA；支持按需加载技能、后台长任务和中途请求用户输入 | [官方说明](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) |
| 2026-11-23 | Meta Muse | 英国开放跨应用个人 Agent，增加审批、权限管理、记忆与操作记录 | [Meta](https://about.fb.com/news/2026/11/muse-now-available-in-the-uk-muse-does-the-work-you-stay-in-control/) |

工程观察：Agent 工作流从单次工具调用转向有状态异步任务、领域技能、策略审批、审计和回滚。