# ParrotRank Plugin Rules

- **Offline-first for local repos:** When auditing a local codebase or build output (`./dist`, `./build`, `./out`, `./public`), run `npx -y aeo-lint@0.1.0 --dir <dir> --json` (100% offline, 0 credits) before spending cloud credits on `audit_site_aeo`.
- **Never duplicate paid calls on async handoff:** If any ParrotRank MCP tool returns `status: "pending"` with a `job_id`, poll `check_job` with that `job_id` (0 credits) instead of calling the original tool again.
- **Avoid unexpected credit spend:** Keep `strict_lighthouse` false on `check_page_speed` (1 credit via Google PSI v5) unless the user explicitly requests DataForSEO Lighthouse (3 credits). Confirm with the user before invoking high-credit batch modes (`>= 8` credits: `keyword_intel` metrics/suggestions/AI volume, `competitor_gap` `keywords`/`ai_citation_pages`, or `domain_profile` `full_aeo`).
- **Handle 402 cleanly:** If a ParrotRank tool returns a `402` insufficient-credits error containing a checkout URL, surface that URL directly to the user so they can top up non-expiring PAYG credits.
- **Header/OAuth auth only:** Never pass API keys via `?api_key=` query parameters; rely on the plugin's built-in OAuth 2.1 MCP connection or `Authorization: Bearer` headers.
