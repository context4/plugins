# Context4 Workspace Files

Workspace files are addressed by path from the workspace root (e.g. `contracts/acme-2026.pdf`, case-insensitive) or by file `id`.

## 1. Choose the Right Upload Path (Shell vs Shell-less)

| Situation | Tool & Flow | Rules & Pitfalls |
|---|---|---|
| **Text content you hold** (CSV, JSON, Markdown, code) | `context4_file_write(path:, text:, mode?, expected_sha256?)` | `mode`: `create` (default, refuses taken path), `overwrite`, `append`. Pass `expected_sha256` only on `overwrite`/`append` (refused on `create`). Use `context4_file_edit` for targeted edits (`dry_run: true` previews diff). |
| **Public HTTPS URL** | `context4_file_upload(url:, path?)` | Server fetches the URL directly. **NEVER pass `mode: "overwrite"` or `expected_sha256` with `url`.** Auth-gated or private-network addresses are refused. |
| **Attached file in ChatGPT Apps** (`_meta["openai/fileParams"]` declares `["file"]`) | `context4_file_upload(file: { download_url, file_id, mime_type?, file_name? }, path?)` | `_meta["openai/fileParams"]` lists top-level input parameter names (`["file"]`), not the file value itself; the host passes the file object in the top-level `file` argument. Guarded HTTPS import, no shell/`curl` needed. |
| **Local binary WITH a shell/HTTP client** (Claude Code, Codex, Cursor, Gemini CLI) | 1. Compute lowercase hex `sha256` and exact `size_bytes`.<br>2. `context4_file_upload(path:, mime_type:, size_bytes:, sha256:, mode?, expected_sha256?)` → returns `id`, `upload_url`, headers, and `curl`.<br>3. HTTP `PUT` exact bytes to `upload_url`.<br>4. `context4_file_confirm(id:)`. | Always finish with `context4_file_confirm` (idempotent on retry). |
| **File on user's device WITHOUT shell or attachment** (ChatGPT without attachment, Claude.ai, Gemini App) | `context4_file_request(title:, note?, path?, expires_in?, max_files?)` → show returned link to the user. | **Only an authenticated member of this workspace can upload** via the link (not external outsiders). Poll with `context4_file_request(token:)` alone after the user confirms upload. |

If `context4_file_write` refuses with `not_text` or `text_too_large` in a shell-less client, switch to `context4_file_upload(url:)` (public URL), the ChatGPT `file` attachment input, or `context4_file_request` — never tell a shell-less user to run `curl`.

## 2. Reading, Managing, Sharing & Provider References

- **List:** `context4_file_list(path? | folder_id?, search?, source?, type?, trash?, cursor?)` — pass `path` OR `folder_id`, never both (use `"/"` for root-only when combining with `search` or `type: "folder"`); `trash: true` lists the 30-day trash without `search`/`source`.
- **Read:** `context4_file_read(id? | path?, offset?, limit?)` — exactly one of `id` or `path`. Returns text windows for text files, inline image blocks for PNG/JPEG/GIF/WebP ≤ 1 MiB, and a short-lived `download_url` for other binaries (say honestly when you only received a `download_url`).
- **Move / Copy / Delete / Restore:**
  - `context4_file_move(from:, to:, copy?, expected_sha256?)` (`copy: true` copies files only, never folders).
  - `context4_file_delete(id? | path?, expected_sha256?)` moves to trash for 30 days and permanently invalidates share links; delete only on explicit user request.
  - `context4_file_restore(id:, to?)` restores from trash (links are not restored).
- **Share / Revoke:** `context4_file_share` takes EITHER `(id, mode: "public" | "organization", expires_at?)` OR `revoke: "<link_id>"` alone. Share only on explicit user request (`mode: "public"` exposes the file to the open internet).
- **Pass a stored file to a provider tool:** put `context4-file://<file_id>` in any string URL parameter — Context4 swaps it for a short-lived signed URL at execution time.
