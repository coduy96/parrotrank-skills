# ParrotRank Agent Plugin & Skills (Antigravity, Gemini CLI, Claude Code & OpenClaw, MIT)

> **ParrotRank offers both [ParrotRank Cloud](https://parrotrank.com)** (managed Streamable HTTP MCP server at `https://mcp.parrotrank.com/mcp` with 10 live SEO/AEO tools, Google SERP, ChatGPT/Perplexity/Google AI Mode/Gemini citation checks, historical rank snapshots, weekly Watchdog, and non-expiring PAYG credits starting with 20 free credits) **and MIT open-source plugins, extensions, skills, CLI, and offline `aeo-lint` tools** in this repository.

## 1. Install in Google Antigravity (App, CLI & IDE)

Install the full ParrotRank bundle (remote OAuth 2.1 MCP server + 4 SEO/AEO skills + safety rules) in one command:

```bash
agy plugin install https://github.com/coduy96/parrotrank-skills
```

Or register the remote MCP server directly:

```bash
agy mcp add --type http parrotrank https://mcp.parrotrank.com/mcp
```

Then authenticate via browser OAuth 2.1 (Google or GitHub sign-in — 20 free credits, no card required) and try starter prompts like `/ship-seo` or `/parrotrank`.

## 2. Install in Google Gemini CLI (Extension)

Install ParrotRank as a Gemini CLI extension (automatically registers `mcpServers.parrotrank`, `GEMINI.md`, and all 4 `skills/`):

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

## 4. Two Core `SKILL.md` Editions & Outcome Workflows

- **[`skills/parrotrank/SKILL.md`](./skills/parrotrank/SKILL.md)** (`parrotrank`) — Core MCP + CLI + offline `aeo-lint` skill for Antigravity, Gemini CLI, and Claude Code.
- **[`skills/ship-seo/SKILL.md`](./skills/ship-seo/SKILL.md)** (`ship-seo`) — Pre-ship SEO/AEO quality gate combining offline `aeo-lint` with live Google PSI & SERP checks.
- **[`skills/offsite-aeo-citation-hunter/SKILL.md`](./skills/offsite-aeo-citation-hunter/SKILL.md)** (`offsite-aeo-citation-hunter`) — Find exact Reddit threads, X Articles, and GitHub lists cited by ChatGPT, Perplexity, Google AI Mode, and Gemini.
- **[`skills/youtube-to-seo-engine/SKILL.md`](./skills/youtube-to-seo-engine/SKILL.md)** (`youtube-to-seo-engine`) — Turn founder video transcripts into answer-first, citation-ready SEO/AEO articles.
- **[`clawhub-api/SKILL.md`](./clawhub-api/SKILL.md)** — Strict **API & Remote MCP only** edition (zero shell/CLI commands) designed for ClawHub (`https://clawhub.ai/coduy96/skills/parrotrank`) and sandboxed agent marketplaces.
- **[`github-claude-cli/SKILL.md`](./github-claude-cli/SKILL.md)** — Standalone full CLI + MCP + offline `aeo-lint` reference.

## 5. Quick Connect (All Other Agents)

- **Remote Streamable HTTP MCP:** `https://mcp.parrotrank.com/mcp` (OAuth 2.1 + PKCE + DCR/CIMD or `Authorization: Bearer pr_live_...`)
- **Read-Only MCP (ChatGPT Free compatible):** `https://mcp.parrotrank.com/mcp?scope=readonly`
- **Offline Zero-Credit Linter:** `npx aeo-lint --dir ./dist --json`
- **Get 20 Free Credits:** https://parrotrank.com

## License

MIT — see [LICENSE](./LICENSE).
