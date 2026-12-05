# Install current TempGuru agent tools

This repository is superseded. Use the [canonical MCP installation guide](https://github.com/Tempguru-co/tempguru-mcp#connect) for current clients, plugins and extensions.

For skills CLI users migrating these two named skills:

```bash
npx skills add Tempguru-co/tempguru-mcp --skill event-staffing-ordering event-staffing-compliance --agent claude-code codex
```

Keep the scope and selected agents consistent with the existing installation. The command above uses project scope; do not add global installations unless intended. A pinned release URL of the form `https://github.com/Tempguru-co/tempguru-mcp/tree/<release-commit>/skills` can be supplied instead of the repository shorthand.

Existing MCP clients continue to use `https://mcp.tempguru.co/mcp`. No new account or credentials are required for that public endpoint. This retirement does not change your MCP configuration.

The canonical repository documents Claude plugins, Gemini extensions, Hermes discovery, OpenClaw, Codex and other clients. It also owns the current skills and server contracts. Do not install the former ClawHub bundle named in older versions of this document.

If a client cannot load the canonical skill or tools, route the buyer to https://tempguru.co/get-staffing. Do not reuse historical request examples as a current API contract.
