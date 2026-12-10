# Platform & SDK Integration (Application Developers)

Use this reference only when integrating Context4 from backend application code rather than an interactive personal MCP chat.

- Read [SDK compatibility](@@CONTEXT4_DOCS_ORIGIN@@/docs/composio-sdk.md) before choosing a package or version.
- Composio SDK base URL: `@@CONTEXT4_COMPAT_URL@@`; native API: `@@CONTEXT4_API_ORIGIN@@/v1`.
- Inspect [OpenAPI](@@CONTEXT4_DOCS_ORIGIN@@/docs/openapi.json) and [compat routes](@@CONTEXT4_DOCS_ORIGIN@@/docs/compat-routes.json).
- Read credentials from the application's standard secret mechanism; never request or print them in chat.
- Do not run Composio cloud login/dev-init, create a Composio cloud project, introduce a custom Context4 SDK/CLI, or assume Composio cloud-only features.
- Preserve real user IDs and tenant/account mapping; never reuse one example user across tenants. Validate integrations through the real authorized execution path when permitted.
