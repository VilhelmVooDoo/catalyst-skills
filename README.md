# Catalyst Skills

Shared Claude Code skill library for the Catalyst GTM Agency team.

Each skill is a `.md` file that Claude reads and executes on command. Drop any skill folder into your project's `.claude/skills/` directory (or `~/.claude/skills/` for global access) and Claude will pick it up automatically.

---

## Skills in This Repo

| Skill | Category | What it does |
|-------|----------|--------------|
| `voice-profiler` | Onboarding | 12-dimension voice analysis. Produces a comprehensive Voice Profile from writing samples. |
| `contributor-research` | Onboarding | 7-step research pipeline on a company + person. Pre-call dossier with company overview, news, person profile, ICP psychographic. |
| `linkedin-post-writer` | Content | Writes LinkedIn posts for any client. Hook, body, close — with humanizer + rubric + hook density quality gates. |
| `article-writer` | Content | Full long-form article pipeline: transcript → content brief → publication-ready draft with self-review checklist. |
| `carousel-builder` | Content | Generates LinkedIn carousel slides (1080×1350px PNG) in Catalyst brand style using Puppeteer. |
| `case-study-writer` | Content | Pipeline-first B2B case studies. Challenge → Solution → Results structure with strict quality rules. |
| `weekly-lead-magnet` | Content | Builds Notion-based gated playbooks/toolkits/checklists. Phase A (idea gen) + Phase B (full build + distribution copy). |
| `irresistible-offer-builder` | Sales | Applies Hormozi's $100M Offers + $100M Leads to build Catalyst's Grand Slam Offer and 100/day cold outreach system. |
| `proposal-agent` | Sales | Transcript → JSX proposal deck in 4 stages: extract → research → strategize → build. |
| `post-call-followup` | Sales | Post-call commitment workflow: Circleback → draft → Slack approval → Notion + Attio. |
| `competitor-intelligence` | Signals | LinkedIn competitor content scraping and outlier analysis. |
| `weekly-content-brief` | Content | Monday morning content strategy brief per client. Aggregates own performance + competitor signals + cross-portfolio hooks. |
| `linkedin-profile-optimizer` | LinkedIn Lead Gen | Section-by-section LinkedIn profile audit. Rewrites headline, about, and featured for conversion. |
| `linkedin-headline-writer` | LinkedIn Lead Gen | Generates 10 headline variants using ICP language. Tests benefit-first vs. curiosity hooks. |
| `linkedin-connection-requester` | LinkedIn Lead Gen | Writes personalized connection notes based on target profile. No templates. |
| `linkedin-content-drafter` | LinkedIn Lead Gen | Drafts full LinkedIn posts in the contributor's voice. Hook, body, CTA — ready to post. |
| `linkedin-comment-engine` | LinkedIn Lead Gen | Generates thoughtful comments on target accounts to build visibility before the pitch. |
| `linkedin-dm-funnel-builder` | LinkedIn Lead Gen | Creates multi-step DM sequences triggered by post engagement keywords. |
| `linkedin-lead-scorer` | LinkedIn Lead Gen | Evaluates inbound leads against ICP criteria. Assigns priority scores. |
| `linkedin-cta-generator` | LinkedIn Lead Gen | Writes CTA variations for posts, profiles, and DMs. Tests urgency vs. value framing. |
| `linkedin-analytics-tracker` | LinkedIn Lead Gen | Summarizes weekly post performance. Identifies top hooks, best days, engagement patterns. |
| `linkedin-followup-sequencer` | LinkedIn Lead Gen | Writes timed follow-up messages for leads who went quiet. Escalates or exits gracefully. |

---

## Setup

### 1. Clone this repo

```bash
git clone git@github.com:catalyst-gtm/catalyst-skills.git ~/Documents/catalyst-skills
```

### 2. Add skills to Claude Code

**Option A — Global (available in all projects):**
```bash
mkdir -p ~/.claude/skills
# symlink or copy skill folders
ln -s ~/Documents/catalyst-skills/voice-profiler ~/.claude/skills/voice-profiler
# repeat for each skill you want globally available
```

**Option B — Project-level (available in a specific project):**
```bash
mkdir -p /path/to/your-project/.claude/skills
cp -r ~/Documents/catalyst-skills/voice-profiler /path/to/your-project/.claude/skills/
```

### 3. Configure environment variables

Copy `.env.example` to `Skills/.env.local` (if using skills that require API access):

```bash
cp .env.example Skills/.env.local
# fill in your values
```

### 4. Brand assets (for carousel-builder)

The carousel builder expects Catalyst brand files at `~/Documents/Brand/`:
- `~/Documents/Brand/headshot.jpg` — author headshot
- `~/Documents/Brand/Catalyst-Wordmark-OffWhite.svg` — logo (off-white variant)
- `~/Documents/Brand/Catalyst-Wordmark-Ink.svg` — logo (ink variant)

---

## Required Environment Variables

See `.env.example` for the full list. Key vars:

| Variable | Used by |
|----------|---------|
| `SUPABASE_URL` | post-call-followup, competitor-intelligence, weekly-content-brief |
| `SUPABASE_SERVICE_ROLE_KEY` | Same as above |
| `ANTHROPIC_API_KEY` | article-writer (Gemini writer script) |
| `NOTION_API_KEY` | case-study-writer, weekly-lead-magnet, post-call-followup |
| `SLACK_BOT_TOKEN` | post-call-followup |
| `SLACK_FOLLOWUPS_CHANNEL_ID` | post-call-followup |
| `ATTIO_API_KEY` | post-call-followup |
| `ORDINAL_API_KEY` | weekly-content-brief |

Supabase URL and Notion DB IDs are pre-configured for the shared Catalyst workspace.

---

## Dependency Chain (weekly pipeline)

The weekly content pipeline runs in this order:

```
1. linkedin-performance-sync   → populates posts table
2. competitor-intelligence     → populates content_intelligence
3. hook-bank-builder           → populates hooks_library
4. weekly-content-brief        → uses all three above
```

Run them in order every Monday morning.
