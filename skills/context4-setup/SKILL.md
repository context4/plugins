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
5. Call `context4_get_initial` to confirm the active workspace, `can_manage_schema`, Context/Files availability, and connected accounts. If a service connection is needed, check `context4_list_connections(connector_id:)` first: reuse an eligible active account's `connection_id`, or if multiple active accounts exist without a default, ask the user which account to use and pass its `connection_id` on subsequent calls. Call `context4_connect_service(connector_id:, display_name?)` only when no usable account exists, and handle all 4 outcomes:
   - `active`: reuse its `connection_id`.
   - `listed`: ask the user which account to use and pass its `connection_id` to execution.
   - `authorization_required`: show `connect_url` directly to the user and verify completion via `context4_wait_for_connection(connection_id:, timeout_seconds?)` before reporting account readiness or continuing.
   - `credentials_required`: show `connect_url` directly to the user so they enter credentials in the Context4 console; verify via `context4_wait_for_connection` if `connection_id` is returned, or via `context4_list_connections(connector_id:)` after the user confirms. Never construct links or collect credentials in chat.
6. Run one permitted read (Context query, `context4_file_list`, or a read-only connector action via `context4_multi_execute_read`). Empty data is a valid read; if no permitted read exists, explain the exact next step without running a write probe.

Report what succeeded: installation, OAuth, workspace/account readiness, and verified read. [Troubleshooting](@@CONTEXT4_DOCS_ORIGIN@@/docs/troubleshooting.md) · [Access and disconnection](@@CONTEXT4_DOCS_ORIGIN@@/docs/access-and-disconnect.md) · [LICENSE](LICENSE) · [ATTRIBUTION](ATTRIBUTION.md)
