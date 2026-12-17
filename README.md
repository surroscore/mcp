# SurroScore MCP server

Surrogate pay and requirements that US surrogacy agencies publish, state by state, inside Claude, ChatGPT and any MCP client. Built for surrogacy agencies.

**Address:** `https://surroscore.com/mcp` (remote, Streamable HTTP)

Free · no sign-in · read-only · no surrogate data

Full guide: [surroscore.com/mcp-server.html](https://surroscore.com/mcp-server.html)

## Connect

- **Claude:** Customize > Connectors > Add custom connector. Name it SurroScore, paste the address, choose No sign-in.
- **ChatGPT (web):** chatgpt.com/plugins, press +, then Add custom MCP server. Paste the address, choose No authentication.
- **Claude Code:** `claude mcp add --transport http surroscore https://surroscore.com/mcp`
- **Cursor, VS Code and other clients:**

```json
{
  "mcpServers": {
    "surroscore": { "type": "http", "url": "https://surroscore.com/mcp" }
  }
}
```

## Tools

| Tool | What it answers |
|---|---|
| `pay_benchmark` | Where a base pay figure ranks among agencies that publish pay in a state, with the median and middle half |
| `pay_changes` | Pay, benefit and requirement changes seen on agencies' own websites in the monthly scan |
| `requirements_benchmark` | How a maximum BMI, age limit and excluded states compare with other agencies |
| `insurance_check` | Which 2027 marketplace insurers in a state exclude a member's surrogate pregnancy, in the insurer's own words |
| `find_agency` | An agency's SurroScore page and the pay it publishes |
| `site_audit_preview` | How many things the monthly scan found to check on an agency's website |

Agencies that claimed their SurroScore page also get `site_audit`, `profile_check` and `surrogate_demand` through a personal connector link. Claim your page from the [directory](https://surroscore.com/directory.html).

## Example questions

- "How does a $55,000 first-time base compare in Texas?"
- "How many agencies accept a BMI above 32?"
- "Which Wyoming marketplace plans exclude surrogacy?"

## What it is and isn't

- Published figures only: from agencies' own websites and agencies that confirmed them with SurroScore. Never an estimate, and no figure for Louisiana or Nebraska.
- Nothing about surrogates. Demand by state is anonymous counts; under 5 shows as "fewer than 5".
- Ratings aren't for sale. Connecting changes nothing about an agency's rating or directory position.

Also in the [official MCP registry](https://registry.modelcontextprotocol.io) as `com.surroscore/agencies`.

Questions or a wrong figure: info@surroscore.com

This repo holds documentation only; the server runs at surroscore.com.
