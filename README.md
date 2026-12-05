# TempGuru Agent Skills — compatibility repository

This repository is superseded by [Tempguru-co/tempguru-mcp](https://github.com/Tempguru-co/tempguru-mcp). Current skill content, tool contracts and generated discovery files are maintained there. Existing skill names and integration paths remain available as compatibility pointers.

This repository does not own current company facts, pricing, fees, response times or operating policies. Retrieve current booking terms with `get_policies`; use the canonical skills and live tool results for the workflow.

## Install the canonical skills

For an existing skills CLI installation, select only the skills and agents you use:

```bash
npx skills add Tempguru-co/tempguru-mcp --skill event-staffing-ordering event-staffing-compliance --agent claude-code codex
```

The canonical source directories are [ordering](https://github.com/Tempguru-co/tempguru-mcp/tree/main/skills/event-staffing-ordering) and [compliance](https://github.com/Tempguru-co/tempguru-mcp/tree/main/skills/event-staffing-compliance). See the [MCP README](https://github.com/Tempguru-co/tempguru-mcp#connect) for plugin, Gemini, Hermes and other supported installation routes.

Existing installations are not refreshed by changing this README. Use your installer to migrate the selected skills; preserve unrelated skills and integrations.

## Current sources

| Resource | Owner |
|---|---|
| Skill source and releases | [tempguru-mcp](https://github.com/Tempguru-co/tempguru-mcp) |
| Live MCP tools and skill resources | `https://mcp.tempguru.co/mcp` |
| Live server card | [Current server card](https://mcp.tempguru.co/.well-known/mcp/server-card.json) |
| Current REST contract | [OpenAPI](https://mcp.tempguru.co/openapi.json) |
| Booking and response policies | MCP `get_policies` |
| Buyer-operated quote fallback | [TempGuru form](https://tempguru.co/get-staffing) |

The files under `skills/`, `.agents/skills/` and `.kimi/skills/` are compatibility pointers, not a second copy of current skill content. Existing MCP transport configuration and the MIT license are preserved. The legacy JSON schema and worked examples remain historical compatibility records; they are not the current API contract or policy guidance.

No workflow synchronizes this repository from the canonical MCP source. The existing Hashgraph publication workflow remains disabled.
