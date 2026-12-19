---
name: search-code-examples
description: "Find a code sample, cURL command, request payload, or response example for a Meta API in public developer documentation. Quote the official example and cite its page and section without signing in."
allowed-tools: mcp__plugin_discovery_meta_discovery__meta_discovery mcp__plugin_discovery_meta_discovery__meta_docs mcp__meta_discovery__meta_discovery mcp__meta_discovery__meta_docs
license: MIT
compatibility: Requires the read-only Meta Discovery MCP connection. No sign-in required.
---

# Search Code Examples

Use `meta_discovery` and `meta_docs` from the Meta Discovery MCP connection. Clients may show prefixed tool names. If the connection is unavailable, say so and point to the [plugin setup](../../README.md). Never ask for or include a real access token or app secret. Keep placeholders as published.

1. Identify the product, operation, and requested language or format. Call `meta_discovery` with `action: search_docs`, a `query` naming the product and operation, and `max_results: 8`. Choose up to three relevant guides or API references. If none answers the question, try one more search using the operation, endpoint path, or language.
2. Read each selected page with `meta_docs` using `action: full_document` and the returned `url`. If `offset + content_bytes < total_bytes`, use that sum for the next `offset`. Continue until you have the complete relevant section, including its code blocks and any documented response, or reach the end. If `agent_ready` is `false` or the read returns `DOC_NOT_AGENT_READY`, give the page URL without retrying it. Never quote a search preview as code.
3. Return the relevant code exactly as published, with the page title, section, and URL. Explain what it does and which documented placeholders the user must supply. Label any correction, translation, or example you write yourself separately; do not present it as the official example. Never fill in omitted values or fabricate a response.
4. If no published example matches, say what was missing and link the closest relevant documentation. Do not claim to have run the example or inspected the user's assets.
