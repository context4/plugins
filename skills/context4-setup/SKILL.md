---
name: context4-setup
description: Install Context4 for the current AI client, authorize a service account, or recover a missing connection.
license: MIT
metadata:
  version: "1.4.0"
---

# Context4 setup

1. Identify the host from the client environment. If unknown, ask which client the user has. Read only its [client routes](references/clients.md).
2. Inspect existing Context4 tools and configuration. Reuse a healthy connection for `@@CONTEXT4_MCP_URL@@`. Choose the client's native plugin, remote MCP or standalone skill workflow from its guide. For cloud clients, the documentation and MCP must use reachable HTTPS. For a custom deployment verify the actual endpoint before using a marketplace plugin that declares the public endpoint.
3. Install `context4` and `context4-setup` within the supported scope. Preserve local edits and existing configurations. If the client cannot save skills, continue with [agent setup](@@CONTEXT4_DOCS_ORIGIN@@/docs/agent-setup.md) in the current chat.
4. Let the user complete browser sign-in, workspace selection and OAuth consent. Verify that tools appear. Reopen the conversation or restart the client only if it needs to reload tools and skills.
5. Follow `context4` to check workspace and real tools, find a read, obtain its schema and select an eligible provider account. If a connection is needed, show the server-provided link and verify readiness through MCP. Never collect credentials in chat.
6. Perform one permitted read and inspect the result. Empty success is valid. A pending or failed read leaves verification open. If no permitted read exists, report that limitation and show the precise next step without running a write.

Report which steps succeeded: installation, OAuth, business account readiness and verified read. For failures use [Troubleshooting](@@CONTEXT4_DOCS_ORIGIN@@/docs/troubleshooting.md); for revocation consult [Access and disconnection](@@CONTEXT4_DOCS_ORIGIN@@/docs/access-and-disconnect.md).

[LICENSE](LICENSE) · [ATTRIBUTION](ATTRIBUTION.md)
