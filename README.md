# BodyMaxxing — Levine PhenoAge, Body Composition & Longevity MCP

[![FlicLabs/bodymaxxing-mcp MCP server](https://glama.ai/mcp/servers/FlicLabs/bodymaxxing-mcp/badges/score.svg)](https://glama.ai/mcp/servers/FlicLabs/bodymaxxing-mcp) [![skills.sh](https://img.shields.io/badge/skills.sh-bodymaxxing--mcp-111827)](https://skills.sh/fliclabs/bodymaxxing-mcp) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.FlicLabs%2Fbodymaxxing-2563eb)](https://registry.modelcontextprotocol.io/v0/servers?search=bodymaxxing) [![Validate Manifests & Skills](https://github.com/FlicLabs/bodymaxxing-mcp/actions/workflows/validate.yml/badge.svg)](https://github.com/FlicLabs/bodymaxxing-mcp/actions/workflows/validate.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Zero-auth Streamable HTTP MCP server for BodyMaxxing (bodymaxxing-mcp v1.0.0, 3 live tools): compute biological age and 10-year mortality score using the peer-reviewed Levine et al. (2018) PhenoAge equation from standard CBC/CMP bloodwork, estimate US Navy body fat, FFMI, V-taper, and waist-to-height benchmarks, and compare 1-year and 5-year longevity clinic, DEXA, MRI, and wearable stack costs.

- **Remote MCP Endpoint:** `https://bodymaxxing.org/api/mcp`
- **Live Server Info:** `bodymaxxing-mcp` `v1.0.0` (3 verified live tools)
- **Official MCP Registry:** `io.github.FlicLabs/bodymaxxing`
- **Website & Documentation:** [https://bodymaxxing.org](https://bodymaxxing.org)
- **Privacy & Security:** [https://github.com/FlicLabs/bodymaxxing-mcp/blob/main/SECURITY.md](https://github.com/FlicLabs/bodymaxxing-mcp/blob/main/SECURITY.md) · [SECURITY.md](./SECURITY.md)

---

## Install as a Plugin or Agent Skill

### Claude Code Plugin Marketplace (MCP Server + Skill)
```text
/plugin install bodymaxxing --marketplace FlicLabs/bodymaxxing-mcp
```
Or add the marketplace first:
```text
/plugin marketplace add FlicLabs/bodymaxxing-mcp
/plugin install bodymaxxing@bodymaxxing
```

### Universal Agent Skills CLI (`npx skills`)
Works across Claude Code, Codex, Cursor, Windsurf, OpenClaw, OpenCode, Antigravity, and other Agent Skills clients:
```bash
npx skills add FlicLabs/bodymaxxing-mcp
```

### Validated Multi-Client Manifests Included
- **Official MCP Registry & Glama:** `server.json` (`io.github.FlicLabs/bodymaxxing`) + `glama.json`
- **Claude Code:** `.claude-plugin/marketplace.json` + `.claude-plugin/plugin.json` + `.mcp.json`
- **OpenAI Codex:** `.codex-plugin/plugin.json` + `.mcp.json`
- **Cursor:** `.cursor-plugin/marketplace.json` + `.cursor-plugin/plugin.json` + `mcp.json`
- **Open Agent Plugins 1.0.0:** `plugin.json` + `mcp.json` + `skills/bodymaxxing/SKILL.md`

---

## Connect the Remote MCP Server (All Clients)

> **Zero-Auth:** No API key or account signup is required to connect and call tools.

### Claude Code
```bash
claude mcp add --transport http bodymaxxing https://bodymaxxing.org/api/mcp
```

### Claude Desktop
1. Open **Settings → Connectors → Add custom connector** and enter `https://bodymaxxing.org/api/mcp`.
2. Or add via `mcp-remote` in `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "bodymaxxing": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://bodymaxxing.org/api/mcp"]
    }
  }
}
```

### OpenAI Codex
```bash
codex mcp add bodymaxxing --url https://bodymaxxing.org/api/mcp
```
Or add to `~/.codex/config.toml`:
```toml
[mcp_servers.bodymaxxing]
url = "https://bodymaxxing.org/api/mcp"
```

### Cursor
[![Install in Cursor](https://img.shields.io/badge/Cursor-Install%20BodyMaxxing%20MCP-111827)](https://cursor.com/en/install-mcp?name=bodymaxxing&config=eyJ1cmwiOiAiaHR0cHM6Ly9ib2R5bWF4eGluZy5vcmcvYXBpL21jcCJ9)

Or add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):
```json
{
  "mcpServers": {
    "bodymaxxing": {
      "url": "https://bodymaxxing.org/api/mcp"
    }
  }
}
```

### Windsurf
Add to `~/.codeium/windsurf/mcp_config.json`:
```json
{
  "mcpServers": {
    "bodymaxxing": {
      "serverUrl": "https://bodymaxxing.org/api/mcp"
    }
  }
}
```

### Cline
Add to `cline_mcp_settings.json`:
```json
{
  "mcpServers": {
    "bodymaxxing": {
      "type": "streamableHttp",
      "url": "https://bodymaxxing.org/api/mcp",
      "disabled": false
    }
  }
}
```

### Roo Code
Add to `.roo/mcp.json` or `mcp_settings.json`:
```json
{
  "mcpServers": {
    "bodymaxxing": {
      "type": "streamable-http",
      "url": "https://bodymaxxing.org/api/mcp"
    }
  }
}
```

### OpenCode
Add to `opencode.json`:
```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "bodymaxxing": {
      "type": "remote",
      "url": "https://bodymaxxing.org/api/mcp",
      "enabled": true
    }
  }
}
```

### OpenClaw
Add to `~/.openclaw/openclaw.json`:
```json
{
  "mcp": {
    "servers": {
      "bodymaxxing": {
        "url": "https://bodymaxxing.org/api/mcp",
        "transport": "streamable-http"
      }
    }
  }
}
```

### VS Code (GitHub Copilot)
[![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20BodyMaxxing%20MCP-007ACC)](https://vscode.dev/redirect/mcp/install?name=bodymaxxing&config=%7B%22name%22%3A%20%22bodymaxxing%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A//bodymaxxing.org/api/mcp%22%7D)

Or add to `.vscode/mcp.json`:
```json
{
  "servers": {
    "bodymaxxing": {
      "type": "http",
      "url": "https://bodymaxxing.org/api/mcp"
    }
  }
}
```

### Zed
Add to Zed `settings.json`:
```json
{
  "context_servers": {
    "bodymaxxing": {
      "url": "https://bodymaxxing.org/api/mcp"
    }
  }
}
```

### Antigravity
Add to `~/.gemini/config/mcp_config.json`:
```json
{
  "mcpServers": {
    "bodymaxxing": {
      "url": "https://bodymaxxing.org/api/mcp"
    }
  }
}
```


---

## Verified Live MCP Tools (3 Tools)

Documented directly from live `POST https://bodymaxxing.org/api/mcp` JSON-RPC `tools/list` (`bodymaxxing-mcp` v1.0.0):

| Tool | Parameters (`*` required) | Description |
| --- | --- | --- |
| `calculate_phenoage_biological_age` | `age`*, `albumin_g_dL`*, `creatinine_mg_dL`*, `glucose_mg_dL`*, `crp_mg_L`*, `lymphocyte_pct`*, +4 more | Compute biological age and 10-year mortality score using the peer-reviewed Levine et al. (2018) PhenoAge equation from standard US CBC/CMP bloodwork. |
| `estimate_vtaper_and_body_composition` | `sex`, `height_inches`*, `waist_inches`*, `neck_inches`*, `hip_inches`, `shoulder_circumference_inches` | Estimate body fat percentage (US Navy equation), shoulder-to-waist V-taper ratio, and waist-to-height cardiometabolic benchmark. |
| `compare_longevity_stack_cost` | `provider_slugs`, `years` | Compare 1-year and 5-year direct cash + compounded opportunity costs across verified 2026 longevity clinics, DEXA/VO2 labs, MRIs, CGMs, and wearables. |

---

## Machine Discovery Endpoints

| Standard | Live URL |
| --- | --- |
| Streamable HTTP MCP Endpoint | [`https://bodymaxxing.org/api/mcp`](https://bodymaxxing.org/api/mcp) |
| MCP Discovery Manifest | [`https://bodymaxxing.org/.well-known/mcp.json`](https://bodymaxxing.org/.well-known/mcp.json) |
| LLM Documentation | [`https://bodymaxxing.org/llms.txt`](https://bodymaxxing.org/llms.txt) |

---

## Security, Privacy & License

- **Security:** See [SECURITY.md](./SECURITY.md) for responsible disclosure and architecture details.
- **Privacy:** [https://github.com/FlicLabs/bodymaxxing-mcp/blob/main/SECURITY.md](https://github.com/FlicLabs/bodymaxxing-mcp/blob/main/SECURITY.md)
- **Changelog:** See [CHANGELOG.md](./CHANGELOG.md)
- **License:** [MIT](./LICENSE)
