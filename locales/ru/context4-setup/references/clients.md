# Выбор инструкций клиента

Открой одну строку, а не все клиенты:

| Клиент | Настройка MCP / плагина | Установка навыков |
| --- | --- | --- |
| ChatGPT | [ChatGPT](@@CONTEXT4_DOCS_ORIGIN@@/docs/connect-chatgpt.md) | [Скиллы ChatGPT](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills-chatgpt.md) |
| Claude web / desktop | [Claude](@@CONTEXT4_DOCS_ORIGIN@@/docs/connect-claude.md) | [Скиллы Claude](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills-claude.md) |
| Codex | [Codex](@@CONTEXT4_DOCS_ORIGIN@@/docs/connect-codex.md) | [Скиллы Codex](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills-codex.md) |
| Claude Code | [Claude Code](@@CONTEXT4_DOCS_ORIGIN@@/docs/connect-claude-code.md) | [Скиллы Claude Code](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills-claude-code.md) |
| Cursor / Antigravity / прочие MCP-клиенты | Streamable HTTP `@@CONTEXT4_MCP_URL@@` с браузерным OAuth | [Установщик навыков](https://github.com/context4/plugins#skills-installer) (публичный адрес): Cursor `npx --yes --package=github:context4/plugins context4-skills install --agent cursor --lang ru`; Antigravity `npx --yes --package=github:context4/plugins context4-skills install --dir .agents/skills --lang ru` (или [архивы стенда](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills.md)). |
| Hermes | [Hermes](@@CONTEXT4_DOCS_ORIGIN@@/docs/connect-hermes.md) | [Скиллы Hermes](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills-hermes.md) |
| OpenClaw | [OpenClaw](@@CONTEXT4_DOCS_ORIGIN@@/docs/connect-openclaw.md) | [Скиллы OpenClaw](@@CONTEXT4_DOCS_ORIGIN@@/docs/skills-openclaw.md) |

Для Codex и Claude Code плагин из GitHub marketplace включает MCP и оба навыка (`context4`, `context4-setup`) для публичного адреса. Для другого стенда используй прямой MCP и файлы навыков этого стенда. В ChatGPT пользовательское MCP-приложение подключается по OAuth без локальных файлов Codex; загрузка ZIP в Claude отличается от Claude Code.
