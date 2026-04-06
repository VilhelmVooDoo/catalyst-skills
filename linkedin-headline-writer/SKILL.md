---
name: linkedin-headline-writer
description: >
  Generates 10 LinkedIn headline variants using ICP language. Tests benefit-first vs. curiosity
  hooks. Use this skill whenever someone asks to "write LinkedIn headlines", "test headline
  variations", "generate headline options", "A/B test my LinkedIn headline", or "what headline
  should I use". Also trigger when someone says their current headline "isn't getting clicks" or
  they want to "optimize for a specific audience". Use for weekly headline A/B testing cadence.
  Do NOT use for full profile overhauls (use linkedin-profile-optimizer).
metadata:
  author: Catalyst GTM Agency
  version: 1.0.0
  category: linkedin-lead-gen
  dependencies: none
  schedule: weekly (A/B test rotation)
---

# LinkedIn Headline Writer

LinkedIn headlines drive 80% of profile click-through. They appear in search results, connection requests, comments, and DMs. This skill generates 10 tested headline variants across five frameworks, then recommends the best 2 for A/B testing this week.

---

## Inputs Needed

Ask the user (one AskUserQuestion call):

1. **Name and current title/role**
2. **ICP** — who are they trying to reach? (e.g., "Series A SaaS founders", "VP of Sales at mid-market tech companies")
3. **Primary outcome they deliver** — the specific, measurable result their best clients get
4. **Their biggest credibility signal** — one proof point (a famous client, a specific result, a credential the ICP respects)
5. **Current headline** — what they're using now (to avoid recreating it)
6. **Goal this week** — more connection requests? More inbound DMs? Better search ranking?

---

## Step 1: ICP Language Extraction

Before writing headlines, extract the exact language the ICP uses to describe their own problem.

Think through:
- What do they Google when they have this problem?
- How do they describe their pain in a Slack message to their co-founder?
- What's the specific job title or role they hold?
- What metric do they obsess over?

Write these down as "ICP vocabulary" — the words that will make them stop scrolling.

---

## Step 2: Generate 10 Headline Variants

Write exactly 10 variants across these 5 frameworks (2 per framework):

### Framework 1: Outcome-First (most direct)
States the result the ICP gets. Works best when the outcome is specific and provable.

Format: `I help [ICP] [specific outcome] in [timeframe or constraint]`
- Variant 1A: [Write it]
- Variant 1B: [Write it — different outcome or timeframe angle]

### Framework 2: Proof-First (credibility anchor)
Leads with the most impressive signal — client name, metric, or category leadership.

Format: `[Proof signal] | [What you do] | [For whom]`
- Variant 2A: [Write it]
- Variant 2B: [Write it — different proof signal]

### Framework 3: Curiosity Hook (scroll-stopper)
Opens with a counterintuitive claim or question that makes the ICP need to know more.

Format: `[Counterintuitive statement about their problem] → [What you do about it]`
- Variant 3A: [Write it]
- Variant 3B: [Write it — different tension point]

### Framework 4: Role + Outcome (simple and search-friendly)
Balances keyword optimization with benefit clarity. Works well for search ranking.

Format: `[Title/Role] | [Specific outcome for ICP] | [Credibility signal]`
- Variant 4A: [Write it]
- Variant 4B: [Write it — different emphasis]

### Framework 5: Category Creator (bold positioning)
Names a new category or reframes the role in a way no one else is using.

Format: `[New category name] for [ICP] | [What that means in plain English]`
- Variant 5A: [Write it]
- Variant 5B: [Write it — different category angle]

---

## Step 3: Score Each Variant

Score each of the 10 variants on 4 criteria (1-3 each):

| Criterion | 1 (Weak) | 2 (Solid) | 3 (Strong) |
|-----------|----------|-----------|------------|
| **ICP Language** | Generic industry terms | Recognizable but common | Exact words ICP uses for themselves |
| **Specificity** | Vague outcome | Named outcome, no metric | Specific metric or timeframe |
| **Credibility** | No signal | Implied expertise | Named proof point or client |
| **Click Pull** | No reason to click | Mild curiosity or relevance | Strong desire to learn more |

Max score: 12. Present top 3 by score.

---

## Step 4: A/B Test Recommendation

From the top 3, pick the best 2 for this week's A/B test:

**Week A headline:** [The stronger overall variant — highest total score]
**Week B headline:** [The strongest from a different framework — tests a different angle]

**Testing instructions:**
- Run Week A for 7 days — note connection request acceptance rate and profile views
- Switch to Week B for 7 days — compare the same metrics
- Keep whichever performs better; then test Week A vs. a new Variant

**What to track:** Profile views (LinkedIn shows weekly), connection request acceptance rate (accepted / sent), inbound DMs mentioning the headline.

---

## Output Format

```
# LinkedIn Headline Variants — [Name]

## All 10 Variants

| # | Framework | Headline | Score /12 |
|---|-----------|----------|-----------|
| 1 | Outcome-First | [text] | X |
| 2 | Outcome-First | [text] | X |
| 3 | Proof-First | [text] | X |
| 4 | Proof-First | [text] | X |
| 5 | Curiosity Hook | [text] | X |
| 6 | Curiosity Hook | [text] | X |
| 7 | Role + Outcome | [text] | X |
| 8 | Role + Outcome | [text] | X |
| 9 | Category Creator | [text] | X |
| 10 | Category Creator | [text] | X |

---

## This Week's A/B Test

**Week A (run days 1-7):**
[headline text]
Why: [1 sentence]

**Week B (run days 8-14):**
[headline text]
Why: [1 sentence]

---

## Character Counts
[List character count for each recommended variant — must be under 220]
```

---

## Quality Standards

- **Under 220 characters.** LinkedIn truncates at ~220 in most contexts. Count every character.
- **No "passionate about" or "helping companies grow".** These are the most common failures — they describe every person on LinkedIn.
- **The ICP should read it and think "that's written for me."** If it could apply to five different buyer types, it's too broad.
- **The curiosity hook variants should create genuine tension.** If you could answer the implicit question in one word, it's not strong enough.
