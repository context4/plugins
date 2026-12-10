# Client routing

Load one row, not all clients:

| Host | MCP / plugin setup | Skill installation |
| --- | --- | --- |
| ChatGPT | [ChatGPT](https://ctx4.me/docs/connect-chatgpt.md) | [ChatGPT skills](https://ctx4.me/docs/skills-chatgpt.md) |
| Claude web / desktop | [Claude](https://ctx4.me/docs/connect-claude.md) | [Claude skills](https://ctx4.me/docs/skills-claude.md) |
| Codex | [Codex](https://ctx4.me/docs/connect-codex.md) | [Codex skills](https://ctx4.me/docs/skills-codex.md) |
| Claude Code | [Claude Code](https://ctx4.me/docs/connect-claude-code.md) | [Claude Code skills](https://ctx4.me/docs/skills-claude-code.md) |
| Cursor / Antigravity / other MCP clients | Streamable HTTP `https://ctx4.me/mcp` with browser OAuth | [Skills installer](https://github.com/context4/plugins#skills-installer) (public endpoint): Cursor `npx --yes --package=github:context4/plugins context4-skills install --agent cursor`; Antigravity `npx --yes --package=github:context4/plugins context4-skills install --dir .agents/skills` (or [deployment archives](https://ctx4.me/docs/skills.md)). |
| Hermes | [Hermes](https://ctx4.me/docs/connect-hermes.md) | [Hermes skills](https://ctx4.me/docs/skills-hermes.md) |
| OpenClaw | [OpenClaw](https://ctx4.me/docs/connect-openclaw.md) | [OpenClaw skills](https://ctx4.me/docs/skills-openclaw.md) |

For Codex and Claude Code, the GitHub marketplace plugin bundles MCP and both skills (`context4`, `context4-setup`) for the public endpoint. For other endpoints use direct MCP and deployment-bound skill files. ChatGPT custom MCP apps connect via OAuth without local Codex skill files; Claude hosted ZIP upload differs from Claude Code.
