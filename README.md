# BodyMaxxing MCP

Estimate PhenoAge and body composition or compare example prices for tests and wearables.

[Try a free example](https://bodymaxxing.org/mcp) · [Server card](https://bodymaxxing.org/.well-known/mcp/server-card.json) · [Registry manifest](https://bodymaxxing.org/.well-known/server.json)

## Connect over Streamable HTTP

```json
{
  "mcpServers": {
    "bodymaxxing": {
      "type": "http",
      "url": "https://bodymaxxing.org/api/mcp"
    }
  }
}
```

Connect at https://bodymaxxing.org/api/mcp. All MCP tools are free. Use only measurements from consenting adults. Omit identifying details. Use estimates for education only, never for diagnosis or treatment. Verify prices with providers.

Use `prepare_checkout` for website access. Choose `plan=report_pass` for one $4.99 full report or `plan=pro_monthly` for repeat physique, posture and bloodwork scans at $11.99 a month until canceled. You pay only when you confirm on Stripe. After payment, return to BodyMaxxing in the same browser to activate access. You may lose access if you clear site data or switch browsers. Keep your receipt for support.

The MCP doesn’t store measurements or send them to checkout. The checkout link carries a random sales reference. RSIO tracks MCP calls by tool, timing, errors and broad client category. Vercel and Cloudflare process requests. Your client and hosting providers may keep logs.

## Tools

| Tool | Effect |
| --- | --- |
| `calculate_phenoage_biological_age` | Estimate PhenoAge for an adult with all nine blood markers in the specified units. Use only with consent. Omit identifying details. For education only. Do not use estimates for diagnosis or treatment. |
| `estimate_vtaper_and_body_composition` | Estimate adult body composition with circumference measurements in inches. Supply hip circumference for the female equation and shoulder circumference for the shoulder ratio. For education only. Do not use estimates for diagnosis or treatment. |
| `compare_longevity_stack_cost` | Add example upfront and yearly prices for tests and wearables. Check prices directly with providers. No purchase. |
| `get_pricing` | See what is free and what is sold separately on the website. No purchase. |
| `prepare_checkout` | Choose report_pass for one $4.99 website report or pro_monthly for $11.99 a month until canceled. Only the user can pay on Stripe. Activate in the same browser. No measurement data is sent. |

## Run a free example

```sh
curl -sS https://bodymaxxing.org/api/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_longevity_stack_cost","arguments":{}}}'
```

[Website](https://bodymaxxing.org) · [Privacy](https://bodymaxxing.org/privacy) · [License](LICENSE)
