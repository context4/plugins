# Client routing

Load one pair, not all clients:

| Host | MCP/plugin setup | Skill installation |
| --- | --- | --- |
| ChatGPT | [ChatGPT](@@CONTEXT4_DOCS_ORIGIN@@/docs/connect-chatgpt.md) | [ChatGPT skills](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills-chatgpt.md) |
| Claude web/desktop | [Claude](@@CONTEXT4_DOCS_ORIGIN@@/docs/connect-claude.md) | [Claude skills](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills-claude.md) |
| Codex | [Codex](@@CONTEXT4_DOCS_ORIGIN@@/docs/connect-codex.md) | [Codex skills](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills-codex.md) |
| Claude Code | [Claude Code](@@CONTEXT4_DOCS_ORIGIN@@/docs/connect-claude-code.md) | [Claude Code skills](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills-claude-code.md) |
| Hermes | [Hermes](@@CONTEXT4_DOCS_ORIGIN@@/docs/connect-hermes.md) | [Hermes skills](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills-hermes.md) |
| OpenClaw | [OpenClaw](@@CONTEXT4_DOCS_ORIGIN@@/docs/connect-openclaw.md) | [OpenClaw skills](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills-openclaw.md) |

For Codex and Claude Code, the GitHub marketplace plugin includes MCP and skills for the public endpoint. At other endpoints use direct MCP and the deployment-bound skill files. ChatGPT custom MCP adds access through an app; local Codex skill files do not install anything in ChatGPT. Claude hosted ZIP upload differs from Claude Code.
