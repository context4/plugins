# Context GraphQL — History, Time Travel & Restore

Every Context collection keeps **90 days of native history** automatically (no opt-in flag is needed; deprecated `history` arguments on `_schema` are ignored).

## 1. Time Travel (`asOf`)

Pass an RFC 3339 timestamp within the last 90 days on any collection root field to read records, relations, and graph fields as they existed at that instant:

```graphql
{
  snapshot: deal(key: "d1", asOf: "2026-12-01T00:00:00Z") {
    items {
      _id
      title
      stage
      amount
      companies { items { node { title } } }
    }
  }
}
```

- Projects historical rows using the **current schema**; a timestamp before a collection existed answers empty; a nested selection reaching a collection created after `asOf` fails (query it separately).
- **FORBIDDEN with `asOf`:**
  - Mutations (`context4_context_mutate`)
  - `_search`, `nearest`, full-text `matches`, or `where` filters on `_parent`, `_ancestor`, or relations (`some`/`none`/`empty`)
  - Future instants or > 90 days ago (`as_of_out_of_range`), or unversioned stores (`as_of_unsupported`)
  - **Selecting `_changes` or `_history` under an `asOf` root**

### Combining `asOf` and `_changes` in One Query

Use **two aliased root fields** when you need both a historical snapshot and the change feed:

```graphql
{
  before: deal(key: "d1", asOf: "2026-12-01T00:00:00Z") {
    items { title stage amount }
  }
  current: deal(key: "d1") {
    items {
      title
      stage
      _changes(first: 10, since: "2026-12-01T00:00:00Z") {
        items {
          at
          by
          source
          op
          fields
          diff(fields: ["stage", "amount"]) { field before after }
        }
      }
    }
  }
}
```

## 2. Audit Feed & Diffs (`_changes`)

Available on any record inside a collection root query and at the workspace root (`{ _changes(...) }`), newest first (default `first: 20`, max `100`, paged with `cursor`/`after`):

- **CRITICAL `diff` cap:** selecting `diff` or `diff(fields: [...])` **requires `first <= 20`** — any larger `first` is refused.
- Filters: `field`, `by` (author digest from an earlier row), `since`, `until` (plus `collection` and `record`, e.g. `"deal:d1"`, on the workspace root feed).
- Fields: `at`, `by`, `source`, `trust`, `op`, `fields`, `edge`, `target { collection key }`, `diff(fields: [...]) { field before after }`.

```graphql
{
  _changes(
    collection: "deal"
    record: "deal:d1"
    field: "stage"
    since: "2026-12-01T00:00:00Z"
    first: 10
  ) {
    items {
      at
      op
      collection
      key
      source
      fields
      diff(fields: ["stage"]) { field before after }
    }
    cursor
    count
  }
}
```

## 3. Rolling Back or Undeleting (`restore`)

`restore(key:, at:, expected_version?)` in `context4_context_mutate` restores **all declared fields** of a record to its state at `at` (RFC 3339 within 90 days):

```graphql
mutation {
  deal {
    restore(key: "d1", at: "2026-12-01T00:00:00Z", expected_version: "<_version>") {
      _id
      _version
      stage
      amount
    }
  }
}
```

- Pass `expected_version` to guard an existing record; omit `expected_version` to recreate a deleted record with its original `_key`.
- Refusals: `revision_not_found`, `as_of_out_of_range`, `as_of_unsupported`.
