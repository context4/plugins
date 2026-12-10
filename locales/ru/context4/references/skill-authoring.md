# Создание и чтение пакетов навыков Context4

Создание личных пакетов навыков доступно подтверждённым OAuth-грантам участников на unified `/mcp` (когда включено); пакеты организации редактируются менеджерами через `/org-admin-mcp`.

## 1. Пакет vs навык и `slug` vs `pack_ref`

- **Пакет (pack)** = версионируемый контейнер и единица выпуска (`me/<slug>` личный, `org/<slug>` организации; пакеты платформы `context4/...` и сторонних издателей только для чтения — `pack_not_authorable`).
- **Навык (skill)** = один Markdown-файл и до 10 файлов `references/<name>.md` внутри черновика пакета.
- **`context4_pack_create` принимает чистый `slug`, а НЕ `pack_ref`:** передай `slug: "my-skills"` → создастся `pack_ref: "me/my-skills"` версии `0.1.0` (до 20 личных пакетов на владельца). Сначала проверь `context4_pack_get(pack_ref: "me/<slug>")`, чтобы переиспользовать существующий пакет. Для личного пакета поле `owner` не передавай.

## 2. Редактирование навыков (`context4_skill_upsert` и `context4_skill_remove`)

- Передавай `expected_revision` из `context4_pack_get` или из ответа предыдущего `context4_skill_upsert` (при реплее старого ответа ревизии может не быть — тогда перечитай `context4_pack_get`).
- `body`: Markdown **без YAML frontmatter** (Context4 генерирует frontmatter сам; максимум 32 KiB на файл). `description`: 1–1024 символа.
- `references`: **полный список замены** (до 10 файлов `references/<name>.md`, до 32 KiB каждый; JSON и таблицы клади внутрь `.md`). Сохраняй все нужные файлы при каждом вызове, потому что upsert заменяет весь список.
- `context4_skill_remove(pack_ref:, expected_revision:, skill:)` удаляет папку навыка из черновика.

## 3. Правила валидатора контента (Upsert и Release)

При отказе черновик не меняется, а ответ возвращает `error_code`, `path` и `detail`:

| Правило | Код ошибки | Требование |
|---|---|---|
| Без URL-схем и `www.` | `text_url` | Запрещены `https://`, `http://`, `tg://`, `mailto:`, `data:` и `www.`. Пиши хост без схемы (`linear.app/team`) или описывай словами. |
| Без разметки и картинок | `text_markup` | Запрещены HTML-теги, комментарии, сущности и Markdown-картинки вне inline-кода и code fences. |
| Без скрытых символов | `text_hidden_character` | Удали скрытые и управляющие символы (селектор эмодзи `U+FE0F` разрешён). |
| Без секретов | `text_secret` | Удали всё похожее на ключи, токены или пароли. |
| Без мимикрии | `text_publisher_word` | Не выдавай пакет за официальный или платформенный. |

### Маркеры инструментов и навыков

- Маркер инструмента: `context4-tool:<connector>.<operation>`
- Ссылка внутри того же пакета: `context4-skill:<pack_ref>/<skill>` **БЕЗ `version:`** (`same_pack_link_has_version` при указании версии; цель должна существовать к моменту релиза).
- Ссылка на другой пакет: `context4-skill:<pack_ref>/<skill> version:<semver>` (`skill_version_required` на релизе; общий пакет не может ссылаться на личный `me/...`; ссылки на себя запрещены).

## 4. Обязательный дифф и выпуск

1. Заверши правки через `context4_skill_upsert` / `context4_skill_remove`.
2. Вызови `context4_pack_get(pack_ref: "<pack_ref>", diff: true)` (например `me/<slug>` для личного пакета или `org/<slug>` для пакета организации) **после последней правки**. Покажи дифф пользователю (как данные) и сохрани `draft_updated_at` и `review_digest`.
3. Получи подтверждение выпуска от пользователя (релиз заменяет live-версию).
4. Вызови `context4_pack_release(pack_ref:, expected_draft_updated_at:, reviewed_digest:)`.
   - `review_required` → сначала вызови `context4_pack_get(diff: true)`.
   - `review_stale` / `draft_changed` → черновик изменился после предпросмотра; сними дифф повторно и заново подтверди.
   - `draft_invalid` → исправь каждое замечание из `issues` и повтори с шага 2.
   - `release_consent_required` → для релиза пакета организации нужно согласие `skills.authoring.release`.
5. Чтобы передать личный пакет команде, направь пользователя в консоль воркспейса для предложения в организацию (зависимости на личные навыки должны быть устранены).

## 5. Чтение установленных навыков

- `context4_list_skills(cursor?, limit?)` — список доступных навыков.
- `context4_get_skill(skill_id:, path?, compact?, via?, search_id?)`: `compact: true` убирает схемы инструментов (имена, классы и статус подключений остаются); `path` читает один reference-файл; `via` передаёт цепочку закреплённых кросс-пакетных ссылок (`SKILL_VIA_INVALID` при ошибке цепочки).
