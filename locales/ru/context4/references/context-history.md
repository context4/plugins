# Context GraphQL — История, Time Travel и откат

Каждая коллекция Context автоматически хранит **90 дней истории** (отдельное включение не требуется; устаревший аргумент `history` в `_schema` игнорируется).

## 1. Time Travel (`asOf`)

Передай RFC 3339 timestamp в пределах последних 90 дней в аргумент `asOf` корневого поля коллекции, чтобы прочитать записи, связи и графовые поля на тот момент:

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

- Проецирует исторические строки по **текущей схеме**; дата до создания коллекции возвращает пустой список; вложенная выборка коллекции, созданной позже `asOf`, падает — читай её отдельно.
- **ЗАПРЕЩЕНО с `asOf`:**
  - Мутации (`context4_context_mutate`)
  - `_search`, `nearest`, полнотекстовый `matches`, а также фильтры `_parent`, `_ancestor` и фильтры по связям (`some`/`none`/`empty`) в `where`
  - Будущие метки времени или старше 90 дней (`as_of_out_of_range`), неверсионированное хранилище (`as_of_unsupported`)
  - **Выбор `_changes` или `_history` внутри корня с `asOf`**

### Совмещение `asOf` и `_changes` в одном запросе

Используй **два корневых поля с алиасами**, если нужны и снимок на момент времени, и лента изменений:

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

## 2. Лента изменений и диффы (`_changes`)

Доступна на любой записи внутри корневого запроса коллекции и на корне воркспейса (`{ _changes(...) }`), от новых к старым (по умолчанию `first: 20`, максимум `100`, пагинация `cursor`/`after`):

- **КРИТИЧЕСКИЙ лимит `diff`:** выбор `diff` или `diff(fields: [...])` **требует `first <= 20`** — запрос с большим `first` будет отклонён.
- Фильтры: `field`, `by` (дайджест автора из предыдущей строки), `since`, `until` (плюс `collection` и `record`, например `"deal:d1"`, на корневом `_changes`).
- Поля: `at`, `by`, `source`, `trust`, `op`, `fields`, `edge`, `target { collection key }`, `diff(fields: [...]) { field before after }`.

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

## 3. Откат и восстановление удалённой записи (`restore`)

`restore(key:, at:, expected_version?)` в `context4_context_mutate` восстанавливает **все объявленные поля** записи на момент `at` (RFC 3339 в пределах 90 дней):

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

- Передай `expected_version` для защиты существующей записи; не передавай `expected_version`, чтобы восстановить удалённую запись с исходным `_key`.
- Отказы: `revision_not_found`, `as_of_out_of_range`, `as_of_unsupported`.
