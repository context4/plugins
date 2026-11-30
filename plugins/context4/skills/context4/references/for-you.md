# Personal agent

MCP: `https://ctx4.me/mcp`. [Console and accounts](https://ctx4.me/integrations).

Keep two authorizations distinct: AI client → Context4, and Context4 → provider account. A skill is workflow guidance, not either grant. Connect only the service the task needs; preserve existing eligible connections. When several accounts are available, ask which one is intended.

Discover the service and action, obtain exact schemas, inspect connections, show a returned Connect Link if needed, wait for confirmed readiness, then execute. Match the current endpoint inventory. Unified uses the context4_* search, account and execution tools; legacy may offer CONTEXT4_* tools. Only use COMPOSIO aliases if the actual session lists them. Do not call unsupported workbench/bash because another product documents those names.

For setup, perform one permitted read. A successful empty result proves that particular read works but does not mean records exist. No permitted read means explain the limit; never create a record as a test. Explain revoke/remove options when asked; removing a provider account and revoking the MCP grant are separate actions.

On a workspace change, rediscover skills, accounts and tool schemas before acting.
