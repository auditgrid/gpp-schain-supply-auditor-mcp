# US IAB GPP 20-State & OpenRTB schain Supply-Path Auditor — Remote MCP Server

Remote **Streamable HTTP MCP server** and ready-to-import **daily `n8n` Slack workflow** for bit-level **IAB GPP v1.1** (Zeckendorf Fibonacci header, US National `usnat`, **20 US state privacy sections**, MSPA modes, GPC sub-segments, legacy USPv1) and **OpenRTB `schain` v1.0** multi-hop verification against `ads.txt` / `app-ads.txt` and `sellers.json`.

- **Apify Store Listing:** https://apify.com/auditgrid/gpp-schain-supply-auditor
- **Remote MCP Endpoint (`POST`):** `https://auditgrid--gpp-schain-supply-auditor.apify.actor/mcp`
- **Interactive Live Demo (`$0` preview):** https://auditgrid--gpp-schain-supply-auditor.apify.actor/demo
- **EU Companion Actor (TCF v2.3/v2.4):** https://apify.com/auditgrid/tcf-supply-path-auditor
- **Maintainer:** AuditGrid (`https://auditgrid.github.io/local-audit-tools/`)

---

## Quick Connect (Claude Desktop, Claude Code, Cursor, Windsurf)

Generate a scoped Apify API token at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations).

```json
{
  "mcpServers": {
    "gpp-schain-supply-auditor": {
      "url": "https://auditgrid--gpp-schain-supply-auditor.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Claude Code CLI

```bash
claude mcp add --transport http gpp-schain-supply-auditor \
  https://auditgrid--gpp-schain-supply-auditor.apify.actor/mcp \
  --header "Authorization: Bearer YOUR_APIFY_TOKEN"
```

---

## Exposed MCP Tools

1. **`audit_gpp_privacy_string`** — Decodes Base64URL Zeckendorf Fibonacci header + US National (`usnat`) + 20 state privacy sections (`ID 8..27`), MSPA flags, GPC sub-segments, legacy `uspv1`, and detects EU `tcfeuv2`.
2. **`validate_openrtb_schain`** — Cross-checks dict or serialized `schain` hops (`asi`, `sid`, `hp`, `domain`) against publisher `ads.txt`/`app-ads.txt` and each exchange's `sellers.json`, flagging GAM MCM `PUBLISHER`-only intermediary bugs, loops, and broken `hp` flags.
3. **`audit_us_programmatic_bundle`** — Combined GPP + `schain` compliance and DV360/TTD bid-drop risk audit for one bid request.

## Fail-Closed Pay-Per-Event Pricing

| PPE Event | Price (USD) | Charged When | `$0.000` Waived When |
| --- | --- | --- | --- |
| `gpp_string_audit` | **`$0.005`** | Valid IAB GPP v1.1 string decoded | Malformed input or duplicate `requestId` |
| `schain_graph_audit` | **`$0.002`** | Valid `schain` graph validated | Empty/malformed/unreachable error or duplicate `requestId` |
| `us_privacy_bundle_audit` | **`$0.005`** | Combined GPP + `schain` audit | Error or duplicate `requestId` |

## Ready-to-Import `n8n` Workflow

Import [`n8n/us-gpp-schain-revenue-guard.workflow.json`](./n8n/us-gpp-schain-revenue-guard.workflow.json) for automated daily alerts (`#adops-us-privacy`).

- **License:** MIT License ([LICENSE](./LICENSE)) covers connector manifests, documentation, and the `n8n` workflow template.
