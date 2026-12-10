# ParrotRank Agent Skills (`SKILL.md` + Outcome Workflows + Claude Code Plugin, MIT)

> **ParrotRank offers both [ParrotRank Cloud](https://parrotrank.com)** (managed Streamable HTTP MCP server at `https://mcp.parrotrank.com/mcp` with 10 live SEO/AEO tools and non-expiring PAYG credits) **and MIT open-source Agent Skills, Claude Code plugin manifests, CLI, and local tools** in this repository.

## Install in Claude Code (Free Self-Hosted Marketplace)

Run these two commands inside Claude Code to install the ParrotRank remote MCP server (`https://mcp.parrotrank.com/mcp`) and all 4 SEO/AEO skills:

```bash
/plugin marketplace add coduy96/parrotrank-skills
/plugin install parrotrank@parrotrank-skills
```

## Two Core `SKILL.md` Editions
- **[`clawhub-api/SKILL.md`](./clawhub-api/SKILL.md)** — Strict **API & Remote MCP only** edition (zero shell/CLI commands) designed to pass dual virus/security scans on ClawHub (`https://clawhub.ai/coduy96/skills/parrotrank`) and sandboxed agent marketplaces.
- **[`github-claude-cli/SKILL.md`](./github-claude-cli/SKILL.md)** — Full **CLI + MCP + Offline `aeo-lint`** edition for Claude Code, Codex CLI, OpenClaw local, and GitHub agent setups.

## Outcome Workflow Skills
- **[`pre-ship-repo-gate/SKILL.md`](./pre-ship-repo-gate/SKILL.md)** — Pre-deployment SEO/AEO quality gate combining offline `aeo-lint` with live Google PSI & SERP checks.
- **[`offsite-aeo-citation-hunter/SKILL.md`](./offsite-aeo-citation-hunter/SKILL.md)** — Find high-leverage off-site discussions and citation gaps across ChatGPT, Perplexity, and Google AI Overviews.
- **[`youtube-to-seo-engine/SKILL.md`](./youtube-to-seo-engine/SKILL.md)** — Turn video transcripts into answer-first, citation-ready SEO/AEO articles backed by live keyword & SERP data.

## Quick Connect
- **Remote MCP:** `https://mcp.parrotrank.com/mcp` (OAuth 2.1 + PKCE + DCR/CIMD or `Authorization: Bearer pr_live_...`)
- **Read-Only MCP (ChatGPT Free compatible):** `https://mcp.parrotrank.com/mcp?scope=readonly`
- **Get 20 Free Credits:** https://parrotrank.com

## License
MIT — see [LICENSE](./LICENSE).
