---
name: offsite-aeo-citation-hunter
description: >-
  Weekly workflow to discover exact third-party Reddit threads, X Articles,
  GitHub awesome-lists, and high-authority pages that ChatGPT, Perplexity,
  Google AI Mode, and Gemini cite for buyer prompts where your brand is absent.
  Use when auditing off-site AI citation gaps or planning AEO outreach.
license: MIT
metadata:
  version: "0.4.0"
  homepage: "https://parrotrank.com"
---

# Off-Site AEO Citation Hunter

AI answer engines (ChatGPT, Perplexity, Google AI Mode, Gemini) frequently cite third-party discussions and comparison lists (Reddit, X Articles, GitHub `awesome-*` repos, docs roundups) over vendor homepages. Use this skill to find the exact off-site URLs shaping buyer answers and close citation gaps.

## Step 1: Audit Live AI Citations for High-Intent Buyer Prompts (`4–5` cr / prompt)

Call `ai_citation_check` via ParrotRank MCP (or CLI) for 2–3 core commercial prompts (e.g. `"best <category> tool for <use case>"`, `"<competitor> alternatives"`):

```bash
parrotrank aeo "<buyer prompt>" --domain <your-domain> --brand "<Your Brand>" --engines chatgpt,perplexity,google_ai_mode,gemini --max-credits 5 --json
```

If a check exceeds 35s and returns `status: "pending"`, call `check_job(job_id)` (or `parrotrank job <job_id> --wait`) at `0` credits.

Record:
- Whether `brand_named` and `domain_cited` are `true`/`false`
- Every URL in `cited_urls[]` and `citation_surfaces[]`
- Which `competitors_named[]` appeared instead

## Step 2: Hunt Live Off-Site Discussions (`1` cr)

Call `competitor_gap` with `mode: "offsite_discussions"` (or CLI) to surface Reddit & forum threads ranking for buyer/alternative keywords:

```bash
parrotrank gap <your-domain> --mode offsite_discussions --query "<competitor> alternative" --limit 20 --max-credits 1 --json
```

For Builder/Fleet accounts wanting the highest-cited third-party pages across AI engines (`45` cr — confirm with user first):

```bash
parrotrank gap <your-domain> --vs <competitor-domain> --mode ai_citation_pages --limit 20 --max-credits 45 --json
```

## Step 3: Extract Winning Page Structure (`1` cr / URL)

Call `extract_competitor_page` (`mode: "markdown"`) on the top cited third-party or competitor URL to see what facts, benchmarks, or comparison tables the LLM extracted:

```bash
parrotrank extract <cited-url> --mode markdown --max-credits 1 --json
```

## Step 4: Output Action Plan (No Spam)

Deliver a prioritized Markdown table containing:
1. **Prompt & Missing Engines:** Which engines failed to cite the user's brand.
2. **Exact Cited Off-Site URLs:** Threads/lists to join authentically (disclosure-first, benchmark-backed answers, or PRs to GitHub `awesome-*` lists).
3. **On-Site Comparison Page Brief:** If competitors win via `/vs-<competitor>` or benchmark pages, generate an answer-first comparison outline + `FAQPage` / `SoftwareApplication` JSON-LD for the user's own site.
