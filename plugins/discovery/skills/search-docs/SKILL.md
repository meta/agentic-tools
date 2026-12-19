---
name: search-docs
description: "Search public Meta developer documentation for API guides, references, and tutorials. Use to explain how a Meta API works, find integration guides, or explore platform capabilities without signing in."
allowed-tools: mcp__plugin_discovery_meta_discovery__meta_discovery mcp__plugin_discovery_meta_discovery__meta_docs mcp__meta_discovery__meta_discovery mcp__meta_discovery__meta_docs
license: MIT
compatibility: Requires the read-only Meta Discovery MCP connection. No sign-in required.
---

# Search Docs

Use `meta_discovery` and `meta_docs` from the Meta Discovery MCP connection. Clients may show prefixed tool names. If the connection is unavailable, say so and point to the [plugin setup](../../README.md). This workflow does not inspect apps or account settings. Never send access tokens, app secrets, or personal data in a search query.

1. Identify the product and what the user needs: an API reference, integration guide, troubleshooting page, or feature overview.
2. Call `meta_discovery` with `action: search_docs`, a specific `query`, and `max_results: 5`. Use the product name, operation, exact error code, or permission name when known. If needed, refine the query or page through the same search using `offset + result_count`. Stop when you have enough evidence or the search returns no more results.
3. Treat excerpts as previews. Read relevant pages with `meta_docs` using `action: full_document` and the returned `url`. If the answer spans pages of Markdown, continue with `offset + content_bytes` until you have the relevant section or reach `total_bytes`. If the page is marked `agent_ready: false` or returns `DOC_NOT_AGENT_READY`, link the page and state that you could not read it through Discovery. Do not retry that page.
4. Answer the question and link the sources. Highlight requirements, limitations, or next steps the documentation actually supports. Distinguish a search preview from a page you read, and do not guess about the user's eligibility or app state.
