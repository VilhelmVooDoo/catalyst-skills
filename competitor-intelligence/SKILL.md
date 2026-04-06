---
name: competitor-intelligence-sweep
description: >
  Weekly job that scrapes reference/competitor LinkedIn accounts and analyzes their
  posts for topic intelligence and content inspiration. Writes findings to the
  content_intelligence table with topic tags, engagement outlier detection, and
  actionable content angles for the client. Use this skill whenever the user mentions
  competitor analysis, content research, LinkedIn scraping, competitive intelligence,
  monitoring competitor posts, analyzing competitor content, or reviewing competitor
  performance — even if they don't explicitly ask for this skill. Do NOT use for
  adjacent-niche trend analysis (use trend-signal-pull), hook extraction from own
  posts (use hook-bank-builder), or content calendar generation (use content-calendar-generator).
metadata:
  author: Catalyst GTM Agency
  version: 1.1.0
  category: intelligence
  dependencies: none (uses MCP LinkedIn Searcher)
  schedule: Monday morning (independent, parallel with linkedin-performance-sync)
---

## Overview

Every week, fetches LinkedIn posts from each client's reference accounts (content creators tracked as competitive inspiration), analyzes what topics are performing, and writes findings to `content_intelligence`. The goal is not just to understand what worked for competitors — it's to surface performing topics that can inspire the client's own content.

## Instructions

1. **Fetch reference accounts from Notion** — For each client, look up their executive record in the **🤠 Executives (NEW)** Notion database (ID: `2ab71f4be48180fd81dcc3079181955e`). The `Reference Accounts` field contains a mix of text and LinkedIn URLs. Extract all `linkedin.com/in/{username}` URLs from that field to get the list of accounts to scrape. Do NOT use `client_profiles.competitor_accounts` in Supabase — that field is not maintained.

2. **Fetch posts via MCP LinkedIn Searcher** — Use `mcp__claude_ai_Linkedin_Searcher__get_linkedin_person_posts` for each account. Parameters:
   - `url`: full LinkedIn profile URL (e.g. `https://www.linkedin.com/in/gisenberg/`)
   - `dateFilter`: `{"mode": "inTheLast", "inTheLast": "P7D"}` (last 7 days)
   - `limit`: 10
   - Fetch all accounts in parallel. If an account returns no results, mark it as silent for the week — do not write a failed record.

3. **Analyze each post inline** — For each post, determine:
   - `hook_text`: first 1–2 sentences (opening hook)
   - `format_type`: `text` or `image` (use `image` if the post references a visual, meme, or infographic)
   - `angle`: short topic tag describing what the post is about (e.g. "AI layoffs / future of work", "LinkedIn strategy / visibility vs relevance")
   - `why_it_worked`: 2–3 sentences analyzing why it performed + a specific content inspiration angle for the client (prefixed with "Inspires [client name]:")

4. **Calculate engagement outliers** — Sum reactions + comments for all posts. Calculate average. Posts with 2x+ the average get `outlier: true`.

5. **Clear and rewrite content_intelligence for this client/week** — DELETE existing rows for `client_id + week_of` before inserting, so re-runs are idempotent. Then INSERT one row per post with:
   - `client_id`: client UUID
   - `source_type`: `'competitor'`
   - `source_account`: LinkedIn username
   - `post_url`: share URL or activity URL
   - `hook_text`: opening hook (max 500 chars)
   - `format_type`: `text` or `image`
   - `angle`: short topic tag
   - `why_it_worked`: analysis + content inspiration
   - `engagement_score`: reactions + comments (integer)
   - `outlier`: boolean (2x average)
   - `failed`: false
   - `scraped_at`: current timestamp
   - `week_of`: Monday of current week (YYYY-MM-DD)

6. **Generate intelligence brief** — Write a markdown file to `Skills/competitor-intelligence-sweep/intelligence/{client_id}/{YYYY-MM-DD}.md`. The brief should lead with **Trending Topics This Week** — clusters of 2+ posts covering similar themes with specific content inspiration for the client. Include outlier deep dives, format distribution, and a ranked post table. See the brief at `intelligence/92d67f5e-3626-4481-a192-e7bb6fd5c75f/2026-03-04.md` as the reference format.

## content_intelligence Table Schema

```
id                uuid        PK
client_id         uuid        FK → clients
source_type       text        'competitor'
source_account    text        LinkedIn username
post_url          text        LinkedIn post URL
hook_text         text        Opening hook (≤500 chars)
format_type       text        'text' | 'image'
angle             text        Short topic tag
why_it_worked     text        Analysis + content inspiration
engagement_score  integer     reactions + comments
outlier           boolean     true if 2x+ average
failed            boolean     false for successful scrapes
failure_reason    text        null for successful scrapes
scraped_at        timestamptz
week_of           date        YYYY-MM-DD
```

## Reference Context

**Client:** Will Leatherman — `92d67f5e-3626-4481-a192-e7bb6fd5c75f`

**Source of truth for reference accounts:** Notion 🤠 Executives (NEW) DB → `Reference Accounts` field (text containing LinkedIn URLs). Extract usernames with regex `linkedin\.com/in/([a-zA-Z0-9_-]+)`.

**LinkedIn scraping:** MCP LinkedIn Searcher (`mcp__claude_ai_Linkedin_Searcher__get_linkedin_person_posts`). No Apify. No API key required.

**Supabase connection:** `https://yvarbbnzspppmvciaqvd.supabase.co` — load from `Skills/.env.local` (`SUPABASE_URL`, `SUPABASE_SERVICE_KEY`)

**Outlier threshold:** 2x average total engagement (reactions + comments) across all scraped posts for that week

**Brief archive path:** `Skills/competitor-intelligence-sweep/intelligence/{client_id}/{YYYY-MM-DD}.md`

**Reference brief:** `Skills/competitor-intelligence-sweep/intelligence/92d67f5e-3626-4481-a192-e7bb6fd5c75f/2026-03-04.md`

**Shared patterns:** See `_refs/common-patterns.md` for Supabase config. See `_refs/error-handling.md` for MCP LinkedIn Searcher errors.

## Common Issues

### MCP LinkedIn Searcher Not Available
**Cause:** LinkedIn Searcher MCP not connected in current session
**Solution:** Verify it's enabled in Settings > Extensions. This skill cannot run without it.

### Reference Accounts Field Empty
**Cause:** Executive record in Notion has no LinkedIn URLs in Reference Accounts
**Solution:** Log "No reference accounts for {client}" and skip. Don't write empty rows to content_intelligence.

### LinkedIn Account Returns No Posts
**Cause:** Account inactive this week, or URL format wrong
**Solution:** Log as "silent for the week" and continue. Verify URL is `https://www.linkedin.com/in/{username}/`.
