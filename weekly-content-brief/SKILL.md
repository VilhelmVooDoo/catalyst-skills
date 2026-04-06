---
name: weekly-content-brief
description: >
  Weekly job that generates a content strategy brief for each client. Pulls their
  own LinkedIn performance, competitor intelligence, and anonymized top hooks from
  across the client portfolio — then generates 5 post angles via Claude. Writes a
  Notion page to the INTERNAL Documents Database and archives a markdown file. Use
  this skill whenever someone mentions weekly content planning, Monday briefs, content
  strategy reviews, LinkedIn planning, content angles, or what to post this week —
  even if they don't explicitly name this skill. Do NOT use for client-facing reports
  (use weekly-performance-debrief), full monthly content calendars from transcripts
  (use content-calendar-generator), or hook extraction/classification (use hook-bank-builder).
metadata:
  author: Catalyst GTM Agency
  version: 1.1.0
  category: content-strategy
  dependencies: linkedin-performance-sync, competitor-intelligence-sweep, hook-bank-builder
  schedule: Monday morning (last in pipeline)
---

## Overview

Every Monday, for each active client, this skill generates a content strategy brief that aggregates three intelligence sources into 5 actionable post angles:
1. The client's own LinkedIn performance from the last 7 days
2. Competitor/reference account outliers from `content_intelligence`
3. Top hooks from other clients in the portfolio (anonymized)

Output is a Notion page in the INTERNAL Documents Database + a markdown archive.

## Instructions

1. **Load all clients** — Query `client_profiles` for `client_id, executive_name, company_name`. Iterate over all clients.

2. **Pull own performance** — Query `linkedin_performance` WHERE `client_id = this_client` AND `published_at >= 7 days ago`. Order by `engagement_rate DESC`.

3. **Pull competitor intelligence** — Query `content_intelligence` WHERE `client_id = this_client` AND `scraped_at >= 7 days ago`. Order by `outlier DESC, engagement_score DESC`. Limit 10.

4. **Pull cross-portfolio hooks** — Query `hooks` WHERE `client_id != this_client`. Order by `engagement_score DESC`. Limit 10. These are anonymized — never attribute them to a specific client name.

5. **Generate 5 content angles via Claude** — Send all three data sources to Claude with this framing:
   - Focus on GTM, revenue leadership, AI-driven growth, executive positioning
   - Each angle needs: `hook` (LinkedIn-ready 1-2 sentence opener), `angle` (short topic label), `format` (text or image), `reasoning` (why it will perform)
   - Return as JSON array of 5 objects

6. **Create Notion page in INTERNAL Documents Database** (`2a971f4be48180fbbd86f28d2a5fa8e9`) with:
   | Property | Value |
   |----------|-------|
   | `Name` | "Weekly Content Brief — {Client} — {YYYY-MM-DD}" |
   | `Type` | `Strategy Document` |
   | `Tags` | `Content Strategy` |
   | `Uploaded By` | `Catalyst Team` |
   | `Date` | Week start date |
   | `Meeting Type` | `N/A` |
   | `Scope` | `Individual` |
   | `Keywords` | Comma-joined angle labels |
   | `Quick Notes` | "{N} posts · {M} competitor posts · 5 angles generated" |
   | `😄 Clients INTERNAL (NEW)` | Relation → client record (if DB is shared with integration) |

   **Page body:**
   - Headline callout
   - Your Last 7 Days (own performance metrics + top post)
   - What's Working Across the Portfolio (anonymized top hooks)
   - Competitor Signals This Week (outliers flagged with ⭐)
   - 5 Content Angles for This Week (hook + format + reasoning per angle)

7. **Archive markdown** — Write to `Skills/wills-weekly-content-brief/briefs/{client-slug}/{YYYY-MM-DD}.md`

## Reference Context

**Supabase connection:** `https://yvarbbnzspppmvciaqvd.supabase.co` — load from `Skills/.env.local`

**INTERNAL Documents DB:** `2a971f4be48180fbbd86f28d2a5fa8e9`

**Clients INTERNAL DB (for relation):** `2a971f4be48181789333000bd6eeb9c4` — relation property: `😄 Clients INTERNAL (NEW)`. Gracefully skip if not accessible.

**Run command:**
```
cd Skills/deploy-skill && npx tsx ../wills-weekly-content-brief/brief.ts
```

**Dependencies (run first):**
1. `linkedin-performance-sync` — populates `linkedin_performance`
2. `competitor-intelligence-sweep` — populates `content_intelligence`
3. `hook-bank-builder` — populates `hooks`

**Note on `hooks.engagement_score`:** Stored as a decimal (0.0–1.0 = engagement rate). Multiply by 100 for display.

**Note on anonymization:** When showing cross-portfolio hooks, never reveal which client they came from. Use generic labels or just omit attribution.

**Shared patterns:** See `_refs/common-patterns.md` for Supabase, Notion, and Claude config.

## Common Issues

See `_refs/error-handling.md` for full patterns.

### Missing Upstream Data
**Cause:** One or more dependency skills haven't run yet
**Solution:** Run in order: linkedin-performance-sync → competitor-intelligence-sweep → hook-bank-builder → this skill. Check each source table has data for current week.

### Hooks Table Empty
**Cause:** hook-bank-builder requires 4+ weeks of data before producing hooks
**Solution:** For new clients, skip the cross-portfolio hooks section and note "Building hook library — available after 4 weeks of data."

### Notion Relation Property Fails
**Cause:** Clients INTERNAL DB relation not accessible via integration
**Solution:** Gracefully skip the relation property. The page will still be created without the client link.
