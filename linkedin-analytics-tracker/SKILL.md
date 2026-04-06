---
name: linkedin-analytics-tracker
description: >
  Summarizes weekly LinkedIn post performance and identifies top hooks, best posting days,
  and engagement patterns. Use this skill whenever someone asks to "review my LinkedIn
  performance", "analyze my post analytics", "what's working on LinkedIn", "summarize my
  engagement this week", "which posts performed best", or "build a content strategy from
  my analytics". Run weekly for data-driven content decisions. Do NOT use for generating
  new posts (use linkedin-content-drafter) or scoring leads (use linkedin-lead-scorer).
metadata:
  author: Catalyst GTM Agency
  version: 1.0.0
  category: linkedin-lead-gen
  dependencies: Ordinal (preferred) or LinkedIn native analytics
  schedule: weekly (Monday morning, before content planning)
---

# LinkedIn Analytics Tracker

Data-driven content strategy starts with knowing what's actually working — not what feels like it should work. This skill synthesizes weekly post performance into actionable signals: top hooks, best formats, optimal days, and declining patterns.

Run this before planning any new content. The data tells you what to double down on.

---

## Data Sources

In priority order:

1. **Ordinal analytics** (preferred) — use the `analytics-linkedin-posts` MCP tool to pull post performance for the client
2. **LinkedIn Creator Studio** — if Ordinal isn't available, ask the user to export or paste the weekly analytics table
3. **Manual paste** — user copies post stats from LinkedIn (impressions, reactions, comments, reposts per post)

If using Ordinal, pull the last 14 days of posts. If using manual data, ask for the last 10 posts minimum.

---

## Inputs Needed

Ask the user (one AskUserQuestion call):

1. **Client or profile name** — whose analytics are we reviewing?
2. **Time period** — last 7 days? 14 days? Last month?
3. **What to focus on** — engagement rate? Follower growth? DM conversions? Comment volume?
4. **Context for this week** — did anything unusual happen? (Went viral, took time off, changed strategy?)

If using Ordinal, you can pull the data automatically once you have the profile name.

---

## Step 1: Pull the Data

**Using Ordinal:**
Call `analytics-linkedin-posts` with the relevant account. Pull:
- Post text (first 100 chars)
- Posted date and time
- Impressions
- Reactions
- Comments
- Reposts/shares
- Engagement rate (reactions + comments + reposts / impressions)

**Using manual data:**
Ask the user to paste the data in any format. Normalize it into:
```
| Post | Date | Day | Impressions | Reactions | Comments | Reposts | Eng Rate |
```

---

## Step 2: Calculate the Engagement Baseline

Before identifying outliers, establish the baseline:

```
Total posts analyzed: [X]
Average engagement rate: [X%]
Median engagement rate: [X%]
Top quartile threshold (25% of posts): engagement rate ≥ [X%]
Bottom quartile threshold (25% of posts): engagement rate ≤ [X%]
```

**Outperformer:** Any post with engagement rate ≥ 1.5x the average
**Underperformer:** Any post with engagement rate ≤ 0.5x the average

---

## Step 3: Analyze Top Hooks

Extract the first 2 lines of every top-performing post (above baseline). Look for patterns:

**Hook pattern audit:**
- What's the most common opening structure in top performers? (Fragment, question, story opener, bold claim, number)
- What's the average character count of the first line in top performers vs. underperformers?
- Are any specific words or phrases appearing in multiple top hooks?
- What did the bottom performers open with? (What to avoid)

**Document findings as:**
```
Top hook patterns:
1. [Pattern] — appears in [X] of top [X] posts — Example: "[verbatim example]"
2. [Pattern] — [frequency] — Example: "[verbatim example]"

Hook patterns to avoid:
1. [Pattern] — appears in [X] of bottom posts — Example: "[verbatim example]"
```

---

## Step 4: Identify Format Performance

Group posts by format type (Story / Hot Take / Framework / List / Confession / Observation):

```
| Format | Avg Engagement Rate | # Posts | Trending Up/Down/Flat |
|--------|--------------------|---------|-----------------------|
| Story | X% | X | Up |
| Hot Take | X% | X | Flat |
| Framework | X% | X | Down |
| [etc.] | | | |
```

**Top format this week:** [Format] at [X%] average engagement
**Declining format:** [Format] — drop of [X%] from prior period

---

## Step 5: Best Days and Times

Group posts by day of week and post time:

```
| Day | Posts | Avg Engagement Rate |
|-----|-------|---------------------|
| Mon | X | X% |
| Tue | X | X% |
| Wed | X | X% |
| Thu | X | X% |
| Fri | X | X% |
```

**Best day this period:** [Day] at [X%]
**Worst day:** [Day] at [X%]

If time data is available, identify the best posting window (e.g., "7-9am outperforms 2-4pm by 40%").

---

## Step 6: Synthesize Strategy Signals

Based on all analysis, produce 3-5 actionable signals for next week's content planning:

**Format:** `Signal: [What to do] — Evidence: [What the data showed]`

Example signals:
- "Double down on Story format — averaging 2.8% vs. 1.1% for all other formats this period"
- "Avoid Framework posts on Friday — zero top performers in 6 Friday framework posts"
- "Test hooks that start with a number — 4 of top 5 posts opened with a specific metric"
- "Post Tuesday and Wednesday — both days averaging above baseline, Thursday consistently below"
- "Your top post got 3x the average from the 'here's what nobody tells you about X' hook structure — build two more with this structure"

---

## Output Format

```
# LinkedIn Analytics Report — [Name] — [Date Range]

## Baseline
Posts analyzed: [X] | Avg engagement: [X%] | Median: [X%]
Outperformer threshold: [X%] | Underperformer threshold: [X%]

---

## Top 3 Posts

**1. [First few words of post]**
Date: [date] | Format: [type]
Impressions: [X] | Engagement rate: [X%] | [X reactions / X comments]
Why it worked: [1-2 sentences]

**2. [Post excerpt]**
[same structure]

**3. [Post excerpt]**
[same structure]

---

## Hook Patterns

Top performing hooks:
1. [Pattern] — [frequency] — Example: "[hook text]"
2. [Pattern] — [frequency] — Example: "[hook text]"

Avoid:
1. [Pattern] — underperforming [X%] below baseline]

---

## Format Performance
[Table from Step 4]
Double down on: [format]
Deprioritize: [format]

---

## Best Days
[Table from Step 5]
Post on: [Day(s)]
Avoid: [Day]

---

## Strategy Signals for Next Week
1. [Signal + evidence]
2. [Signal + evidence]
3. [Signal + evidence]
4. [Signal + evidence]
5. [Signal + evidence]
```
