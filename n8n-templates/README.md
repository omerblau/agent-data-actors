# Free Ready-to-Import n8n Workflow Templates

Copy-paste or import these `.json` workflows directly into **n8n** (`Workflows → Import from File` or `Import from URL`). Zero proxy setup, zero brittle HTML selectors.

## Templates

| Workflow | What it does | Powered by | Import JSON |
|---|---|---|---|
| **Daily Remote Tech Jobs Digest** | Pulls fresh remote roles from Greenhouse, Lever, Ashby, RemoteOK & Remotive every 24h, filters by seniority & keywords, and posts a clean digest to Slack/Discord | [ATS & Remote Jobs MCP (Apify)](https://apify.com/omerblau/ats-remote-jobs-mcp) | [`daily-remote-tech-jobs-digest.json`](./daily-remote-tech-jobs-digest.json) |
| **Weekly Technical SEO Monitor** | Audits up to 50 pages from your `sitemap.xml` every week and fires a Slack alert whenever any page drops below an 85/100 SEO score | [Website & Sitemap SEO Auditor MCP (Apify)](https://apify.com/omerblau/website-seo-sitemap-audit-mcp) | [`competitor-technical-seo-monitor.json`](./competitor-technical-seo-monitor.json) |
| **Daily AI Research Digest (HN + arXiv)** | Fetches top Hacker News AI discussions + newest arXiv LLM papers in parallel and delivers a single daily digest | [Agent Data Edge (RapidAPI / x402)](https://rapidapi.com/OmerBlau/api/agent-data-edge) | [`ai-research-hn-arxiv-digest.json`](./ai-research-hn-arxiv-digest.json) |
| **B2B Lead Enrichment & Company Intel** | Webhook receives an email, verifies deliverability + mail provider, and enriches corporate leads with full tech stack & HN mentions | [Agent Data Edge (RapidAPI / x402)](https://rapidapi.com/OmerBlau/api/agent-data-edge) | [`b2b-lead-enrichment-company-intel.json`](./b2b-lead-enrichment-company-intel.json) |
| **Daily DeFi TVL, Sentiment & Wallet Digest** | Pulls Fear & Greed Index, top DeFiLlama chain TVL, and Base/ETH USDC wallet balances every 24h to Slack/Discord | [Agent Data Edge (RapidAPI / x402)](https://rapidapi.com/OmerBlau/api/agent-data-edge) | [`daily-defi-tvl-sentiment-alert.json`](./daily-defi-tvl-sentiment-alert.json) |
| **Base Token Honeypot Safety Gate & Gas Optimizer** | Webhook checks any EVM token for honeypots, taxes & risk flags (GoPlus) plus cheapest swap chain across 5 L1/L2s | [Agent Data Edge (RapidAPI / x402)](https://rapidapi.com/OmerBlau/api/agent-data-edge) | [`base-token-honeypot-safety-gate.json`](./base-token-honeypot-safety-gate.json) |
| **Company Contact & Intel Enrichment Pipeline** | Webhook crawls public contact pages for role emails, phones & socials and enriches with full tech stack & DNS/DMARC intel | [Agent Data Edge (RapidAPI / x402)](https://rapidapi.com/OmerBlau/api/agent-data-edge) | [`company-contact-enrichment-pipeline.json`](./company-contact-enrichment-pipeline.json) |

## 60-Second Setup

1. Download any `.json` file above (or copy its raw GitHub URL).
2. In n8n, open a new workflow → **`...` menu → Import from File** (or **Import from URL**).
3. Set your environment variables in n8n:
   - For Apify workflows: `APIFY_TOKEN` (from [Apify Console → Settings → Integrations](https://console.apify.com/account/integrations)) and `SLACK_WEBHOOK_URL`.
   - For RapidAPI workflows: `RAPIDAPI_KEY` (free tier available at [Agent Data Edge on RapidAPI](https://rapidapi.com/OmerBlau/api/agent-data-edge)) and `SLACK_WEBHOOK_URL`.
4. Click **Test workflow**, then toggle **Active**.

## Using with AI Agents (MCP)
All 32 tools are also exposed over Streamable HTTP MCP at:
`https://x402-agent-data-edge.omerblau.workers.dev/mcp`
