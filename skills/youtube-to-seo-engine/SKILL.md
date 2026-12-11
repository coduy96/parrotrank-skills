---
name: youtube-to-seo-engine
description: >-
  Zero-Slop YouTube-to-SEO Engine — turn a founder's YouTube video transcript or
  X Article plus live Google SERP/PAA/AI Overview data into an answer-first,
  schema-valid SEO & AEO article. Use when repurposing founder videos, podcasts,
  or threads into high-ranking technical content.
license: MIT
metadata:
  version: "0.3.0"
  homepage: "https://parrotrank.com"
---

# Zero-Slop YouTube-to-SEO Engine

Generic AI-generated blog posts ("AI slop") lose rankings and churn readers. This workflow turns a founder's **real** YouTube video transcript or X Article — grounded in live Google SERP, People Also Ask (PAA), and AI Overview data from ParrotRank — into an authoritative, answer-first article engineered for both Google Search and AI citations.

## Inputs Required
1. Video transcript or founder's X Article draft (contains real stories, numbers, and opinions).
2. Target domain (`<domain>`) and primary topic/keyword (`<keyword>`).

## Step 1: Pull Live SERP, PAA & AI Overview Data (`1–2` credits)

Call `serp_rank_check` and `keyword_intel` (`mode: "autocomplete"`) via ParrotRank MCP (or CLI):

```bash
parrotrank serp "<keyword>" --domain <domain> --gl us --aio --max-credits 1 --json
parrotrank keywords "<keyword>" --mode autocomplete --max-credits 1 --json
```

Optionally pull competitor angle from a top-ranking URL via `extract_competitor_page` (`1` cr):

```bash
parrotrank extract <top-serp-url> --mode markdown --max-credits 1 --json
```

## Step 2: Structure Answer-First + Zero-Slop Draft

Follow these strict content rules:
1. **Preserve Founder Voice & Concrete Proof:** Keep specific metrics, timestamps, code snippets, and firsthand lessons from the transcript. Never invent fake case studies or generic filler intros ("In today's fast-paced digital landscape...").
2. **Answer-First Formatting (`<= 60` words):** Every `<h2>` / `<h3>` (mapped from real `paa_questions[]` and `ai_overview` subtopics) MUST be followed immediately by a crisp `35–60` word direct-answer paragraph so LLMs and featured snippets extract it cleanly.
3. **Internal & Product Links:** Link naturally to the relevant tool/docs page and verify slug + canonical + `Article` / `FAQPage` JSON-LD.

## Step 3: Pre-Publish Offline AEO Verification (`$0 COGS`)

Save the rendered HTML or Markdown draft locally and run:

```bash
npx aeo-lint --dir ./dist --query "<keyword>" --json
# or: parrotrank audit --local --dir ./dist --query "<keyword>" --json
```

Confirm `answer_first_score >= 85`, valid JSON-LD `Article` + `FAQPage` schema (no deprecated `HowTo`), and clean `<h1>` -> `<h2>` -> `<h3>` hierarchy before publishing.
