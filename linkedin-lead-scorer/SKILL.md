---
name: linkedin-lead-scorer
description: >
  Evaluates inbound LinkedIn leads against ICP criteria and assigns priority scores.
  Use this skill whenever someone asks to "score my connection requests", "triage my leads",
  "prioritize my LinkedIn pipeline", "who should I follow up with first", "score this list of
  prospects", or "which of these leads are worth pursuing". Works for single leads and batches.
  Especially useful when receiving 50+ connection requests per week and needing a system
  to focus time on highest-close-probability leads.
metadata:
  author: Catalyst GTM Agency
  version: 1.0.0
  category: linkedin-lead-gen
  dependencies: none
  schedule: weekly (Monday triage of new connections)
---

# LinkedIn Lead Scorer

When you're receiving 50+ connection requests or new connections per week, not all of them deserve the same follow-up energy. This skill scores each lead against your ICP criteria, assigns a priority tier, and tells you exactly what to do with each one.

---

## The Scoring System

Each lead is scored across 5 dimensions (0-2 points each). Max score: 10.

| Dimension | 0 | 1 | 2 |
|-----------|---|---|---|
| **Role fit** | Wrong title/function | Adjacent role (could benefit) | Exact ICP title |
| **Company fit** | Wrong size/stage/vertical | Partial fit (1-2 criteria match) | Exact ICP company profile |
| **Buying signal** | No signal | Engaged with your content / mutual connection | Posted about the problem, actively seeking solutions, or asked a question |
| **Timing signal** | No urgency indicator | Recent role change or company growth signal | Actively hiring in relevant function OR company in a transition stage |
| **Engagement quality** | No interaction | Liked a post or basic connection | Commented meaningfully, sent a note, or referenced your content |

**Priority Tiers:**
- **Tier 1 (8-10):** Hot. Follow up within 24 hours.
- **Tier 2 (5-7):** Warm. Follow up this week with a value-add message.
- **Tier 3 (3-4):** Cool. Add to nurture list. No immediate outreach.
- **Tier 4 (0-2):** No fit. Archive or accept without following up.

---

## Inputs Needed

Ask the user (one AskUserQuestion call):

1. **ICP definition** — target title(s), company size/stage, vertical, geography, and any disqualifiers
2. **Lead list** — paste names + companies + any context, or LinkedIn URLs to research
3. **What you're selling / offering** — so scoring can assess relevance
4. **Your current capacity** — how many follow-ups can you do this week? (helps prioritize tiers)

---

## Step 1: Define the Scoring Rubric for This ICP

Before scoring any leads, translate the user's ICP into specific scoring criteria.

Example:
```
ICP: Founder or CMO at Series A-B B2B SaaS company, US-based, 10-150 employees

Role fit (2 pts): Founder, Co-founder, CMO, VP Marketing, Head of Growth
Role fit (1 pt): CRO, VP Sales, CEO (adjacent), Director of Marketing
Role fit (0 pts): Investor, Student, IC contributor, non-B2B

Company fit (2 pts): B2B SaaS, Series A-B, 10-150 employees, US
Company fit (1 pt): B2B SaaS but wrong stage (pre-seed or Series C+) OR wrong size
Company fit (0 pts): Non-SaaS, non-B2B, or outside US

[continue for each dimension]
```

Write the rubric before scoring. This makes the scoring consistent and auditable.

---

## Step 2: Research Each Lead

For each lead, extract:
- Current title and company (LinkedIn profile or from the list)
- Company size and stage (from LinkedIn company page, Crunchbase, or web search if needed)
- Any recent activity signals (post engagement, content they shared, profile update)
- Connection source (did they find you organically? Respond to a post? Mutual?)

For batches over 20, score from the list data first and flag the ones that need deeper research.

---

## Step 3: Score Each Lead

Apply the rubric to each lead. For each dimension:
- Be specific about why you gave the score
- Note the single strongest signal (what made this person a Tier 1 vs. Tier 2)

---

## Step 4: Prescribe the Follow-Up Action

For each tier, write the exact next action:

**Tier 1 follow-up message template:**
```
Hey [Name], thanks for connecting. Noticed [specific signal — a post they wrote, the role they're in, the stage of their company]. We help [their ICP profile] [specific outcome]. Worth a quick conversation?
```

**Tier 2 follow-up message template:**
```
Hey [Name], good to be connected. Saw you're [at company / in role / building X] — sharing this [resource] in case it's useful where you are right now: [link or description]. Let me know if it's relevant.
```

**Tier 3 action:** Add to content list. Send a connect-and-engage sequence over 30 days. No direct outreach yet.

**Tier 4 action:** Accept the connection. Add to general network. No active follow-up.

---

## Output Format

```
# Lead Scoring Report — [Date]
ICP: [One-line summary of ICP criteria used]

---

## Tier 1 — Follow Up Today (8-10 pts)

| Name | Company | Score | Strongest Signal | Recommended Message |
|------|---------|-------|-----------------|---------------------|
| [name] | [co] | X/10 | [signal] | [message text or "see template"] |

---

## Tier 2 — Follow Up This Week (5-7 pts)

| Name | Company | Score | Key Criterion | Action |
|------|---------|-------|--------------|--------|
| [name] | [co] | X/10 | [criterion] | Value-add DM |

---

## Tier 3 — Nurture (3-4 pts)

| Name | Company | Score | Why Not Tier 2 |
|------|---------|-------|----------------|
| [name] | [co] | X/10 | [reason] |

---

## Tier 4 — Archive (0-2 pts)

Count: [X leads]
Reason: [Most common disqualifier in this batch]

---

## This Week's Focus
- Tier 1 outreach: [X leads] — target: complete by [day]
- Tier 2 outreach: [X leads] — target: complete by [day]
- Capacity check: [Are you over capacity? If yes, which Tier 2 leads to defer?]
```

---

## Quality Standards

- **Score honestly.** The point is to focus your time, not to convince yourself every lead is worth pursuing.
- **One strongest signal per lead.** The score is a proxy — the single strongest signal tells you more than the total.
- **Don't confuse engagement with intent.** Liking 5 posts signals awareness, not buying intent. Score accordingly.
- **Revisit Tier 3 monthly.** A lead who scores 4 today might score 8 after a role change or funding round. Check in.
