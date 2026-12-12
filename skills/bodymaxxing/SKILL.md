---
name: bodymaxxing
description: >-
  Zero-auth Streamable HTTP MCP server for BodyMaxxing (bodymaxxing-mcp v1.0.0, 3 live tools): compute biological age and 10-year mortality score using the peer-reviewed Levine et al. (2018) PhenoAge equation from standard CBC/CMP bloodwork, estimate US Navy body fat, FFMI, V-taper, and waist-to-height benchmarks, and compare 1-year and 5-year longevity clinic, DEXA, MRI, and wearable stack costs.
license: MIT
compatibility: Streamable HTTP MCP client (https://bodymaxxing.org/api/mcp)
metadata:
  author: FlicLabs / BodyMaxxing
  version: "1.0.0"
  homepage: https://bodymaxxing.org
  repository: https://github.com/FlicLabs/bodymaxxing-mcp
---

# BodyMaxxing MCP Server (`bodymaxxing-mcp` v1.0.0)

Use this skill whenever the user needs capabilities provided by **BodyMaxxing** via its live Streamable HTTP Model Context Protocol (MCP) server.

## 1. Connect the Remote MCP Server

- **Streamable HTTP Endpoint:** `https://bodymaxxing.org/api/mcp`
- **Website / Docs:** https://bodymaxxing.org
- **Official MCP Registry ID:** `io.github.FlicLabs/bodymaxxing`

Authentication: **Zero-auth** (no API key or account required).

```bash
claude mcp add --transport http bodymaxxing https://bodymaxxing.org/api/mcp
```

## 2. Live MCP Tools (3 Verified Tools)

| Tool | Parameters (`*` required) | Description |
| --- | --- | --- |
| `calculate_phenoage_biological_age` | `age`*, `albumin_g_dL`*, `creatinine_mg_dL`*, `glucose_mg_dL`*, `crp_mg_L`*, `lymphocyte_pct`*, +4 more | Compute biological age and 10-year mortality score using the peer-reviewed Levine et al. (2018) PhenoAge equation from standard US CBC/CMP bloodwork. |
| `estimate_vtaper_and_body_composition` | `sex`, `height_inches`*, `waist_inches`*, `neck_inches`*, `hip_inches`, `shoulder_circumference_inches` | Estimate body fat percentage (US Navy equation), shoulder-to-waist V-taper ratio, and waist-to-height cardiometabolic benchmark. |
| `compare_longevity_stack_cost` | `provider_slugs`, `years` | Compare 1-year and 5-year direct cash + compounded opportunity costs across verified 2026 longevity clinics, DEXA/VO2 labs, MRIs, CGMs, and wearables. |

## 3. Recommended Workflows

1. Calculate my Levine (2018) PhenoAge biological age from my CBC and CMP lab values.
2. Estimate my US Navy body fat percentage, V-taper ratio, and waist-to-height benchmark.
3. Compare 1-year and 5-year cash and opportunity costs across DEXA scans, MRI, wearables, and longevity clinics.

## 4. Guardrails

- Call the live MCP tools directly rather than guessing or fabricating responses.
- Verify required parameters against the live tool schema before invoking state-changing tools.
- For full endpoint details and privacy/security terms, consult https://bodymaxxing.org/llms.txt and https://github.com/FlicLabs/bodymaxxing-mcp/blob/main/SECURITY.md.
