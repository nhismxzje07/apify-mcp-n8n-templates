# Browserless Apify MCP Data Tools & n8n Automation Templates

4 ultra-fast, browserless Apify Actors built for B2B lead enrichment, App Store ASO pain-point mining, GitHub cash bounty tracking, and Hacker News startup signal radar. Every Actor runs in **2.4–4.7 seconds**, uses **<150 MB RAM** (no headless Chrome overhead), exposes an **MCP server tool** for Claude/Cursor/n8n AI Agents, and enforces strict **Zero-Charge-on-Error Pay-Per-Event (PPE)** (results are pushed before charging; failed or empty items cost 0 USD).

---

## Live Actors & 1-Click Try-It Examples

| Actor | Store | Live Example | Benchmark | PPE (Pay-Per-Event) |
|-------|-------|--------------|-----------|---------------------|
| **seo-tech-lead-enricher** | [apify.com/nhismxzje/seo-tech-lead-enricher](https://apify.com/nhismxzje/seo-tech-lead-enricher) | [saas-domain-lead-enrichment](https://apify.com/nhismxzje/seo-tech-lead-enricher/examples/saas-domain-lead-enrichment) | 4.68s · 147.7 MB peak RAM | `domain-enriched`: 0.0080 USD (Free) / 0.0065 USD (Bronze) / 0.0055 USD (Silver) / 0.0045 USD (Gold) |
| **appstore-aso-intel** | [apify.com/nhismxzje/appstore-aso-intel](https://apify.com/nhismxzje/appstore-aso-intel) | [habit-tracker-aso-painpoints](https://apify.com/nhismxzje/appstore-aso-intel/examples/habit-tracker-aso-painpoints) | 2.61s · 45.3 MB peak RAM | `app-analyzed`: 0.0050 + `review-batch`: 0.0030 USD (Free) / 0.0042 + 0.0025 USD (Bronze) / 0.0035 + 0.0020 USD (Silver) / 0.0028 + 0.0015 USD (Gold) |
| **github-bounty-oss-radar** | [apify.com/nhismxzje/github-bounty-oss-radar](https://apify.com/nhismxzje/github-bounty-oss-radar) | [high-value-github-cash-bounties](https://apify.com/nhismxzje/github-bounty-oss-radar/examples/high-value-github-cash-bounties) | 4.58s · 44.7 MB peak RAM | `bounty-extracted`: 0.0050 USD (Free) / 0.0045 USD (Bronze) / 0.0040 USD (Silver) / 0.0030 USD (Gold) |
| **hn-startup-signal-radar** | [apify.com/nhismxzje/hn-startup-signal-radar](https://apify.com/nhismxzje/hn-startup-signal-radar) | [daily-show-hn-startup-leads](https://apify.com/nhismxzje/hn-startup-signal-radar/examples/daily-show-hn-startup-leads) | 2.44s · 46.4 MB peak RAM | `signal-extracted`: 0.0040 USD (Free) / 0.0035 USD (Bronze) / 0.0030 USD (Silver) / 0.0025 USD (Gold) |

---

## Ready-to-Import n8n Workflow Templates

| Workflow | Raw JSON URL | Description |
|----------|--------------|-------------|
| `workflows/01-hn-to-b2b-lead-enrichment.json` | [Raw](https://raw.githubusercontent.com/nhismxzje07/apify-mcp-n8n-templates/main/workflows/01-hn-to-b2b-lead-enrichment.json) | Daily Show HN launches chained directly into SEO, tech-stack & public contact enrichment (~0.01 USD/lead on paid tiers). |
| `workflows/02-github-high-value-bounties-alert.json` | [Raw](https://raw.githubusercontent.com/nhismxzje07/apify-mcp-n8n-templates/main/workflows/02-github-high-value-bounties-alert.json) | Automated alert pipeline for high-value USD cash bounties on GitHub with parsed reward & competition metrics. |
| `workflows/03-appstore-competitor-painpoints-digest.json` | [Raw](https://raw.githubusercontent.com/nhismxzje07/apify-mcp-n8n-templates/main/workflows/03-appstore-competitor-painpoints-digest.json) | Weekly App Store competitor 1–3 star review churn & pain-point digest. |

### 3-Step n8n Import Guide
1. **Download/Import from URL** — In n8n: Workflows → Import → From URL → paste the Raw JSON URL above.
2. **Set `APIFY_TOKEN` environment variable** in n8n (Settings → Environment Variables) — zero hardcoded credentials.
3. **Click Execute** to test, then **Enable Schedule** for production runs.

---

## Connect All 4 Tools via MCP (Claude Desktop / Cursor / Windsurf / n8n AI Agent)

Reference `mcp/mcp.json` in this repo. Add this snippet to your MCP client config:

```json
{
  "mcpServers": {
    "apify-actors": {
      "command": "npx",
      "args": ["-y", "@apify/mcp-server"],
      "env": {
        "APIFY_TOKEN": "<your-apify-token>",
        "MCP_TOOLS": "actors,nhismxzje/seo-tech-lead-enricher,nhismxzje/appstore-aso-intel,nhismxzje/github-bounty-oss-radar,nhismxzje/hn-startup-signal-radar"
      }
    }
  }
}
```

Or use the direct SSE endpoint:
```
https://mcp.apify.com?tools=actors,nhismxzje/seo-tech-lead-enricher,nhismxzje/appstore-aso-intel,nhismxzje/github-bounty-oss-radar,nhismxzje/hn-startup-signal-radar
```

### Example Natural-Language Prompts for AI Agents
- *"Fetch today's Show HN posts, enrich each with tech stack, SEO metrics, and public contact emails, then save to my Airtable leads base."*
- *"Scan GitHub for open cash bounties over $500, parse reward amount and competition level, and send me a Slack alert for any new high-value ones."*
- *"Analyze my top 3 App Store competitors' 1–3 star reviews from the last 30 days, extract recurring pain points, and generate a prioritized feature gap report."*

---

## License
MIT License — see [LICENSE](LICENSE) for details.

## Creator
[nhismxzje on Apify](https://apify.com/nhismxzje) — builder of browserless, MCP-ready data Actors.