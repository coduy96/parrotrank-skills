---
name: offsite-aeo-citation-hunter
description: >-
  Use when the user asks to run ParrotRank's Off-Site AEO Citation Hunter to
  discover third-party Reddit threads, X Articles, GitHub awesome-lists, and
  high-authority pages that ChatGPT, Perplexity, Google AI Mode, and Gemini
  cite for buyer prompts using ParrotRank.
license: MIT
metadata:
  version: "0.5.1"
  homepage: "https://parrotrank.com"
---

# Off-Site AEO Citation Hunter

> **Paid Service & CLI Disclosure:** This workflow uses the **paid [ParrotRank Cloud](https://parrotrank.com) remote MCP service** (`https://mcp.parrotrank.com/mcp`; 20 free credits on signup, then non-expiring pay-as-you-go credits — per-step credit costs are listed below) and optionally runs ParrotRank's MIT open-source npm CLI pinned to `parrotrank@0.2.0`. Confirm with the user before running high-credit batch modes (`>= 8` credits, such as `45` cr `ai_citation_pages`).

AI answer engines (ChatGPT, Perplexity, Google AI Mode, Gemini) frequently cite third-party discussions and comparison lists (Reddit, X Articles, GitHub `awesome-*` repos, docs roundups) over vendor homepages. Use this ParrotRank skill when requested to find the exact off-site URLs shaping buyer answers and close citation gaps.

Confirm the total before any calls. With all four engines, two or three prompts plus one discussion search and one extraction cost up to 12 or 17 credits respectively. Adding the optional 45-credit report raises these totals to 57 or 62. Each CLI limit applies to one call only. Stop at the approved total and poll pending jobs using `check_job` without resubmitting.

## Step 1: Audit Live AI Citations for High-Intent Buyer Prompts (`4–5` cr / prompt)

Call `ai_citation_check` via the paid ParrotRank MCP service (or pinned CLI) for 2–3 core commercial prompts (e.g. `"best <category> tool for <use case>"`, `"<competitor> alternatives"`):

```bash
npx -y parrotrank@0.2.0 aeo "<buyer prompt>" --domain <your-domain> --brand "<Your Brand>" --engines chatgpt,perplexity,google_ai_mode,gemini --max-credits 5 --json
```

If a check exceeds 35s and returns `status: "pending"`, call `check_job(job_id)` (or `npx -y parrotrank@0.2.0 job <job_id> --wait`) at `0` credits.

Record:
- Whether `brand_named` and `domain_cited` are `true`/`false`
- Source URLs from `cited_urls[]`. Treat `citation_surfaces[]` as labels, never as URLs. Mark failed engines unavailable instead of counting them as missed citations.
- Which `competitors_named[]` appeared instead

## Step 2: Hunt Live Off-Site Discussions (`1` cr)

Call `competitor_gap` with `mode: "offsite_discussions"` (or pinned CLI) to surface Reddit & forum threads ranking for buyer/alternative keywords:

```bash
npx -y parrotrank@0.2.0 gap <your-domain> --mode offsite_discussions --query "<competitor> alternative" --limit 20 --max-credits 1 --json
```

For Builder/Fleet accounts wanting the highest-cited third-party pages across AI engines (`45` cr — confirm with user first):

```bash
npx -y parrotrank@0.2.0 gap <your-domain> --vs <competitor-domain> --mode ai_citation_pages --limit 20 --max-credits 45 --json
```

## Step 3: Extract Winning Page Structure (`1` cr / URL)

Call `extract_competitor_page` (`mode: "markdown"`) on the top cited third-party or competitor URL to see what facts, benchmarks, or comparison tables the LLM extracted:

```bash
npx -y parrotrank@0.2.0 extract <cited-url> --mode markdown --max-credits 1 --json
```

## Step 4: Output Action Plan (No Spam)

Deliver a prioritized Markdown table containing:
1. **Prompt & Missing Engines:** Which engines failed to cite the user's brand.
2. **Exact Cited Off-Site URLs:** Threads/lists to join authentically (disclosure-first, benchmark-backed answers, or PRs to GitHub `awesome-*` lists).
3. **On-Site Comparison Page Brief:** If competitors win via `/vs-<competitor>` or benchmark pages, generate an answer-first comparison outline + `FAQPage` / `SoftwareApplication` JSON-LD for the user's own site.
