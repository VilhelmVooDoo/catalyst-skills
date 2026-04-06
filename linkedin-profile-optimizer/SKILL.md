---
name: linkedin-profile-optimizer
description: >
  Audits a LinkedIn profile section by section and rewrites the headline, about, and featured
  section for conversion. Use this skill whenever someone asks to "optimize my LinkedIn profile",
  "audit my LinkedIn", "rewrite my headline or about section", "improve my LinkedIn for lead gen",
  or "make my profile convert better". Also trigger when someone says "my profile isn't getting
  results" or "I need to update my LinkedIn after changing my offer". Do NOT use for writing
  weekly content posts (use linkedin-post-writer) or analyzing post performance (use linkedin-analytics-tracker).
metadata:
  author: Catalyst GTM Agency
  version: 1.0.0
  category: linkedin-lead-gen
  dependencies: none
  schedule: on-demand (run after any career pivot or offer change)
---

# LinkedIn Profile Optimizer

Your LinkedIn profile is a conversion page, not a resume. Every section either earns attention from the right person or loses it. This skill audits each section against a conversion-first standard, then rewrites the three highest-leverage sections: headline, about, and featured.

---

## What You Need Before Starting

Ask the user for the following before beginning. Use one AskUserQuestion call with all items:

1. **LinkedIn URL** — or have them paste their current headline + about section
2. **ICP** — who are they trying to attract? Describe the buyer: role, industry, company size
3. **Primary offer** — what's the one thing they want their profile visitor to do or believe after reading?
4. **3 proof points** — specific results, companies worked with, or credentials that matter to the ICP
5. **Current pain point** — what's not working? (No connection requests? Low profile views? Wrong audience?)

---

## Step 1: Profile Audit

Score each section on a 3-point scale: **Strong / Weak / Missing**. The audit tells you where the leverage is before you write a word.

### Headline audit (max impact — shows in search results and connection requests)
- [ ] Does it speak to the ICP's world, not the person's job title?
- [ ] Does it state a specific outcome or result, not just a role?
- [ ] Is it under 220 characters (full visibility without truncation)?
- [ ] Does it avoid buzzwords: "passionate", "results-driven", "thought leader", "guru"?
- [ ] Does it contain at least one ICP-specific keyword for search discoverability?

**Score and note the specific failure if weak.**

### About section audit
- [ ] Does the first 2 lines (before "see more") create a reason to click?
- [ ] Does it open with the reader's problem or outcome — not "Hi, I'm [name]"?
- [ ] Is there a specific proof point in the first paragraph?
- [ ] Does it speak to one ICP — not "I work with businesses of all sizes"?
- [ ] Is there a clear CTA at the end (book a call, DM me, etc.)?

### Featured section audit
- [ ] Is it populated at all?
- [ ] Does the featured item lead with a lead magnet, case study, or proof asset — not a generic company website?
- [ ] Does the thumbnail/title create curiosity or signal authority?

### Experience section audit (quick check only)
- [ ] Do the most recent 2 roles describe outcomes, not just responsibilities?
- [ ] Is there at least one metric or result in each current role description?

---

## Step 2: Rewrite the Headline

Write 5 headline variants. Each variant should use a different angle:

**Variant 1 — Outcome-first**
Format: `I help [ICP] achieve [specific outcome] without [pain or obstacle]`

**Variant 2 — Proof-first**
Format: `[Credibility signal] → [What you do] → [For whom]`

**Variant 3 — Curiosity hook**
Format: `[Counterintuitive claim about their ICP's problem] | [What you do about it]`

**Variant 4 — Benefit-first**
Format: `[Specific result] for [ICP] | [Title/Role]`

**Variant 5 — Keyword-optimized**
Prioritize the exact job titles and pain points the ICP searches for. Lead with the most-searched term.

For each variant, note:
- Character count (must be under 220)
- Primary keyword present (yes/no)
- Benefit-first or curiosity hook
- Recommended use case

**Recommend the strongest 1-2 variants with rationale.**

---

## Step 3: Rewrite the About Section

Structure the about section in this exact sequence. Each block has a specific job.

```
[HOOK — 1-2 lines, before "see more" cutoff]
The problem your ICP faces, stated in their words — not your solution.
This is what makes them click "see more". Do NOT open with your name or title.

[PROOF BRIDGE — 1 paragraph]
State what you've done and for whom, with one specific result.
"In the last 18 months, we've helped [type of company] [specific outcome]."

[THE METHOD — 1-2 paragraphs]
What you do differently. Not a service list — a reframe of how you solve the problem.
Write it as if you're explaining it to a skeptic over coffee.

[SOCIAL PROOF — 3-5 lines]
Client results, company names (if you can), or a specific before/after.
Numbers matter: "$1.2M pipeline generated", "12 enterprise deals sourced", "70+ hours saved per month".

[CTA — 1-2 lines]
One clear action. No options.
"DM me 'audit' and I'll send you [lead magnet]" or "Book a free 20-min call: [link]"
```

**Writing rules:**
- No em dashes
- No "I'm passionate about..."
- No bullet lists in the first paragraph
- Short paragraphs (2-3 lines max)
- Second person in the hook ("You're tired of..." not "My clients are tired of...")

---

## Step 4: Rewrite the Featured Section

The featured section is prime real estate most people waste. Recommend the highest-converting option for this person:

**Option A (highest conversion):** A lead magnet with a benefit-first title
- The title should complete this sentence: "Get the [X] that helps [ICP] [achieve outcome]"
- Thumbnail should show a document cover, screenshot, or data visual — not a headshot

**Option B:** A case study or result post that proves the outcome
- Use the best-performing LinkedIn post that shows results
- Or link to a Catalyst case study from the /customers page

**Option C:** A booking link with a clear offer
- Title: "Book a Free [X]-Minute [Specific Call Name]"
- Description: what they'll walk away with, in 1 sentence

Write the recommended featured title and description (150 chars max for description).

---

## Step 5: Quick Experience Section Wins

For the 1-2 most recent roles, rewrite the first bullet as an outcome statement:

**Before:** "Responsible for managing content marketing strategy and social media campaigns."
**After:** "Built content system that generated $1.3M in pipeline across 8 enterprise accounts in 7 months."

Format: `[Action verb] → [what was built or done] → [specific quantified outcome]`

If metrics aren't available, use scale: team size, budget managed, accounts handled, geography covered.

---

## Output Format

Present the full rewrite as a ready-to-copy document:

```
# LinkedIn Profile Rewrite — [Name]

## Headline Options
**Recommended:** [Variant X]
[headline text]

**Alternative:** [Variant Y]
[headline text]

**Why recommended:** [1-2 sentences]

---

## About Section

[Full rewritten about section — copy-paste ready]

---

## Featured Section

**Recommended:** [Option A/B/C]
Title: [title text]
Description: [description text]
Link to: [asset or booking link]

---

## Experience Section Quick Wins

**[Most Recent Role]:**
Current: [current text]
Rewrite: [outcome-focused rewrite]

---

## Priority Actions (in order)

1. [Most impactful change — usually headline]
2. [Second]
3. [Third]
```

---

## Quality Standards

- **The hook (first 2 lines of about section) is the only thing that matters** until they click "see more". Rewrite it 3 times before settling.
- **The headline shows up in 12+ places on LinkedIn.** Every word is working or wasting space.
- **Avoid the "about section as resume" failure mode.** The reader doesn't care about your career history — they care whether you can solve their problem.
- **One CTA. Always.** Multiple CTAs produce zero action.
