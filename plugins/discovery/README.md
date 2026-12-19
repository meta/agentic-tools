# Meta Discovery

Find official Meta developer documentation and discover Meta MCP servers. The plugin bundles one read-only MCP connection that does not require a Meta sign-in. It does not connect to product servers or access or change your apps or accounts.

## Install

In Claude Code, add the Meta marketplace and install `discovery@meta`:

```bash
claude plugin marketplace add https://raw.githubusercontent.com/meta/agentic-tools/HEAD/marketplaces/meta/.claude-plugin/marketplace.json
claude plugin install discovery@meta
```

To test in Cursor from a local checkout, copy or symlink this plugin folder to `~/.cursor/plugins/local/discovery`, then run **Developer: Reload Window**.

For a manual connection, use the Streamable HTTP URL in [the MCP configuration](.mcp.json). No tokens are required.

## What you can do

- `meta_discovery`: Search public Meta developer docs (`search_docs`) or list Meta MCP servers in the public catalog (`list_mcp_servers`). The catalog is not exhaustive and does not indicate which servers your account can access.
- `meta_docs`: Read a public developer documentation page (`full_document`).

## Skills

- [Search Docs](skills/search-docs/SKILL.md): Find official guides, references, or tutorials and answer from the relevant pages.
- [Search Code Examples](skills/search-code-examples/SKILL.md): Find and quote an official API example with its source page and section.

Both use only Meta Discovery MCP. In Claude Code, use `/discovery:search-docs` or `/discovery:search-code-examples` to select the public-docs version if you also have the DevTools plugin installed.

## Feedback

Report plugin issues in the [Agentic Tools issue tracker](https://github.com/meta/agentic-tools/issues).
