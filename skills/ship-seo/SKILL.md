---
name: ship-seo
description: >-
  Pre-Ship Repo Gate (/ship-seo) — inspect local build/HTML, robots.txt AI bots,
  llms.txt, JSON-LD, SSR, Core Web Vitals, and live keyword/SERP intent before
  deploying landing pages, docs, or pSEO pages. Use before shipping or merging
  public web pages.
license: MIT
metadata:
  version: "0.3.0"
  homepage: "https://parrotrank.com"
---

# Pre-Ship Repo Gate (`/ship-seo`)

Run this workflow before deploying any landing page, docs update, or programmatic SEO (pSEO) batch to catch AI-crawler blocks, broken schema, CSR-only blank pages, and keyword intent mismatches **before** shipping to production.

## Step 1: Zero-Cost Offline Gate (`$0 COGS`)

Run the local AEO linter against the project's build output or public directory:

```bash
npx aeo-lint --dir ./dist --query "<target keyword>" --json
# or: parrotrank audit --local --dir ./dist --query "<target keyword>" --json
```

Verify and fix in source code immediately:
1. **`robots.txt` Search vs Training Bots:** Ensure `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot`, `Googlebot`, and `GrokBot` are **not** blocked. (You may optionally block training-only bots like `GPTBot`/`CCBot` without hurting live AI search visibility.)
2. **`llms.txt` & `llms-full.txt`:** Confirm an H1 title, `>` blockquote summary, and valid Markdown links to key product/docs pages.
3. **JSON-LD Schema & Head Tags:** Fix invalid JSON, deprecated `HowTo` types, missing required fields (`SoftwareApplication`, `Product`, `Organization`, `FAQPage`), relative URLs in `url`/`image`, missing `<link rel="canonical">`, and skipped heading levels (`<h1>` -> `<h3>`).
4. **Answer-First Copy (`<= 60` words):** Ensure the opening paragraph under primary headings directly answers the target query in `<= 60` words.

## Step 2: Live Keyword & SERP Intent Verification (`1–2` credits)

Before locking `<title>`, `<h1>`, and slug, call the ParrotRank MCP tools (or CLI):
- `serp_rank_check` (`1` cr) with `keyword`, `gl: "us"`, `include_aio: true` — or `parrotrank serp "<target keyword>" --gl us --aio --json`.
- `keyword_intel` (`1` cr) with `mode: "autocomplete"` — or `parrotrank keywords "<target keyword>" --mode autocomplete --max-credits 2 --json`.

Align `<title>`, `<h1>`, and `FAQPage` JSON-LD with real SERP People-Also-Ask questions and AI Overview entities.

## Step 3: Post-Deploy Live & Core Web Vitals Check (`2` credits)

After preview or production deploy, call MCP tools (or CLI):
- `audit_site_aeo` (`1` cr, `refresh: true`) — or `parrotrank audit https://<url> --refresh --max-credits 1 --json`
- `check_page_speed` (`1` cr, `strategy: "mobile"`, keep `strict_lighthouse: false`) — or `parrotrank speed https://<url> --strategy mobile --max-credits 1 --json`

## Ship Gate Criteria

Pass all 4 before merging/deploying:
- [ ] `aeo_score >= 80` and zero `high` priority items in `fixes[]`
- [ ] Zero blocked AI search bots in `robots.txt`
- [ ] Valid canonical + JSON-LD + H1–H3 hierarchy present in SSR HTML
- [ ] Mobile Google PSI LCP `< 2500ms` and CLS `< 0.1`
