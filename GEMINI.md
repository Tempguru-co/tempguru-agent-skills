# TempGuru compatibility extension

This legacy extension retains its existing MCP connection. For current installation instructions, use the [canonical MCP repository](https://github.com/Tempguru-co/tempguru-mcp#connect).

Current workflow and policies live in [Tempguru-co/tempguru-mcp](https://github.com/Tempguru-co/tempguru-mcp), not this compatibility repository.

Load the canonical skill through the MCP skill resource or the corresponding URL:
- `https://tempguru.co/.well-known/skills/event-staffing-ordering/SKILL.md`
- `https://tempguru.co/.well-known/skills/event-staffing-compliance/SKILL.md`

Discover the connected server's current tools instead of using a frozen tool-name list. Read `get_policies` for booking terms and response timing. Rates, market matching and compliance guidance come from live tools. An estimate or catalog match is not a reservation or confirmed availability.

The MCP quote handoff does not accept contact details. The buyer opens the returned form, reviews it, enters their own details and submits it personally. If the canonical skill or tools cannot be loaded, say what is unavailable and use https://tempguru.co/get-staffing; do not reconstruct the workflow from this repository's historical examples or legacy schema.

Keep integrations and the license intact. Do not add current facts or policy copies here; make canonical changes in the MCP repository.
