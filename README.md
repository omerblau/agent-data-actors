# Agent Data Actors & x402 APIs

Fast, zero-proxy **Apify Actors (MCP Ready)** and **Cloudflare Edge x402 (Base USDC)** endpoints built for AI agents, automation pipelines, and developers.

## Live Apify Store Actors (Pay-Per-Event)
| Actor | Use Case | Apify Store |
|---|---|---|
| **ATS & Remote Jobs MCP** | Scrape Greenhouse, Lever, Ashby, RemoteOK, Remotive, Arbeitnow & Himalayas | [apify.com/omerblau/ats-remote-jobs-mcp](https://apify.com/omerblau/ats-remote-jobs-mcp) |
| **Google News RSS MCP** | Real-time Google News headlines, publishers & links in any language | [apify.com/omerblau/google-news-rss-mcp](https://apify.com/omerblau/google-news-rss-mcp) |
| **Israel Open Data MCP** | Query data.gov.il CKAN datasets & Israel Companies Registry | [apify.com/omerblau/il-opendata-mcp](https://apify.com/omerblau/il-opendata-mcp) |
| **Apple App Store & Reviews MCP** | Scrape iOS/macOS app metadata, ratings & paginated reviews | [apify.com/omerblau/apple-app-store-mcp](https://apify.com/omerblau/apple-app-store-mcp) |
| **Bulk Email & DNS Validator MCP** | RFC syntax, live MX/SPF/DMARC DNS checks & deliverability score | [apify.com/omerblau/bulk-email-dns-validator-mcp](https://apify.com/omerblau/bulk-email-dns-validator-mcp) |
| **Website & Sitemap SEO Auditor MCP** | Audit webpages & XML sitemaps for title, meta, H1, canonical & SEO score | [apify.com/omerblau/website-seo-sitemap-audit-mcp](https://apify.com/omerblau/website-seo-sitemap-audit-mcp) |
| **Hacker News Research MCP** | Search HN stories, Show HN, Ask HN & comments via Algolia API | [apify.com/omerblau/hackernews-research-mcp](https://apify.com/omerblau/hackernews-research-mcp) |
| **SEC EDGAR Filings MCP** | Search SEC EDGAR full-text filings (Form D, 10-K, 10-Q, 8-K, S-1) | [apify.com/omerblau/sec-edgar-filings-mcp](https://apify.com/omerblau/sec-edgar-filings-mcp) |
| **Podcast & RSS Episodes MCP** | Search Apple Podcasts & parse RSS episode feeds and MP3 audio URLs | [apify.com/omerblau/podcast-rss-episodes-mcp](https://apify.com/omerblau/podcast-rss-episodes-mcp) |

## Ready-to-Import n8n Workflow Templates
Drop-in `.json` workflows for **n8n** (Daily Remote Tech Jobs Digest, Weekly Sitemap SEO Monitor, Daily HN + arXiv AI Digest):
- Browse & import from [`n8n-templates/`](./n8n-templates/)

## Live x402 Edge API, Hosted MCP Server & RapidAPI Hub
- **Hosted MCP Server (Streamable HTTP, 18 tools):** `https://x402-agent-data-edge.omerblau.workers.dev/mcp`
- **RapidAPI Hub (Free + Pro `$4.99/mo`, 17 endpoints):** https://rapidapi.com/OmerBlau/api/agent-data-edge
- **AllMCPs Directory:** https://allmcps.com/mcp/x402-agent-data-edge-api-cloudflare-worker
- **OpenAPI 3.1 Spec:** https://x402-agent-data-edge.omerblau.workers.dev/openapi.json
- **x402 Manifest:** https://x402-agent-data-edge.omerblau.workers.dev/.well-known/x402.json
- **Agent Card:** https://x402-agent-data-edge.omerblau.workers.dev/.well-known/agent.json
- **LLM Guide:** https://x402-agent-data-edge.omerblau.workers.dev/llms.txt
- **Free Sample Route:** https://x402-agent-data-edge.omerblau.workers.dev/sample/hn

### All 17 Paid Edge Endpoints (`x402` Base USDC & RapidAPI)
| Endpoint | Description | x402 Price |
|---|---|---|
| `/v1/jobs` | Live remote & tech jobs (Remotive + Arbeitnow) | `$0.005` |
| `/v1/markdown` | URL → clean LLM-ready Markdown & metadata reader | `$0.002` |
| `/v1/domain` | Live DNS (A/AAAA/MX/TXT/NS), SPF/DMARC & RDAP intel | `$0.002` |
| `/v1/news` | Google News RSS structured articles | `$0.002` |
| `/v1/appstore` | Apple App Store customer reviews & ratings | `$0.002` |
| `/v1/seo` | Live webpage SEO metadata & H1 audit | `$0.002` |
| `/v1/sec` | SEC EDGAR full-text filings (Form D, 10-K, 8-K, S-1) | `$0.002` |
| `/v1/il-opendata` | Israel `data.gov.il` CKAN dataset search | `$0.005` |
| `/v1/validate-email` | Email syntax + live Cloudflare DNS MX check | `$0.001` |
| `/v1/hn` | Hacker News story search (Algolia) | `$0.001` |
| `/v1/podcasts` | Apple Podcasts directory & RSS feed search | `$0.001` |
| `/v1/github` | GitHub repository search (stars, forks, license, topics) | `$0.001` |
| `/v1/arxiv` | arXiv research paper search (abstracts, authors, PDF links) | `$0.001` |
| `/v1/fx` | Live ECB currency exchange rates (Frankfurter) | `$0.001` |
| `/v1/crypto` | Live crypto prices (BTC, ETH, SOL & 200+ tokens) | `$0.001` |
| `/v1/npm` | npm package metadata & weekly download stats | `$0.001` |
| `/v1/pypi` | PyPI Python package metadata & release info | `$0.001` |
