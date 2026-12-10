# Файлы воркспейса Context4

Файлы адресуются по пути от корня воркспейса (например `contracts/acme-2026.pdf`, без учёта регистра) или по `id`.

## 1. Выбор способа загрузки (с шеллом vs без шелла)

| Ситуация | Инструмент и порядок | Правила и ограничения |
|---|---|---|
| **Текстовые данные** (CSV, JSON, Markdown, код) | `context4_file_write(path:, text:, mode?, expected_sha256?)` | `mode`: `create` (по умолчанию, откажет на занятом пути), `overwrite`, `append`. `expected_sha256` передавай только для `overwrite`/`append` (на `create` отклоняется). Для небольших правок используй `context4_file_edit` (`dry_run: true` покажет дифф). |
| **Публичный HTTPS URL** | `context4_file_upload(url:, path?)` | Сервер скачивает файл сам. **НИКОГДА не передавай `mode: "overwrite"` или `expected_sha256` вместе с `url`.** Приватные адреса и URL с авторизацией отклоняются. |
| **Вложение в ChatGPT Apps** (`_meta["openai/fileParams"]` объявляет `["file"]`) | `context4_file_upload(file: { download_url, file_id, mime_type?, file_name? }, path?)` | `_meta["openai/fileParams"]` перечисляет имена верхнеуровневых параметров (`["file"]`), а не сам объект файла; клиент передаёт объект файла в параметр `file`. Безопасный HTTPS-импорт без шелла и `curl`. |
| **Локальный бинарный файл С шеллом/HTTP** (Claude Code, Codex, Cursor, Gemini CLI) | 1. Посчитай lowercase hex `sha256` и точный `size_bytes`.<br>2. `context4_file_upload(path:, mime_type:, size_bytes:, sha256:, mode?, expected_sha256?)` → вернёт `id`, `upload_url`, заголовки и `curl`.<br>3. Выполни HTTP `PUT` байтов на `upload_url`.<br>4. Вызови `context4_file_confirm(id:)`. | Всегда завершай `context4_file_confirm` (повтор безопасен). |
| **Файл на устройстве пользователя БЕЗ шелла и без вложения** (ChatGPT без вложения, Claude.ai, Gemini App) | `context4_file_request(title:, note?, path?, expires_in?, max_files?)` → отдай ссылку пользователю. | **Загружать по ссылке может только авторизованный участник этого воркспейса** (не внешний человек). После подтверждения от пользователя проверь статус через `context4_file_request(token:)` без других полей. |

Если `context4_file_write` отказал с `not_text` или `text_too_large` в клиенте без шелла, используй `context4_file_upload(url:)`, параметр `file` для вложения в ChatGPT или `context4_file_request` — не отправляй пользователя без шелла запускать `curl`.

## 2. Чтение, управление, шаринг и передача провайдерам

- **Список:** `context4_file_list(path? | folder_id?, search?, source?, type?, trash?, cursor?)` — передавай `path` ИЛИ `folder_id`, не оба (для корня при `search` или `type: "folder"` передавай `"/"`); `trash: true` показывает 30-дневную корзину без `search`/`source`.
- **Чтение:** `context4_file_read(id? | path?, offset?, limit?)` — ровно одно из `id` или `path`. Текст приходит окном строк, PNG/JPEG/GIF/WebP ≤ 1 MiB — изображением, прочие бинарники — короткоживущим `download_url` (сообщай честно, если получил только `download_url`).
- **Перенос / копирование / удаление / восстановление:**
  - `context4_file_move(from:, to:, copy?, expected_sha256?)` (`copy: true` копирует только файлы, не папки).
  - `context4_file_delete(id? | path?, expected_sha256?)` переносит файл в корзину на 30 дней и навсегда отключает его ссылки шаринга; удаляй только по явному запросу.
  - `context4_file_restore(id:, to?)` возвращает из корзины (ссылки не восстанавливаются).
- **Шаринг / отзыв:** `context4_file_share` принимает ЛИБО `(id, mode: "public" | "organization", expires_at?)`, ЛИБО только `revoke: "<link_id>"`. Делись только по явному запросу (`mode: "public"` открывает файл всему интернету).
- **Передача файла в инструмент провайдера:** подставь `context4-file://<file_id>` в строковый аргумент, ожидающий URL — Context4 заменит его на короткоживущую подписанную ссылку при выполнении.
