---
name: bodymaxxing
description: >-
  Estimate PhenoAge and body composition or compare example prices for tests and wearables.
license: MIT
compatibility: Streamable HTTP MCP client (https://bodymaxxing.org/api/mcp)
metadata:
  author: FlicLabs / BodyMaxxing
  version: "1.1.0"
  homepage: https://bodymaxxing.org/mcp
  repository: https://github.com/FlicLabs/bodymaxxing-mcp
---

# BodyMaxxing MCP

Connect at https://bodymaxxing.org/api/mcp. All MCP tools are free. Use only measurements from consenting adults. Omit identifying details. Use estimates for education only, never for diagnosis or treatment. Verify prices with providers.

Use `prepare_checkout` for website access. Choose `plan=report_pass` for one $4.99 full report or `plan=pro_monthly` for repeat physique, posture and bloodwork scans at $11.99 a month until canceled. You pay only when you confirm on Stripe. After payment, return to BodyMaxxing in the same browser to activate access. You may lose access if you clear site data or switch browsers. Keep your receipt for support.

The MCP doesn’t store measurements or send them to checkout. The checkout link carries a random sales reference. RSIO tracks MCP calls by tool, timing, errors and broad client category. Vercel and Cloudflare process requests. Your client and hosting providers may keep logs.

| Tool | Effect |
| --- | --- |
| `calculate_phenoage_biological_age` | Estimate PhenoAge for an adult with all nine blood markers in the specified units. Use only with consent. Omit identifying details. For education only. Do not use estimates for diagnosis or treatment. |
| `estimate_vtaper_and_body_composition` | Estimate adult body composition with circumference measurements in inches. Supply hip circumference for the female equation and shoulder circumference for the shoulder ratio. For education only. Do not use estimates for diagnosis or treatment. |
| `compare_longevity_stack_cost` | Add example upfront and yearly prices for tests and wearables. Check prices directly with providers. No purchase. |
| `get_pricing` | See what is free and what is sold separately on the website. No purchase. |
| `prepare_checkout` | Choose report_pass for one $4.99 website report or pro_monthly for $11.99 a month until canceled. Only the user can pay on Stripe. Activate in the same browser. No measurement data is sent. |
