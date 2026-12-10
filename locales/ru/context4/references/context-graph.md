# Context GraphQL — Граф и запросы

Используй `context4_context_search` для текстового/семантического поиска, `context4_context_schema_search` для поиска схемы + 1-hop окрестности связей и `context4_context_query` для структурированных выборок, агрегаций, связей, деревьев, ссылок и обходов графа.

## 1. Поиск схемы без тяжёлой интроспекции

- **Малый воркспейс (≤ 20 records-коллекций):** `context4_get_initial` уже отдаёт все поля, типы, дефолты, флаги `[search]`/`[unique]`, `revision` и объявленные `relations`.
- **Большой воркспейс (> 20 коллекций):** вызывай `context4_context_schema_search(query: "deal", names: ["deal", "company"], limit: 10)` — возвращает поля, `revision` (нужен для `expected_revision`) и 1-hop `relations` (`forward`, `reverse`, `edge_fields`).
- Не используй `__schema` и повторные вызовы `__type`.

## 2. `TYPE RELATION` — единственная модель связей

Связи между коллекциями всегда объявляются через `create_relation` (`TYPE RELATION`) с именами `forward` (на `from`) и `reverse` (на `to`) и опциональными полями ребра `fields`.

### Чтение связей (`node` + `edge`)

Обе стороны отдают страницу `{ node, edge }`:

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

### Фильтрация по связям (`some`, `none`, `empty`)

Фильтруй записи по объявленной связи в `where` через `some`, `none` или `empty`:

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

- **Строки и enum:** строки всегда **в кавычках** (`industry: { eq: "logistics" }`), значения enum — **без кавычек** (`stage: { eq: negotiation }`).
- **Архивные записи:** возвращаются по умолчанию; исключай через `_archived: { ne: true }`.
- **Операторы:** `eq ne in empty` на всех полях; `lt lte gt gte` на числах/датах/длительностях; `contains starts_with` на строках; `matches` на search-полях; `has` на `list(...)`; `some none empty` на связях; комбинаторы `and`, `or`, `not`.
- **Системные поля:** `_id`, `_key`, `_version`, `_created_at`, `_updated_at`, `_created_by`, `_updated_by`, `_source` (`console | agent | schema | system`), `_archived`, `_trust`, `_collection`.
- **Переменные:** передавай JSON-строкой в `variables_json` (например `{"minAmount": 100000}`).

## 3. Агрегации, поиск и лимиты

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

- Поиск по воркспейсу внутри GraphQL: `{ _search(text: "warehouse", first: 5) { kind collection snippet score } }`
- Семантический поиск в коллекции: `nearest: { field: "title", text: "late payment", k: 5 }`
- Лимиты: по умолчанию 100 / максимум 1000 строк на корневой список (20 / 200 во вложенных); лимит 50 000 строк и 40 выражений на запрос; ответ до 1 MiB (`extensions.truncated` + `cursor`).

## 4. Обход графа (`_traverse`) и кратчайший путь (`_path_to`)

### `_traverse` (BFS, `direction`: `out | in | both`, `depth`: `1..6`)

`via` принимает bare-токены `_Edge`: `PARENT`, `LINK` и имена объявленных связей. Используй inline-фрагменты `... on <collection> { ... }` на `node`:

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

### `_path_to` (`direction`: ТОЛЬКО `out` или `in` — НИКОГДА `both`)

Чтобы искать в обе стороны, используй два алиаса (`forward: _path_to(..., direction: out)` и `back: _path_to(..., direction: in)`). `max_depth` от 1 до 6; возвращает шаги `{ via node { ... } }` или `null`:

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

## 5. Деревья и `[[ссылки]]`

- **Фильтры дерева в `where`:** `_parent: { eq: "deal:d1" }`, `_parent: { empty: true }` (корни), `_ancestor: { eq: "deal:d1" }` (поддерево; `in` до 200 id; > 10 000 записей → `graphql_cost`).
- **Обход дерева:** `_parent { _id title }`, `_ancestors { _id title }`, `_children(first: 20) { items { _id title } count }`, `_descendants(depth: 3) { items { depth node { _id title } } }`.
- **Вики-ссылки в тексте:** `[[page-key]]`, `[[collection:key]]`, `[[collection:key|Подпись]]`, `[[skill:<id>]]`, `[[connector:<slug>]]`, `[[tool:<slug>]]`. Чтение: `_links(first: 20) { items { kind target label resolved node { _id title } } count }` и `_backlinks(kinds: [record, page]) { items { node { _id title } } }`.
- **Правило размещения:** графовые поля (`_parent`, `_traverse`, `_path_to`, `_links`, ...) и `_changes` выбираются на элементах корневого списка или другого графового поля — никогда внутри `node` связи или результата мутации.
