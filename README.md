# ParrotRank Agent Plugin & Skills (Hermes Agent, Antigravity, Gemini CLI, Claude Code & OpenClaw, MIT)

> **ParrotRank offers both [ParrotRank Cloud](https://parrotrank.com)** (managed Streamable HTTP MCP server at `https://mcp.parrotrank.com/mcp` with 10 live SEO/AEO tools, Google SERP, ChatGPT/Perplexity/Google AI Mode/Gemini citation checks, historical rank snapshots, weekly Watchdog, and non-expiring PAYG credits starting with 20 free credits) **and MIT open-source plugins, extensions, skills, CLI, and offline `aeo-lint` tools** in this repository.

## Pick a task

[Explore 108 prompts](https://parrotrank.com/examples?utm_source=github&utm_medium=marketplace&utm_campaign=agent30) or read the [JSON catalog](https://parrotrank.com/examples/index.json). Each row covers one scoped run. Use only the listed steps when working within that limit.

| Task | Skill | Maximum credits |
| --- | --- | ---: |
| [Check ChatGPT citations](https://parrotrank.com/examples/check-chatgpt-citations) | [ai-citation-brief](./skills/ai-citation-brief/SKILL.md) | 2 |
| [Audit a SaaS page](https://parrotrank.com/examples/audit-my-saas-website) | [seo-audit](./skills/seo-audit/SKILL.md) | 1 |
| [Find competitor keywords](https://parrotrank.com/examples/find-competitor-keywords) | [competitor-keywords](./skills/competitor-keywords/SKILL.md) | 8 |
| [Discover long-tail keywords](https://parrotrank.com/examples/discover-keywords) | [keyword-discovery](./skills/keyword-discovery/SKILL.md) | 1 |
| [Write a search content brief](https://parrotrank.com/examples/create-seo-content-brief) | [seo-content-brief](./skills/seo-content-brief/SKILL.md) | 1 |
| [Monitor Google rankings](https://parrotrank.com/examples/monitor-google-rankings) | [ranking-monitor](./skills/ranking-monitor/SKILL.md) | 1 |
| [Monitor AI visibility](https://parrotrank.com/examples/find-ai-citation-opportunities) | [ai-visibility-monitor](./skills/ai-visibility-monitor/SKILL.md) | 4 |
| [Find backlink opportunities](https://parrotrank.com/examples/find-backlink-opportunities) | [link-prospects](./skills/link-prospects/SKILL.md) | 1 |
| [Fix Next.js SEO issues](https://parrotrank.com/examples/fix-nextjs-seo) | [seo-fix](./skills/seo-fix/SKILL.md) | 1 |
| [Check SEO before launch](https://parrotrank.com/examples/pre-launch-seo) | [ship-seo](./skills/ship-seo/SKILL.md) | 0 |
| [Turn a video into a search article](https://parrotrank.com/examples/youtube-to-seo) | [youtube-to-seo-engine](./skills/youtube-to-seo-engine/SKILL.md) | 1 |
| [Investigate a traffic drop](https://parrotrank.com/examples/diagnose-traffic-drop) | [traffic-recovery](./skills/traffic-recovery/SKILL.md) | 1 |

## Install from the Codex marketplace

```bash
codex plugin marketplace add coduy96/parrotrank-skills
codex plugin add parrotrank@parrotrank-skills
```

This Git marketplace uses the portable plugin in `hermes/`. Authorize the remote MCP connection in your host. For clients supporting the Cursor plugin format, the root includes a `.cursor-plugin/plugin.json` manifest. [Other clients and manual setup](https://parrotrank.com/docs).

## Which sites did ChatGPT cite for a product question?

[Connect ParrotRank in Claude](https://claude.ai/plugins/id/plugin_01XHDJBmhCUBMSaGD8wLJE1W) and paste this question after signing in.

> Use ParrotRank to check creativeclaw.co in ChatGPT in the US. Use up to 2 credits. Ask “What tools can turn a product photo into a video ad inside ChatGPT?” List the cited URLs, whether Creative Claw was named, and one thing to inspect on https://creativeclaw.co/chatgpt-app/.

On 22 Dec 2026 our US check returned Higgsfield and Runway among five sources. Creative Claw was absent from that answer. Results vary by run. [Inspect the snapshot and try the same settings](https://parrotrank.com/ai-citation-tracker?example=creative&utm_source=github&utm_medium=referral&utm_campaign=citation_gap&utm_content=creative_single). Opening the example costs no credits.

[AI citation brief](./skills/ai-citation-brief/SKILL.md) guides the check, distinguishes a mention from a link and preserves the settings for a repeat run.

## 1. Install in Google Antigravity (App, CLI & IDE)

Install the full ParrotRank bundle (remote OAuth 2.1 MCP server + 14 SEO/AEO skills + safety rules) in one command:

```bash
agy plugin install https://github.com/coduy96/parrotrank-skills
```

Or register the remote MCP server directly:

```bash
agy mcp add --type http parrotrank https://mcp.parrotrank.com/mcp
```

Then authenticate via browser OAuth 2.1 (Google or GitHub sign-in — 20 free credits, no card required) and try starter prompts like `/ship-seo` or `/parrotrank`.

## 2. Install in Google Gemini CLI (Extension)

Install ParrotRank as a Gemini CLI extension (automatically registers `mcpServers.parrotrank`, `GEMINI.md`, and all 14 `skills/`):

```bash
gemini extensions install https://github.com/coduy96/parrotrank-skills
```

Then run `/mcp auth parrotrank` inside Gemini CLI to complete OAuth 2.1 sign-in.

Or add the remote MCP server standalone:

```bash
gemini mcp add --transport http --scope user parrotrank https://mcp.parrotrank.com/mcp
```

## 3. Install in Claude Code (Free Self-Hosted Marketplace)

Run these two commands inside Claude Code:

```bash
/plugin marketplace add coduy96/parrotrank-skills
/plugin install parrotrank@parrotrank-skills
```

## 4. Install in Hermes Agent (Portable Agent Plugin v1)

Install the portable Hermes Agent plugin (`hermes/plugin.json` + `hermes/mcp.json` + 14 SEO/AEO skills + Hermes per-tool credit cost metadata), then authenticate with OAuth 2.1:

```bash
hermes plugins install coduy96/parrotrank-skills/hermes
hermes mcp login parrotrank
```

Or add the remote MCP server standalone (OAuth 2.1), or install via Skills Hub:

```bash
hermes mcp add parrotrank https://mcp.parrotrank.com/mcp --auth oauth
# Or discover individual skills via well-known / ClawHub:
hermes skills search https://parrotrank.com
hermes skills install clawhub/parrotrank
```

For headless VPS / Docker Hermes instances without a local browser, put `PARROTRANK_API_KEY=pr_live_...` in `~/.hermes/.env` and add `parrotrank` under `mcp_servers:` in `~/.hermes/config.yaml` with `Authorization: "Bearer ${PARROTRANK_API_KEY}"` (see [`hermes/README.md`](./hermes/README.md)).

## 5. Two Core `SKILL.md` Editions & Outcome Workflows

- **[`skills/parrotrank/SKILL.md`](./skills/parrotrank/SKILL.md)** (`parrotrank`) — Core MCP + CLI + offline `aeo-lint` skill for Hermes Agent, Antigravity, Gemini CLI, and Claude Code.
- **[`skills/ship-seo/SKILL.md`](./skills/ship-seo/SKILL.md)** (`ship-seo`) — Pre-ship SEO/AEO quality gate combining offline `aeo-lint` with live Google PSI & SERP checks.
- **[`skills/offsite-aeo-citation-hunter/SKILL.md`](./skills/offsite-aeo-citation-hunter/SKILL.md)** (`offsite-aeo-citation-hunter`) — Find exact Reddit threads, X Articles, and GitHub lists cited by ChatGPT, Perplexity, Google AI Mode, and Gemini.
- **[`skills/youtube-to-seo-engine/SKILL.md`](./skills/youtube-to-seo-engine/SKILL.md)** (`youtube-to-seo-engine`) — Turn founder video transcripts into answer-first, citation-ready SEO/AEO articles.
- **[`clawhub-api/SKILL.md`](./clawhub-api/SKILL.md)** — Strict **API & Remote MCP only** edition (zero shell/CLI commands) designed for ClawHub (`https://clawhub.ai/coduy96/skills/parrotrank`) and sandboxed agent marketplaces.
- **[`github-claude-cli/SKILL.md`](./github-claude-cli/SKILL.md)** — Standalone full CLI + MCP + offline `aeo-lint` reference.

## 6. Pay-As-You-Go Comparison vs DataForSEO, Ahrefs & Semrush MCP

| Platform | Entry Pricing | Hosted OAuth 2.1 MCP | 4-Engine AI Citations | Offline AEO Lint | Cached Repeat Cost |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ParrotRank** | **Free (20 cr) · $19 PAYG (1,900 non-expiring cr)** | Yes (`mcp.parrotrank.com/mcp`) | ChatGPT, Perplexity, AI Mode, Gemini (`1–5 cr`) | MIT `npx aeo-lint` (`$0`) | **0 credits** |
| **DataForSEO MCP** | $50 minimum deposit | Self-hosted / Basic Auth | Separate raw APIs | No | Billed every call |
| **Ahrefs MCP** | $129+/mo recurring seat | Yes | Add-on | No | Seat units |
| **Semrush MCP** | $139–$199+/mo recurring seat | Yes | Add-on | No | Seat units |

## 7. Quick Connect & Discovery (All Other Agents)

- **Claude Code (1-Line OAuth 2.1):** `claude mcp add --transport http parrotrank https://mcp.parrotrank.com/mcp`
- **Remote Streamable HTTP MCP:** `https://mcp.parrotrank.com/mcp` (OAuth 2.1 + PKCE + DCR/CIMD or `Authorization: Bearer pr_live_...`)
- **Read-Only MCP (ChatGPT Free compatible):** `https://mcp.parrotrank.com/mcp?scope=readonly`
- **Offline Zero-Credit Linter:** `npx -y aeo-lint@0.1.0 --dir ./dist --json`
- **Pricing & Non-Expiring Packs:** https://parrotrank.com/pricing
- **Full Comparison Guide:** https://parrotrank.com/vs/dataforseo-ahrefs-semrush
- **Official Docs & OpenAPI 3.1 Spec:** https://parrotrank.com/docs | https://parrotrank.com/openapi.json
- **Get 20 Free Credits:** https://parrotrank.com

## License

MIT — see [LICENSE](./LICENSE).
