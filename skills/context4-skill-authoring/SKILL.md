---
name: context4-skill-authoring
description: Create or revise a reusable Context4 skill from a procedure the user asks to save, publish or share.
license: MIT
metadata:
  version: "1.4.0"
---

# Author a Context4 skill

1. Confirm the intended procedure and workspace using `context4`. Inspect the tools actually exposed to this OAuth connection. If authoring is unavailable, offer the draft text and the profile's personal packs editor if accessible. Report exactly where the draft was saved, if anywhere.
2. Use an existing appropriate pack or create a personal pack with `context4_pack_create`. Use organization authoring only when explicitly requested and available. Read the pack with `context4_pack_get`, including the selected skill when editing. Use the returned pack reference and revision.
3. Prepare the skill's trigger, prerequisites, steps, expected output and handling of errors or incomplete data. Keep credentials and private records out. Verify `context4-tool:<connector>.<operation>` and `context4-skill:<id>` markers against available skills and schemas. Preserve existing references when updating because upsert replaces them.
4. Write a draft with `context4_skill_upsert` and the last observed `expected_revision`. Report validation issues and missing connections. On `draft_changed`, read again and reconcile edits before retrying. Resolve conflicting changes with the user.
5. Show the resulting draft for review. Release only the exact draft the user approved, passing its `expected_draft_updated_at` to `context4_pack_release`. If the draft changes, review it again before releasing. Verify the release with the pack or skill read surface, and state the actual visibility.
6. To pass a personal pack to a team, guide the user through the organization's proposal in the workspace console. An administrator's approval creates an organization copy. Personal skill dependencies must be resolved before proposing.

[Authoring tools](@@CONTEXT4_DOCS_ORIGIN@@/docs/mcp-tools.md) · [Workspaces and packs](@@CONTEXT4_DOCS_ORIGIN@@/docs/workspaces.md).

[LICENSE](LICENSE) · [ATTRIBUTION](ATTRIBUTION.md)
