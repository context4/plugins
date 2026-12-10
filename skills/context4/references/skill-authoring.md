# Context4 Skill Pack Authoring & Reading

Personal skill pack authoring is available to verified member OAuth grants on unified `/mcp` when enabled; organization packs are authored by organization managers via `/org-admin-mcp`.

## 1. Pack vs Skill & `slug` vs `pack_ref`

- **Pack** = versioned container and release unit (`me/<slug>` personal, `org/<slug>` organization; platform `context4/...` and third-party packs are read-only and refuse edits with `pack_not_authorable`).
- **Skill** = one Markdown body plus up to 10 `references/<name>.md` files inside a pack draft.
- **`context4_pack_create` takes a bare `slug`, NOT a `pack_ref`:** pass `slug: "my-skills"` to create `pack_ref: "me/my-skills"` at draft `0.1.0` (up to 20 personal packs per owner). Check `context4_pack_get(pack_ref: "me/<slug>")` first to reuse an existing pack. Omit `owner` for personal packs.

## 2. Editing Skills (`context4_skill_upsert` & `context4_skill_remove`)

- Pass `expected_revision` from `context4_pack_get` or the previous `context4_skill_upsert` answer (if an idempotent replay omits `revision`, read `context4_pack_get`).
- `body`: Markdown **without YAML frontmatter** (Context4 generates frontmatter; max 32 KiB per file). `description`: 1–1024 chars.
- `references`: **full replacement list** (up to 10 files matching `references/<name>.md`, max 32 KiB each; put JSON/tables inside `.md`). Preserve existing references you want to keep because upsert replaces the entire list.
- `context4_skill_remove(pack_ref:, expected_revision:, skill:)` removes a skill folder from the draft.

## 3. Content Validator Rules (Upsert & Release)

A refusal leaves the draft unchanged and reports `error_code`, `path`, and `detail`:

| Rule | Error Code | Requirement |
|---|---|---|
| No URL schemes or `www.` | `text_url` | No `https://`, `http://`, `tg://`, `mailto:`, `data:`, or `www.`. Write bare hosts (`linear.app/team`) or describe links in words. |
| No markup or images | `text_markup` | No HTML tags, comments, entities, or Markdown images outside inline code spans and fenced code blocks. |
| No hidden/control chars | `text_hidden_character` | Remove hidden/control characters (`U+FE0F` emoji variation selector is allowed). |
| No secrets | `text_secret` | Remove anything resembling a key, token, or credential. |
| No impersonation | `text_publisher_word` | Do not claim the pack is official or owned by the Context4 platform. |

### Tool & Skill Markers

- Tool marker: `context4-tool:<connector>.<operation>`
- Same-pack skill link: `context4-skill:<pack_ref>/<skill>` **WITHOUT `version:`** (`same_pack_link_has_version` if versioned; target must exist before release).
- Cross-pack skill link: `context4-skill:<pack_ref>/<skill> version:<semver>` (`skill_version_required` at release; shared packs cannot link `me/...` personal skills; no self-links).

## 4. Mandatory Preview & Release Workflow

1. Finish edits with `context4_skill_upsert` / `context4_skill_remove`.
2. Call `context4_pack_get(pack_ref: "<pack_ref>", diff: true)` (for example `me/<slug>` for a personal pack or `org/<slug>` for an organization pack) **after the final edit**. Show the line diff (as data) to the user and capture `draft_updated_at` and `review_digest`.
3. Ask the user to confirm release (releasing replaces the live version).
4. Call `context4_pack_release(pack_ref:, expected_draft_updated_at:, reviewed_digest:)`.
   - `review_required` → run `context4_pack_get(diff: true)` first.
   - `review_stale` / `draft_changed` → draft changed after preview; re-run `diff: true` and re-confirm.
   - `draft_invalid` → fix every finding in `issues` and repeat from step 2.
   - `release_consent_required` → organization pack release requires `skills.authoring.release` consent.
5. To share a personal pack with a team, guide the user to propose it in the workspace console (personal skill dependencies must be resolved first).

## 5. Reading Installed Skills

- `context4_list_skills(cursor?, limit?)` lists available skills.
- `context4_get_skill(skill_id:, path?, compact?, via?, search_id?)`: `compact: true` omits tool schemas while keeping names, classes, and connection status; `path` reads a single reference file; `via` supplies the pinned cross-pack chain (`SKILL_VIA_INVALID` on mismatch).
