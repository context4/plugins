# Context4 Connectors, Accounts & Cross-Service Execution

Keep two authorizations distinct: **AI client → Context4** (MCP OAuth) and **Context4 → provider account** (per-service connection). A skill is guidance only and grants neither. [Console and accounts](https://ctx4.me/integrations).

## 1. Discover Tools & Fetch Exact Schemas

1. Call `context4_search(query:, connector_id?, tags?, exclude_tags?, limit?, cursor?)`.
   - Results are ranked matches, not a complete catalog inventory. Paginate with `next_cursor` (`search_temporarily_unavailable` → retry same cursor; `search_cursor_expired` → restart without cursor).
   - Prefer `source: "organization"` tools when equally suitable.
   - If a matching skill card is returned, load it with `context4_get_skill` before acting.
2. Call `context4_get_tool_schemas(tools:, search_id?)` before executing any operation. Read exact arguments, `connector_version`, `execution_class`, and the required execute tool — never guess field names or versions.

## 2. Inspect & Connect Accounts (`context4_connect_service`)

1. Inspect active accounts first with `context4_list_connections(connector_id:)`. Reuse an eligible active account; if several are active with no default, ask the user which `connection_id` to use.
2. If no usable account exists, call `context4_connect_service(connector_id:, display_name?)`.
3. **CRITICAL:** Always show `connect_url` directly to the user — a human must open it in their browser. Never construct a link or collect credentials in chat.
4. Handle all **4 response outcomes**:
   - **`active`:** an accessible connection is ready; reuse its `connection_id`.
   - **`listed`:** several accounts are active with no default; ask the user which account to use and pass its `connection_id` to execution.
   - **`authorization_required`:** show `connect_url` to the user, then verify completion with `context4_wait_for_connection(connection_id:, timeout_seconds?)`.
   - **`credentials_required`:** show `connect_url` so the user enters provider credentials in the Context4 console. If `connection_id` is returned, verify with `context4_wait_for_connection`; otherwise ask the user to confirm and verify readiness with `context4_list_connections(connector_id:)`.

## 3. Execution Class Routing (`multi_execute_*`)

Match each tool's `execution_class` from `context4_get_tool_schemas` / `context4_search` to its exact executor:

| `execution_class` | Executor Tool | Rules |
|---|---|---|
| `read` | `context4_multi_execute_read` | Read-only. Successful empty data is a valid read — never write a probe. |
| `write` | `context4_multi_execute_write` | Additive mutations without destructive effects. Wait for user request covering the write. |
| `destructive` | `context4_multi_execute_destructive` | Destructive or irreversible mutations (delete, send, overwrite). Require explicit user confirmation; no cross-provider rollback exists. |

- Keep every batch to **one execution class** (mixed classes fail preflight before anything runs and return `required_executor`).
- Copy exact `connector_version` from the schema response and pass `arguments` as a JSON object (`{ ... }`).
- Omit `connection_id` only to use the recommended default account; pass `search_id` when available; reuse the same `idempotency_key` + identical arguments on safe write retries.
- Poll async executions or refresh expired `result_url` links with `context4_get_execution(execution_id:)`. Inspect every batch item — runtime failures can be partial.

## 4. Cross-Service Matching & Recovery

When spanning multiple systems (e.g. CRM deals + Linear issues + calls + messaging):

- Read only the necessary fields and time range; an incomplete page cannot prove a record is absent.
- Match on shared stable identifiers or normalized business keys — **never** pass one service's ID as another service's ID (a CRM contact ID is not a messaging recipient ID).
- Report ambiguous/multiple matches separately from confirmed unmatched items; never silently pick the first match.
- On a timed-out or unknown-outcome write, inspect `context4_get_execution` and provider state before retrying; there is no cross-provider transaction or automatic rollback.
