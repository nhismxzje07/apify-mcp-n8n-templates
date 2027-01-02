# Browserless Apify MCP Data Tools & n8n Automation Templates

5 live, plain-HTTP Apify Actors built for B2B lead enrichment, ATS hiring velocity tracking, iOS App Store pain-point mining, GitHub cash bounty scanning, and Hacker News startup signal radar. Every Actor avoids headless Chrome overhead (`~57-159 MB` RAM, `1.2-4.7s` live runtime), exposes an **MCP server tool** for Claude Desktop, Cursor, Windsurf, Cline, VS Code Copilot MCP, and n8n AI Agents, and enforces strict **zero-charge-on-error Pay-Per-Event (PPE)** billing (results are pushed before charging; failed or empty items cost `$0`).

> Companion MCP setup repo (copy-paste configs for Claude Desktop, Cursor, Windsurf, Cline, VS Code, OpenAI Agents SDK): [nhismxzje07/browserless-apify-mcp-kit](https://github.com/nhismxzje07/browserless-apify-mcp-kit) · [Live Setup Hub (GitHub Pages)](https://nhismxzje07.github.io/browserless-apify-mcp-kit/)

---

## Live Preview Snapshots

![5 live browserless Apify MCP data tools overview](assets/preview-5-live-mcp-suite.png)

| Show HN -> Lead Enrichment Pipeline | SEO & Tech-Stack Enricher |
|:---:|:---:|
| ![HN pipeline demo preview](assets/preview-hn-pipeline.png) | ![SEO enricher demo preview](assets/preview-seo-enricher.png) |

| App Store ASO Pain-Point Intel | GitHub Cash Bounty Radar |
|:---:|:---:|
| ![App Store ASO demo preview](assets/preview-appstore-aso.png) | ![GitHub bounty demo preview](assets/preview-github-bounty.png) |

---

## Live Public Actors & 1-Click Try-It Examples (5)

| Actor | Store | Live Example | Verified Benchmark | PPE Pricing (Free / Bronze / Silver / Gold) |
|-------|-------|--------------|--------------------|---------------------------------------------|
| **seo-tech-lead-enricher** | [Store](https://apify.com/nhismxzje/seo-tech-lead-enricher) | [saas-domain-lead-enrichment](https://apify.com/nhismxzje/seo-tech-lead-enricher/examples/saas-domain-lead-enrichment) | `3.42s · 132 MB RSS` (6 domains) | `domain-enriched`: `$0.0050 / $0.0040 / $0.0032 / $0.0025` |
| **appstore-aso-intel** | [Store](https://apify.com/nhismxzje/appstore-aso-intel) | [habit-tracker-aso-painpoints](https://apify.com/nhismxzje/appstore-aso-intel/examples/habit-tracker-aso-painpoints) | `3.8s · 94 MB RSS` (60 reviews, 13 neg) | `app-analyzed`: `$0.0035 / $0.0028 / $0.0022 / $0.0018` + `review-batch`: `$0.0020 / $0.0016 / $0.0012 / $0.0010` |
| **github-bounty-oss-radar** | [Store](https://apify.com/nhismxzje/github-bounty-oss-radar) | [high-value-github-cash-bounties](https://apify.com/nhismxzje/github-bounty-oss-radar/examples/high-value-github-cash-bounties) | `2.2s · 57 MB peak` (25 open bounties) | `bounty-extracted`: `$0.0035 / $0.0030 / $0.0025 / $0.0020` |
| **hn-startup-signal-radar** | [Store](https://apify.com/nhismxzje/hn-startup-signal-radar) | [daily-show-hn-startup-leads](https://apify.com/nhismxzje/hn-startup-signal-radar/examples/daily-show-hn-startup-leads) | `1.17s · 90 MB RSS` (20 stories -> 6 domains) | `signal-extracted`: `$0.0020 / $0.0016 / $0.0012 / $0.0010` |
| **ats-hiring-signal-radar** | [Store](https://apify.com/nhismxzje/ats-hiring-signal-radar) | [b2b-ats-hiring-velocity](https://apify.com/nhismxzje/ats-hiring-signal-radar/examples/b2b-ats-hiring-velocity) | `2.31s · 123 MB peak` (Stripe 716, Linear 31, Palantir 315) | `company-hiring-profile`: `$0.0060 / $0.0050 / $0.0040 / $0.0030`; `job-posting-extracted` (`jobs` mode): `$0.0015 / $0.0012 / $0.0010 / $0.0008` |

> Pricing reflects live Apify Store PPE tiers (plus Apify's standard `$0.00005` actor start event). For machine-readable tool discovery, see [`llms.txt`](llms.txt).

> **Built & Queued Next (private until Apify monthly publication slot unlocks):** Remote Jobs Signal Radar, YC Startup Directory Radar, and AI SEO / GEO / llms.txt Audit. No public Store links are listed yet to keep every link in this repo live.

---

## Ready-to-Import n8n Workflow Templates (4 Live)

| Workflow | Raw JSON URL | Description |
|----------|--------------|-------------|
| `workflows/01-hn-to-b2b-lead-enrichment.json` | [Raw](https://raw.githubusercontent.com/nhismxzje07/apify-mcp-n8n-templates/main/workflows/01-hn-to-b2b-lead-enrichment.json) | Daily Show HN launches chained straight into plain-HTTP tech-stack, SEO, and public email enrichment (`4.59s total`, `132 MB` peak RSS in live test). |
| `workflows/02-github-high-value-bounties-alert.json` | [Raw](https://raw.githubusercontent.com/nhismxzje07/apify-mcp-n8n-templates/main/workflows/02-github-high-value-bounties-alert.json) | Daily alert pipeline for open GitHub USD cash bounties (`>= $250`, `<= 3 comments`) sent to Discord or Telegram. |
| `workflows/03-appstore-competitor-painpoints-digest.json` | [Raw](https://raw.githubusercontent.com/nhismxzje07/apify-mcp-n8n-templates/main/workflows/03-appstore-competitor-painpoints-digest.json) | Weekly App Store competitor 1-3 star review churn and pain-point digest posted to Slack or Notion. |
| `workflows/04-ats-hiring-velocity-to-outbound.json` | [Raw](https://raw.githubusercontent.com/nhismxzje07/apify-mcp-n8n-templates/main/workflows/04-ats-hiring-velocity-to-outbound.json) | Weekly Greenhouse/Lever/Ashby hiring velocity scan chained into domain tech-stack & SEO enrichment for Slack and Sheets/CRM outbound lists. |

### Queued Workflows (`workflows/upcoming/`)
Pre-staged JSON drafts waiting on Apify publication slots for their target Actors (do not import until those Actors become public):
- `workflows/upcoming/05-remote-tech-jobs-daily-digest.json`: daily remote tech jobs salary/region digest for Slack or Telegram.
- `workflows/upcoming/06-yc-hiring-to-geo-seo-outbound.json`: hiring YC startups audited for `geoReadinessScore < 70` and routed to Sheets/Slack.

### 3-Step n8n Import Guide
1. **Import from URL**: In n8n, open Workflows -> Import -> From URL -> paste any Raw JSON URL above.
2. **Set environment variables**: Add `APIFY_TOKEN` (plus `SLACK_WEBHOOK_URL` / `DISCORD_OR_TELEGRAM_WEBHOOK_URL` / `SLACK_OR_NOTION_WEBHOOK_URL`) in n8n Settings -> Environment Variables. Zero hardcoded credentials.
3. **Execute & Schedule**: Run once manually to verify output fields, then enable the schedule trigger.

---

## 1-Click MCP Setup (All 5 Live Actors)

Copy [`mcp/mcp.json`](mcp/mcp.json) or visit [browserless-apify-mcp-kit](https://github.com/nhismxzje07/browserless-apify-mcp-kit) for full client-specific configs (Claude Desktop, Cursor, Windsurf, Cline, VS Code Copilot MCP, OpenAI Agents SDK).

### Direct Remote MCP URL (Cursor / Windsurf / n8n AI Agent)
```json
{
  "mcpServers": {
    "apify-nhismxzje-data-tools": {
      "url": "https://mcp.apify.com?tools=actors,nhismxzje/seo-tech-lead-enricher,nhismxzje/appstore-aso-intel,nhismxzje/github-bounty-oss-radar,nhismxzje/hn-startup-signal-radar,nhismxzje/ats-hiring-signal-radar",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    }
  }
}
```

### Stdio Setup (Claude Desktop)
```json
{
  "mcpServers": {
    "apify-actors": {
      "command": "npx",
      "args": ["-y", "@apify/mcp-server"],
      "env": {
        "APIFY_TOKEN": "<your-apify-token>",
        "MCP_TOOLS": "actors,nhismxzje/seo-tech-lead-enricher,nhismxzje/appstore-aso-intel,nhismxzje/github-bounty-oss-radar,nhismxzje/hn-startup-signal-radar,nhismxzje/ats-hiring-signal-radar"
      }
    }
  }
}
```

### Direct HTTP / SSE Endpoint
```
https://mcp.apify.com?tools=actors,nhismxzje/seo-tech-lead-enricher,nhismxzje/appstore-aso-intel,nhismxzje/github-bounty-oss-radar,nhismxzje/hn-startup-signal-radar,nhismxzje/ats-hiring-signal-radar
```

### Example Prompts for AI Agents
- *"Check Greenhouse/Lever/Ashby hiring velocity for Stripe, Linear, and Palantir, then enrich their domains with tech stack and SEO scores."*
- *"Fetch today's Show HN launches, enrich each startup domain with tech stack, SEO metrics, and public contact emails, and format a lead table."*
- *"Scan GitHub for open cash bounties over $500 with 3 or fewer comments and rank them by payout."*
- *"Pull recent 1-3 star reviews for habit tracker iOS apps and summarize the top churn reasons."*

---

## License
MIT License. See [LICENSE](LICENSE) for details.

## Creator
**Nhim Nguyen** ([nhismxzje on Apify](https://apify.com/nhismxzje) · [@nhismxzje on X](https://x.com/nhismxzje))
