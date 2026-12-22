# ParrotRank Plugin for Hermes Agent

> **ParrotRank offers both [ParrotRank Cloud](https://parrotrank.com)** (managed Streamable HTTP MCP server at `https://mcp.parrotrank.com/mcp` with 10 live SEO/AEO tools, Google SERP, ChatGPT/Perplexity/Google AI Mode/Gemini citation checks, historical snapshots, weekly Watchdog, and non-expiring PAYG credits starting with 20 free credits) **and MIT open-source local/CLI tools** (`aeo-lint`, `parrotrank` CLI, and Agent Plugins v1 skills).

This directory is a portable **Agent Plugins v1** package (`plugin.json` + `mcp.json` + `skills/`) built for [Hermes Agent](https://github.com/NousResearch/hermes-agent) with native Hermes timeout and per-tool credit cost metadata.

## 1. Install in Hermes Agent (Recommended — OAuth 2.1)

```bash
hermes plugins install coduy96/parrotrank-skills/hermes
hermes mcp login parrotrank
```

`hermes mcp login parrotrank` runs OAuth 2.1 PKCE + Dynamic Client Registration so you can sign in with Google or GitHub (20 free credits, no credit card required).

## 2. Standalone MCP Server (Without Bundled Skills)

```bash
hermes mcp add parrotrank https://mcp.parrotrank.com/mcp --auth oauth
```

## 3. Headless / VPS / Docker Setup (Bearer API Key)

On remote servers or containers without a local browser for OAuth loopback, export `PARROTRANK_API_KEY` in your environment and use this `mcp_servers` entry in your Hermes configuration:

```yaml
mcp_servers:
  parrotrank:
    url: "https://mcp.parrotrank.com/mcp"
    timeout: 60
    headers:
      Authorization: "Bearer ${PARROTRANK_API_KEY}"
```

Then run `/reload-mcp` inside an active Hermes chat session (or `hermes mcp get parrotrank --probe`).

## 4. Bundled Skills

[All 14 bundled skills](https://parrotrank.com/examples) trigger explicitly when you ask for **ParrotRank** and use the paid ParrotRank Cloud MCP service (20 free signup credits, then non-expiring PAYG credits) plus ParrotRank's pinned MIT npm CLIs (`aeo-lint@0.1.0` and `parrotrank@0.2.0`):

- **`seo-audit`** — Audit a SaaS page.
- **`competitor-keywords`** — Find competitor keywords.
- **`keyword-discovery`** — Discover long-tail keywords.
- **`seo-content-brief`** — Write a search content brief.
- **`ranking-monitor`** — Monitor Google rankings.
- **`ai-visibility-monitor`** — Monitor AI visibility.
- **`link-prospects`** — Find backlink opportunities.
- **`seo-fix`** — Fix Next.js SEO issues.
- **`traffic-recovery`** — Investigate a traffic drop.
- **`parrotrank`** — Core MCP + pinned CLI + 100% offline `aeo-lint@0.1.0` audit workflow.
- **`ai-citation-brief`** — Compare mentions and cited URLs for one buyer question. This workflow runs through MCP without a CLI.
- **`ship-seo`** — Pre-ship SEO/AEO quality gate before deploying landing pages or docs.
- **`offsite-aeo-citation-hunter`** — Discover Reddit threads, X Articles, and GitHub lists driving AI citations.
- **`youtube-to-seo-engine`** — Turn founder transcripts into answer-first, schema-valid SEO/AEO articles.

You can also discover individual skills via Hermes Skills Hub:
- Well-known endpoint: `hermes skills search https://parrotrank.com`
- ClawHub API-only edition: `hermes skills install clawhub/parrotrank`

## 5. Disclosure

- **Hosted remote MCP connector:** Configuration-only portable package with no local Python plugin code. Tool calls go over HTTPS to `https://mcp.parrotrank.com/mcp`.
- **Read-only annotations:** 9 of 10 tools (`audit_site_aeo`, `check_page_speed`, `serp_rank_check`, `ai_citation_check`, `keyword_intel`, `competitor_gap`, `domain_profile`, `extract_competitor_page`, `check_job`) declare `readOnlyHint: true`. Only `track_site_state` writes tracked domain settings.
- **Credit transparency:** `plugin.json` declares per-tool credit ranges under `extensions["com.nousresearch.hermes"].servers.parrotrank.costs`. Optional offline audits run locally with `$0` credits via `npx -y aeo-lint@0.1.0 --dir ./dist --json`, and optional CLI commands use pinned `npx -y parrotrank@0.2.0`.
- **Privacy & Terms:** https://parrotrank.com/privacy · https://parrotrank.com/terms · Support: support@parrotrank.com
