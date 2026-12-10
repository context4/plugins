# Client routing

Load one row, not all clients:

| Host | MCP / plugin setup | Skill installation |
| --- | --- | --- |
| ChatGPT | [ChatGPT](@@CONTEXT4_DOCS_ORIGIN@@/docs/connect-chatgpt.md) | [ChatGPT skills](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills-chatgpt.md) |
| Claude web / desktop | [Claude](@@CONTEXT4_DOCS_ORIGIN@@/docs/connect-claude.md) | [Claude skills](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills-claude.md) |
| Codex | [Codex](@@CONTEXT4_DOCS_ORIGIN@@/docs/connect-codex.md) | [Codex skills](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills-codex.md) |
| Claude Code | [Claude Code](@@CONTEXT4_DOCS_ORIGIN@@/docs/connect-claude-code.md) | [Claude Code skills](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills-claude-code.md) |
| Cursor / Antigravity / other MCP clients | Streamable HTTP `@@CONTEXT4_MCP_URL@@` with browser OAuth | Install `context4` + `context4-setup` via CLI. Cursor: `--agent cursor`. Antigravity: `--dir .agents/skills`. |
| Hermes | [Hermes](@@CONTEXT4_DOCS_ORIGIN@@/docs/connect-hermes.md) | [Hermes skills](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills-hermes.md) |
| OpenClaw | [OpenClaw](@@CONTEXT4_DOCS_ORIGIN@@/docs/connect-openclaw.md) | [OpenClaw skills](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills-openclaw.md) |

For Codex and Claude Code, the GitHub marketplace plugin bundles MCP and both skills (`context4`, `context4-setup`) for the public endpoint. For other endpoints use direct MCP and deployment-bound skill files. ChatGPT custom MCP apps connect via OAuth without local Codex skill files; Claude hosted ZIP upload differs from Claude Code.
