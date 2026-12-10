---
name: context4-setup
description: Install or troubleshoot the Context4 MCP connection in the current AI client, complete Context4 browser OAuth, or verify first-run readiness.
license: MIT
metadata:
  version: "2.0.0"
---

# Context4 Setup

1. Identify the host from the client environment (or ask the user). Read only its row in [client routes](references/clients.md).
2. Inspect existing Context4 tools and configuration first. Reuse a healthy connection to `@@CONTEXT4_MCP_URL@@`. Choose the client's native plugin, remote MCP, or standalone skill route from its guide. Cloud clients require reachable HTTPS; for a custom deployment verify the actual endpoint before installing a marketplace plugin bound to the public endpoint.
3. Install `context4` and `context4-setup` within the supported scope while preserving local edits. If the client cannot install local skills, follow [agent setup](@@CONTEXT4_DOCS_ORIGIN@@/docs/agent-setup.md) in the current chat.
4. Let the user complete browser sign-in, workspace selection, and OAuth consent. Reopen the chat or restart the client only if needed to reload tools/skills.
5. Call `context4_get_initial` to confirm the active workspace, `can_manage_schema`, Context/Files availability, and connected accounts. If a service connection is needed, call `context4_connect_service` and handle its outcome per `context4` (`references/connectors.md`): reuse `connection_id` on `active`, ask which account on `listed`, or show `connect_url` on `authorization_required` / `credentials_required` and verify completion through MCP (`context4_wait_for_connection` or `context4_list_connections`) before reporting account readiness or continuing. Never collect credentials in chat.
6. Run one permitted read (Context query, `context4_file_list`, or a read-only connector action via `context4_multi_execute_read`). Empty data is a valid read; if no permitted read exists, explain the exact next step without running a write probe.

Report what succeeded: installation, OAuth, workspace/account readiness, and verified read. [Troubleshooting](@@CONTEXT4_DOCS_ORIGIN@@/docs/troubleshooting.md) · [Access and disconnection](@@CONTEXT4_DOCS_ORIGIN@@/docs/access-and-disconnect.md) · [LICENSE](LICENSE) · [ATTRIBUTION](ATTRIBUTION.md)
