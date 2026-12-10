# Context GraphQL — Эволюция схемы и запись данных

Все изменения в Context выполняются через `context4_context_mutate`. Никогда не смешивай операции `_schema` и операции с записями/связями в одном GraphQL-документе.

## 1. Админский гейт `_schema` и права участников

- **Изменение схемы (`_schema`) через MCP доступно только администраторам** (администратор воркспейса или менеджер организации).
- Проверяй `context.can_manage_schema` из `context4_get_initial` до попытки менять схему.
- Если обычный участник отправляет любую операцию `_schema`, сервер отвечает отказом **`context_schema_admin_only`**.
- **НИКОГДА не обходи `context_schema_admin_only`** через запись атрибутов в нетипизированное `json`-поле, перегрузку чужих полей, создание `page` вместо таблицы или сохранение в Файлы. Объясни, что схему должен поменять администратор воркспейса.
- Обычные участники с правом `context:write` могут выполнять запись записей и связей (`create`, `update`, `upsert`, `append`, `edit`, `move`, `link`, `restore` и массовые обновления). Удаление (`delete`, массовое `delete` и `unlink`) дополнительно требует `context:forget` и отклоняется (`context_forbidden`) без этого права.

## 2. Эволюция схемы (`_schema`)

- **Автоматические `title` и `body`:** любая records-коллекция воркспейса автоматически получает `title: string` и `body: text`. Их нельзя удалить, переименовать или сменить им тип; они занимают 2 из максимум 3 слотов `search: true` (`update_field(collection:, name: "body", search: false, expected_revision:)` освобождает слот). Зарезервированные имена: `context_archived`, `context_page_details`.
- **Типы полей:** `string`, `text`, `int`, `float`, `decimal`, `boolean`, `datetime`, `date`, `duration`, `uuid`, `json`, `geo`, `file`, `enum(a, b)`, `vector(n)`, `list(type)`. Поле `json` используй только для действительно произвольных структур.
- **Связи между коллекциями:** всегда объявляй через `create_relation` (`TYPE RELATION`) с понятными `forward`/`reverse` и опциональными полями ребра `fields`.
- **Несколько операций в одном `_schema`:** используй GraphQL-алиасы (`c1:`, `c2:`, `r1:`), объявляй целевые коллекции до `create_relation` и меняй существующую коллекцию не более одного раза за документ (каждое изменение двигает её `revision`).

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

### Изменение существующей коллекции (`expected_revision`)

Бери `revision` из `context4_get_initial`, `context4_context_schema_search` или ответа предыдущей операции `_schema`:

- **Добавление поля** (`field` — вложенный объект `_FieldInput`):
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
- **Метаданные / переименование / изменение типа:** `update_field(collection:, name:, search: false, expected_revision:)`, `rename_field(collection:, name:, to:, expected_revision:)`, `alter_field(collection:, name:, type: "decimal", expected_revision:, dry_run: true)` (сначала предпросмотр; применяется сразу при `affected <= 100` и `incompatible == 0`, иначе ждёт одобрения в консоли).
- **Удаление (`drop_field`, `drop_collection`, `drop_relation`):** сначала `dry_run: true`. С `dry_run: false` **любое удаление схемы всегда ждёт подтверждения человека-админа в консоли Context4** (`confirmation_required` с `console_url`). Сообщай об ожидании честно; не пытайся имитировать `drop_collection` удалением всех строк.

## 3. Запись записей и связей

Несколько записей и линков связей выполняются **атомарно в одной транзакции** (до 500 строк на документ). Для безопасного повтора передавай `_key` или `idempotency_key`:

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

- **Обновление / upsert / перенос в дереве:** `update(key:, set:, expected_version:)`, `upsert(key:, set:)`, `move(key:, parent: "deal:d1" | null, expected_version:)` (глубина дерева до 32; отказы: `tree_cycle`, `tree_too_deep`, `target_missing`).
- **Точечное редактирование текста:** сначала `_outline(field: "body") { level text anchor bytes }` и `body(section: "anchor")`, затем `append(key:, field: "body", section?, text:, expected_version?)` или `edit(key:, field: "body", old:, new:, replace_all?, expected_version?)` (до 16 000 символов за вызов, до 65 536 байт на запись; отказы: `text_not_found`, `text_ambiguous`, `section_not_found`).

## 4. Массовые мутации (`delete`, `update_many`, `unlink`)

**КРИТИЧНО:** `delete`, `update_many` и `unlink` **ВСЕГДА выполняются поодиночке в отдельном GraphQL-документе** — не смешивай их с `create`, `update`, `link` или другой массовой мутацией.

1. **Сначала предпросмотр (`dry_run: true`, по умолчанию):**
   ```graphql
   mutation {
     deal {
       delete(where: { stage: { eq: lost } }, dry_run: true) { status affected }
     }
   }
   ```
2. Покажи пользователю точное `affected` и дождись явного подтверждения (ничего не удаляй по размытым запросам вроде «убери старое»).
3. **Применение (`dry_run: false`):** ≤ 100 строк применяются сразу; 101–500 ждут администратора в консоли (`confirmation_required`, не ошибка).

## 5. Встроенная коллекция `page` (факты, регламенты, заметки)

Для фактов, решений и регламентов команды используй встроенную коллекцию `page` — не создавай новую коллекцию:

1. Сначала поищи (`context4_context_search(query: "...", kind: "page")`) и дополняй существующую страницу через `append`/`edit`.
2. Создавай с `title`, кратким `summary` и `body` со ссылками `[[collection:key]]` и `context4-file://<id>`.
3. В `page` нельзя добавлять поля; `page:overview` редактируется только человеком (`overview_human_only`); `_pinned` ставится только в консоли. При записи данных из внешнего тула передавай `origin: "tool_output"`.
