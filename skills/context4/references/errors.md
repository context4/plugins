# Context4 Errors & Recovery

Start from the tool's `error_code`, `message`, `next_step`, or `execution_id`. Identify whether the refusal is MCP auth, workspace selection, permissions, arguments, provider auth, or a runtime error — never rotate unrelated credentials.

| Error Code | Recovery Action |
|---|---|
| `workspace_changed` | Stop immediately. Call `context4_get_initial`, discard prior handles/revisions, confirm target workspace, and rediscover tools/accounts. |
| `workspace_selection_required` | Interactive workspace selection is absent or archived. Ask the user to select an active interactive workspace in the console or switch via `context4_switch_workspace`. |
| `context_schema_admin_only` | `_schema` DDL requires a workspace administrator or organization manager. Ask a workspace admin to apply the schema change — **never** work around it with untyped fields, pages, or files. |
| `context_forbidden` / `files_forbidden` | Missing capability (`context:forget` for delete/bulk delete, `files:share`, etc.) or owner/admin restriction. Explain who must act; do not evade via another tool or account. |
| `confirmation_required` | Not an error: pending human admin approval in the Context4 console (drops or 101–500 row bulk changes). Report `console_url` and status truthfully. |
| `connection_required` | Call `context4_list_connections(connector_id:)` first. Reuse an eligible active account's `connection_id`, or ask which account to use when multiple active accounts exist without a default. Call `context4_connect_service` only if no usable account exists: reuse `connection_id` on `active`; ask which account on `listed`; on `authorization_required`, show `connect_url` and verify via `context4_wait_for_connection(connection_id:)`; on `credentials_required`, show `connect_url` and verify via `context4_wait_for_connection` if `connection_id` is returned, otherwise wait for user confirmation and verify via `context4_list_connections(connector_id:)`. |
| `connection_ambiguous` / `listed` | Multiple active accounts with no default — ask the user which `connection_id` to pass. |
| `executor_mismatch` | Move the tool call to the executor named in `required_executor` (`read`, `write`, or `destructive`). |
| `invalid_arguments` | Fetch current schema (`context4_get_tool_schemas` / `context4_context_schema_search`) and fix arguments. |
| `not_text` / `text_too_large` | Use `context4_file_upload(url:)`, ChatGPT `file` attachment input, `context4_file_request` (shell-less), or byte PUT + `context4_file_confirm` (with shell). |
| `review_required` / `review_stale` / `draft_changed` | Re-run `context4_pack_get(pack_ref:, diff: true)` after the last edit and pass the fresh `review_digest` and `draft_updated_at`. |
| `search_temporarily_unavailable` / `search_cursor_expired` | Retry same cursor for temporarily unavailable; restart search without cursor when expired. |
| `rate_limited` / `context_unavailable` | Follow retry hints and reduce batch size; inspect `context4_get_execution` before retrying timed-out writes. |

Keep secrets and private provider payloads out of support messages. [Troubleshooting](@@CONTEXT4_DOCS_ORIGIN@@/docs/troubleshooting.md) · [Results](@@CONTEXT4_DOCS_ORIGIN@@/docs/actions.md).
