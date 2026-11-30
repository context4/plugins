---
name: context4-workflows
description: Complete Context4 tasks spanning multiple services, such as matching CRM deals to Linear tasks or calls.
license: MIT
metadata:
  version: "1.4.0"
---

# Context4 workflows

1. Determine the outcome and the systems. Follow `context4` for workspace, tool, skill and account discovery. Load a relevant skill for each service when MCP returns one. Fetch current schemas and use eligible connections in the intended workspace.
2. Read the minimum necessary fields and time range across services. Independent reads may run together within supported limits. Respect pagination, rate limits and returned coverage; an incomplete read cannot prove that a matching record is absent.
3. Match on shared stable identifiers or validated business keys. Never use an ID from one service as another service's ID. For CRM deals and Linear issues, prefer a stored cross-reference or an unambiguous link. Report multiple or unverifiable matches separately from confirmed unmatched results. See [Matching and recovery](references/matching.md).
4. Perform only writes or sends requested by the user, using actual schemas, selected accounts and documented idempotency. If a write times out, inspect the execution and provider state before retrying. Report completed, failed, pending and skipped results separately.
5. Cite safe record references or counts and explain gaps. Keep unnecessary personal data out of outputs. A one-time task creates no scheduled workflow.

[Examples](@@CONTEXT4_DOCS_ORIGIN@@/docs/business-cases.md) · [Provider guidance](@@CONTEXT4_DOCS_ORIGIN@@/docs/agent-providers.md).

[LICENSE](LICENSE) · [ATTRIBUTION](ATTRIBUTION.md)
