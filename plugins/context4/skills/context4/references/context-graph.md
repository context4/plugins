# Context GraphQL — Graph Modeling & Querying

Use `context4_context_search` for keyword/semantic discovery, `context4_context_schema_search` for targeted schema + 1-hop relation discovery, and `context4_context_query` for structured reads, aggregates, relations, trees, links, and graph traversals.

## 1. Schema Discovery Without Heavy Introspection

- **Small workspace (≤ 20 records collections):** `context4_get_initial` includes every collection's fields, types, defaults, `[search]`/`[unique]` flags, `revision`, and declared `relations`.
- **Large workspace (> 20 collections):** call `context4_context_schema_search(query: "deal", names: ["deal", "company"], limit: 10)` to get each collection's fields, `revision` (needed for `expected_revision`), and 1-hop `relations` (`forward`, `reverse`, `edge_fields`).
- Do **not** run `__schema` or repeated `__type` introspection queries.

## 2. `TYPE RELATION` Is the Sole Link Model

Links between collections are always declared via `create_relation` (`TYPE RELATION`) with meaningful `forward` (on `from`) and `reverse` (on `to`) field names plus optional edge `fields`.

### Reading Relations (`node` + `edge`)

Both sides expose a paginated list of `{ node, edge }`:

```graphql
{
  deal(key: "d1") {
    items {
      _key
      title
      companies {
        items {
          node { _key title industry }
          edge { role }
        }
      }
      owners {
        items {
          node { _key title }
          edge { since }
        }
      }
    }
  }
}
```

### Filtering Relations (`some`, `none`, `empty`)

Filter records by a declared relation in `where` using `some`, `none`, or `empty`:

```graphql
{
  deal(
    where: {
      _archived: { ne: true }
      stage: { in: [lead, negotiation] }
      companies: { some: { _key: { eq: "acme" }, industry: { eq: "logistics" } } }
      owners: { none: { title: { contains: "Archive" } } }
    }
    order_by: [{ amount: desc }]
    first: 20
  ) {
    items { _id _key title stage amount }
    cursor
    count
  }
}
```

- **Strings vs enums:** string values are **quoted** (`industry: { eq: "logistics" }`); enum tokens are **bare** (`stage: { eq: negotiation }`).
- **Archived records:** included by default; filter with `_archived: { ne: true }` to exclude them.
- **Operators:** `eq ne in empty` on every field; `lt lte gt gte` on numbers, dates, durations; `contains starts_with` on strings; `matches` on search fields; `has` on `list(...)`; `some none empty` on relations; combine with `and`, `or`, `not`.
- **System & audit fields:** `_id`, `_key`, `_version`, `_created_at`, `_updated_at`, `_created_by`, `_updated_by`, `_source` (`console | agent | schema | system`), `_archived`, `_trust`, `_collection`.
- **Variables:** pass as a JSON-encoded string in `variables_json` (e.g. `{"minAmount": 100000}`).

## 3. Aggregates, Search & Limits

```graphql
{
  deal(where: { _archived: { ne: true } }) {
    aggregate(group_by: ["stage"]) {
      group { stage }
      count
      sum { amount }
      avg { amount }
    }
  }
}
```

- Cross-collection search inside GraphQL: `{ _search(text: "warehouse", first: 5) { kind collection snippet score } }`
- Semantic similarity in one collection: `nearest: { field: "title", text: "late payment", k: 5 }`
- Limits: default 100 / max 1000 rows per root list (20 / 200 nested); max 50,000 rows and 40 compiled statements per query; max 1 MiB response (`extensions.truncated` + `cursor`).

## 4. Multi-Hop Traversal (`_traverse`) & Shortest Path (`_path_to`)

### `_traverse` (BFS, `direction`: `out | in | both`, `depth`: `1..6`)

`via` accepts bare `_Edge` enum tokens: `PARENT`, `LINK`, and declared relation names. Use inline fragments `... on <collection> { ... }` on `node`:

```graphql
{
  deal(key: "d1") {
    items {
      _traverse(
        via: [owns, supplies_deal, LINK, PARENT]
        direction: both
        depth: 2
        first: 50
      ) {
        items {
          depth
          via
          from
          node {
            _id
            _collection
            __typename
            title
            ... on member { email }
            ... on supplier { category }
          }
        }
        cursor
        count
      }
    }
  }
}
```

### `_path_to` (`direction`: `out | in` ONLY — NEVER `both`)

To check both directions, alias two fields (`forward: _path_to(..., direction: out)` and `back: _path_to(..., direction: in)`). `max_depth` is `1..6`; returns steps `{ via node { ... } }` or `null`:

```graphql
{
  deal(key: "d1") {
    items {
      _path_to(
        collection: "supplier"
        key: "s1"
        via: [supplies_deal, LINK]
        direction: out
        max_depth: 4
      ) {
        via
        node { _id _collection title ... on supplier { category } }
      }
    }
  }
}
```

## 5. Trees & `[[wikilinks]]`

- **Tree filters in `where`:** `_parent: { eq: "deal:d1" }`, `_parent: { empty: true }` (roots), `_ancestor: { eq: "deal:d1" }` (subtree; `in` up to 200 ids; > 10,000 records refuses with `graphql_cost`).
- **Tree walks:** `_parent { _id title }`, `_ancestors { _id title }`, `_children(first: 20) { items { _id title } count }`, `_descendants(depth: 3) { items { depth node { _id title } } }`.
- **Wikilinks in text fields:** `[[page-key]]`, `[[collection:key]]`, `[[collection:key|Label]]`, `[[skill:<id>]]`, `[[connector:<slug>]]`, `[[tool:<slug>]]`. Read with `_links(first: 20) { items { kind target label resolved node { _id title } } count }` and `_backlinks(kinds: [record, page]) { items { node { _id title } } }`.
- **Placement rule:** graph fields (`_parent`, `_traverse`, `_path_to`, `_links`, ...) and `_changes` are selected on root list items or items reached by another graph field — never inside a relation `node` or mutation return selection.
