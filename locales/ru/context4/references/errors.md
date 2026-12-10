# Ошибки и восстановление Context4

Начинай с `error_code`, `message`, `next_step` или `execution_id`. Определи источник сбоя (MCP OAuth, выбор воркспейса, права, аргументы, авторизация провайдера или runtime) и не трогай посторонние ключи.

| Код ошибки | Действие восстановления |
|---|---|
| `workspace_changed` | Остановись. Вызови `context4_get_initial`, отбрось старые хэндлы/ревизии, подтверди целевой воркспейс и перечитай инструменты/аккаунты. |
| `workspace_selection_required` | Выбор интерактивного воркспейса отсутствует или архивирован. Попроси пользователя выбрать активный воркспейс в консоли или переключи через `context4_switch_workspace`. |
| `context_schema_admin_only` | Изменение `_schema` доступно только администратору воркспейса или менеджеру организации. Попроси администратора — **никогда** не обходи через нетипизированные поля, страницы или файлы. |
| `context_forbidden` / `files_forbidden` | Не хватает права (`context:forget` для удаления, `files:share` и т.д.) или ограничение владельца/админа. Объясни, кто должен выполнить действие; не пытайся обойти. |
| `confirmation_required` | Не ошибка: запрос ждёт одобрения администратора в консоли Context4 (удаление схемы или массовые правки 101–500 строк). Покажи `console_url` и честно сообщи статус. |
| `connection_required` | Сначала вызови `context4_list_connections(connector_id:)`. Переиспользуй `connection_id` подходящего активного аккаунта или спроси, какой выбрать, если активных аккаунтов несколько без дефолтного. Вызывай `context4_connect_service` только если подходящего аккаунта нет: при `active` переиспользуй `connection_id`; при `listed` спроси, какой аккаунт выбрать; при `authorization_required` покажи `connect_url` и подтверди готовность через `context4_wait_for_connection(connection_id:)`; при `credentials_required` покажи `connect_url` и подтверди через `context4_wait_for_connection`, если вернулся `connection_id`, иначе дождись подтверждения пользователя и проверь через `context4_list_connections(connector_id:)`. |
| `connection_ambiguous` / `listed` | Несколько активных аккаунтов без дефолтного — спроси пользователя, какой `connection_id` передать. |
| `executor_mismatch` | Перенеси вызов в исполнитель из `required_executor` (`read`, `write` или `destructive`). |
| `invalid_arguments` | Получи актуальную схему (`context4_get_tool_schemas` / `context4_context_schema_search`) и поправь аргументы. |
| `not_text` / `text_too_large` | Используй `context4_file_upload(url:)`, параметр вложения `file` в ChatGPT, `context4_file_request` (без шелла) или PUT + `context4_file_confirm` (с шеллом). |
| `review_required` / `review_stale` / `draft_changed` | Повторно вызови `context4_pack_get(pack_ref:, diff: true)` после последней правки и передай свежие `review_digest` и `draft_updated_at`. |
| `search_temporarily_unavailable` / `search_cursor_expired` | Повтори с тем же курсором при временной недоступности; перезапусти поиск без курсора при истечении. |
| `rate_limited` / `context_unavailable` | Соблюдай retry hints и уменьши размер пачки; проверь `context4_get_execution` перед повтором записи после тайм-аута. |

Не передавай секреты и приватные ответы провайдеров в поддержку. [Диагностика](@@CONTEXT4_DOCS_ORIGIN@@/docs/troubleshooting.md) · [Результаты](@@CONTEXT4_DOCS_ORIGIN@@/docs/actions.md).
