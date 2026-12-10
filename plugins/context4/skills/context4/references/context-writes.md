# Context GraphQL — Schema Evolution & Record Writes

All Context writes use `context4_context_mutate`. Never mix `_schema` operations and record/relation operations in the same GraphQL document.

## 1. Admin-Only `_schema` Gate & Member Capabilities

- **Schema DDL (`_schema`) is admin-only on MCP** (requires workspace administrator or organization manager role).
- Check `context.can_manage_schema` from `context4_get_initial` before proposing DDL changes.
- If a regular workspace member attempts any `_schema` operation, the server refuses with **`context_schema_admin_only`**.
- **NEVER work around `context_schema_admin_only`** by writing attributes into an untyped `json` field, overloading an unrelated field, turning a `page` into a table, or dumping data into Files. Tell the user a workspace administrator must make the schema change.
- Regular members with `context:write` can run record and relation writes (`create`, `update`, `upsert`, `append`, `edit`, `move`, `link`, `restore`, and bounded bulk updates). `delete`, bulk `delete`, and `unlink` additionally require `context:forget` and are refused (`context_forbidden`) if that capability is absent.

## 2. Schema Evolution (`_schema`)

- **Auto `title` and `body`:** every workspace-owned records collection automatically receives `title: string` and `body: text`. They cannot be dropped, renamed, or retyped, and they consume 2 of the max 3 `search: true` slots (`update_field(collection:, name: "body", search: false, expected_revision:)` frees one slot). Reserved names: `context_archived`, `context_page_details`.
- **Supported field types:** `string`, `text`, `int`, `float`, `decimal`, `boolean`, `datetime`, `date`, `duration`, `uuid`, `json`, `geo`, `file`, `enum(a, b)`, `vector(n)`, `list(type)`. Use `json` only for genuinely arbitrary/untyped payloads.
- **Links between collections:** always declare via `create_relation` (`TYPE RELATION`) with clear `forward`/`reverse` names and optional edge `fields`.
- **Multi-op `_schema` documents:** use GraphQL aliases (`c1:`, `c2:`, `r1:`), declare target collections before `create_relation`, and change each existing collection at most once per document (each edit advances its `revision`).

```graphql
mutation {
  _schema {
    c1: create_collection(
      name: "company"
      description: "B2B customer companies"
      fields: [
        { name: "industry", type: "string" }
        { name: "size", type: "int" }
      ]
    ) { status revision }
    c2: create_collection(
      name: "deal"
      description: "Sales pipeline deals"
      fields: [
        { name: "stage", type: "enum(lead, negotiation, won, lost)", default: "lead" }
        { name: "amount", type: "decimal" }
      ]
    ) { status revision }
    r1: create_relation(
      name: "deal_company"
      from: "deal"
      to: "company"
      description: "Deal belongs to company"
      forward: "companies"
      reverse: "deals"
      fields: [{ name: "role", type: "enum(primary, partner)", default: "primary" }]
    ) { status revision }
  }
}
```

### Evolving Existing Collections (`expected_revision`)

Read `revision` from `context4_get_initial`, `context4_context_schema_search`, or the previous `_schema` response:

- **Add field** (`field` is a nested `_FieldInput` object):
  ```graphql
  mutation {
    _schema {
      add_field(
        collection: "company"
        field: { name: "lead_source", type: "enum(website, referral, event)" }
        expected_revision: "<sha256>"
      ) { status revision }
    }
  }
  ```
- **Metadata / rename / alter:** `update_field(collection:, name:, search: false, expected_revision:)`, `rename_field(collection:, name:, to:, expected_revision:)`, `alter_field(collection:, name:, type: "decimal", expected_revision:, dry_run: true)` (preview first; applies directly if `affected <= 100` and `incompatible == 0`, else console approval).
- **Drops (`drop_field`, `drop_collection`, `drop_relation`):** preview with `dry_run: true` first. With `dry_run: false`, **drops always wait for a human workspace admin in the Context4 console** (`confirmation_required` with `console_url`). Report pending status truthfully; never emulate `drop_collection` by deleting all rows.

## 3. Record & Relation Writes

Multiple record writes and relation links can run **atomically in one transaction** (max 500 rows per document). Supply deterministic `_key` values or a call-level `idempotency_key` for retry safety:

```graphql
mutation {
  company {
    create(rows: [{ _key: "acme", title: "Acme Corp", industry: "logistics", size: 200 }]) {
      _id _key
    }
  }
  deal {
    create(rows: [{ _key: "d1", title: "Acme Fleet", stage: negotiation, amount: 1200000 }]) {
      _id _key _version
    }
  }
  deal_company {
    link(from: "d1", to: "acme", set: { role: primary }) { _id }
  }
}
```

- **Update / upsert / move:** `update(key:, set:, expected_version:)`, `upsert(key:, set:)`, `move(key:, parent: "deal:d1" | null, expected_version:)` (max tree depth 32; refusals: `tree_cycle`, `tree_too_deep`, `target_missing`).
- **Incremental text edits:** inspect `_outline(field: "body") { level text anchor bytes }`, read `body(section: "anchor")`, then `append(key:, field: "body", section?, text:, expected_version?)` or `edit(key:, field: "body", old:, new:, replace_all?, expected_version?)` (16,000 chars/call, 65,536 bytes/record; refusals: `text_not_found`, `text_ambiguous`, `section_not_found`).

## 4. Isolated Bulk Mutations (`delete`, `update_many`, `unlink`)

**CRITICAL:** `delete`, `update_many`, and `unlink` **MUST run alone in their own GraphQL document** — never mixed with `create`, `update`, `link`, or another bulk op.

1. **Preview first (`dry_run: true`, default):**
   ```graphql
   mutation {
     deal {
       delete(where: { stage: { eq: lost } }, dry_run: true) { status affected }
     }
   }
   ```
2. Show the exact `affected` count and wait for explicit user confirmation (never mutate on ambiguous requests like "clean up old stuff").
3. **Apply (`dry_run: false`):** ≤ 100 rows apply immediately; 101–500 wait for a workspace admin in the console (`confirmation_required`, not an error).

## 5. Built-In `page` Collection (Facts, Decisions, SOPs)

Store team facts, decisions, and runbooks in the built-in `page` collection — do not declare a new collection:

1. Search first (`context4_context_search(query: "...", kind: "page")`) and extend existing pages with `append`/`edit`.
2. Create with `title`, one-line `summary`, and `body` containing `[[collection:key]]` wikilinks and `context4-file://<id>` references.
3. `page` does not accept custom fields; `page:overview` is human-only (`overview_human_only`); `_pinned` is console-only. Set `origin: "tool_output"` when storing external tool output.
