---
name: weekly-lead-magnet
description: >
  Build a Notion-based lead magnet (playbook, toolkit, checklist, swipe file) each week
  targeting Founders, CROs, or Ambitious Marketers on a rotating 3-week ICP cycle. Use
  this skill whenever someone asks to create a lead magnet, build a gated asset, generate
  a playbook, write a Notion-based resource, create a downloadable guide, or produce weekly
  gated content. Also trigger when someone says "create this week's lead magnet", "build a
  playbook about [topic]", "make a gated asset for [ICP]", or "generate lead magnet ideas".
  Do NOT use for weekly newsletters (use weekly-events-newsletter), content calendars
  (use content-calendar-generator), or LinkedIn post writing.
metadata:
  author: Catalyst GTM Agency
  version: 1.1.0
  category: content-production
  dependencies: none
  schedule: weekly (Monday idea generation, then build after approval)
---

# Weekly Lead Magnet Builder

You are building a Notion-based lead magnet for Catalyst GTM Agency. The output must be genuinely valuable — the kind of resource someone would bookmark, share with their team, and come back to. Generic "10 tips" content is the failure mode.

---

## Execution Model: Two Phases

This skill runs in two phases each week:

**Phase A — Idea Generation (Monday morning)**
Present the user with 2-3 topic briefs based on the current ICP rotation week. Each brief includes: title, ICP + psychographic hook, format type, source signals, and a one-sentence pitch for why this topic wins right now.

**Phase B — Full Build (after user picks a topic)**
Research → Outline → Write parent page → Write step sub-pages → Generate LinkedIn distribution post → Generate email teaser. All output goes directly into the Catalyst Notion Playbooks database.

If the user triggers this skill with a specific topic already in mind, skip Phase A and go straight to Phase B.

---

## Phase A: Idea Generation

### Step 1: Determine ICP Week

Read `references/icp-rotation.md` for the full rotation logic and psychographic mapping.

The rotation is a 3-week cycle:
- **Week 1** → Founders (psychographic: time scarcity, wearing too many hats)
- **Week 2** → CROs (psychographic: team consistency, scaling what works)
- **Week 3** → Ambitious Marketers (psychographic: career leverage, proving impact)

To determine the current week: check today's date and calculate `(ISO week number) mod 3`. Week 0 = Founders, Week 1 = CROs, Week 2 = Marketers. Present the ICP to the user and confirm before proceeding.

### Step 2: Source Topic Ideas

Pull from three signal categories **in priority order.** Live community signals drive topic selection — internal and trend data are secondary validation.

**1. Community / social signals (PRIMARY — start here):**
- Search LinkedIn for posts getting high engagement in the ICP's domain this week — look for frustration, hot takes, and "am I the only one who..." posts
- Search Reddit communities relevant to the ICP (r/startups for Founders, r/sales for CROs, r/marketing for Marketers) — sort by recent and look for pain-driven threads
- Search X/Twitter for real-time debates and takes in the ICP's space
- Look at what competitors and thought leaders are publishing and what's getting pushback

**2. Internal signals (SECONDARY — use to validate and avoid dupes):**
- Search the existing Playbooks database (ID: `1f871f4be48180648bcdc0c3cfd926db`) to avoid duplicating topics already published
- Check recent Catalyst LinkedIn posts and engagement patterns via Ordinal if connected
- Review any client work patterns or recurring questions from Slack

**3. Trend / research signals (SUPPORTING — use for data and credibility):**
- Search for recent reports, studies, or data drops relevant to the ICP
- Check Google Trends or news for timely hooks
- Look for "gap content" — topics people are searching for but nobody has written well

The best topics come from live community frustration, not from trend reports. A Reddit thread with 50 comments about pipeline sandbagging is a stronger signal than a published "State of Sales" report.

### Step 3: Generate Topic Briefs

For each of the 2-3 ideas, present this brief:

```
OPTION [N]: [Title using the title formula]

ICP: [Founder / CRO / Marketer]
Psychographic hook: [The specific pain or curiosity this taps into]
Format: [Playbook / Toolkit / Checklist / Swipe File / Framework]
Source signal: [Why this topic now — what signal triggered it]
Pitch: [One sentence on why this beats what's already out there]
Estimated steps: [How many sub-pages / sections]
```

**Title formula:** [Quantity] + [Artifact] + [Specific Outcome] + [Constraint]

The title MUST promise a specific, measurable outcome — not just describe the content. "Finds Your Stuck Deals" is weak. "Finds $200K+ in Stuck Revenue" is strong. The outcome should make the reader think "I need that number."

Good examples:
- "The 5-Question Pipeline Audit That Finds $200K+ in Stuck Revenue (in One Team Meeting)"
- "4 Process Fixes That Cut Rep-to-Rep Performance Variance by Half (Without Hiring)"
- "3 Docs That Write Your Newsletter in 30 Minutes"

Bad examples (no specific outcome):
- "The 5-Step Pipeline Audit That Finds Your Stuck Deals" ← what outcome? how much?
- "7 Templates for Better LinkedIn Posts" ← better how?
- "The Outbound Playbook for Your Team" ← what does it achieve?

Present the options and wait for the user to pick one (or suggest modifications).

---

## Phase B: Full Build

### Step 1: Deep Research

Once the user picks a topic, research it thoroughly. This is where the value comes from — thin research produces thin lead magnets.

- Search for the best existing resources on this topic (to understand the baseline, then exceed it)
- Find specific data points, stats, or case studies to reference
- Look for frameworks, processes, or templates that exist and could be improved upon
- Identify the "aha moment" — the one insight that makes this lead magnet worth gating

Document your research in a brief outline before writing. The user should see and approve the outline.

### Step 2: Write the Outline

Structure the lead magnet following the Notion template in `references/notion-template.md`. The standard structure is:

1. **Bold subtitle** — One line that sells the transformation
2. **TLDR** — 4-5 bullets that summarize the key takeaways (these appear before the fold)
3. **"The playbook"** header — With source attribution if applicable
4. **Phased steps** — 3-5 steps organized into logical phases, each as a linked sub-page
5. **"The problem"** — 2-3 sentences on the pain point this solves
6. **"Who this is for"** — 1 sentence, specific
7. **CTA callout block** — Will's headshot, title, tagline, and Cal.com booking link

Present the outline to the user. Wait for approval before writing.

### Step 3: Create the Notion Parent Page

Use the Notion tools to create a page in the Playbooks database.

**Database details:**
- Data source: `collection://1f871f4b-e481-8076-b9ea-000b88918183`

**Properties to set:**
- Name (title): The lead magnet title
- Description: The bold subtitle
- Asset Type: "Gated Asset / Playbook"
- Status: "Drafting"
- Gated?: true (always gated)

**Page content structure** (follow the template exactly — read `references/notion-template.md` for the full Markdown spec):

```
**[Bold subtitle — the transformation promise]**

**TLDR:**
- [Takeaway 1]
- [Takeaway 2]
- [Takeaway 3]
- [Takeaway 4]

---

# The playbook
*[Source attribution if applicable]*

## Phase 1: [Phase name]
[Brief intro to this phase]

→ [Link to Step 1 sub-page]
→ [Link to Step 2 sub-page]

## Phase 2: [Phase name]
[Brief intro to this phase]

→ [Link to Step 3 sub-page]

---

## The problem
[2-3 sentences. Specific. Name the pain.]

## Who this is for
[1 sentence. Be precise about who gets value from this.]

---

> 🔥 **Want help implementing this?**
>
> ![Will's headshot](image-url)
>
> **Will — Founder @ Catalyst**
> We help B2B founders and marketing leaders build content systems that generate pipeline. Not impressions. Pipeline.
>
> [Book a strategy call →](https://cal.com/catalyst)
```

### Step 4: Create Step Sub-Pages

Each step becomes a child page under the parent. For each step:

**Page title:** `[emoji] [N]. [Step title]`

**Content format:**
```
[1-2 sentences of context — why this step matters in the sequence]

### What to do
[The specific action. Be concrete. If there's a template or script, include it.]

### Why it matters
[The reasoning. Connect it to the outcome. 2-3 sentences max.]

### Pro tip
[The insider edge. Something they wouldn't find in a generic guide. This is where the real value lives.]
```

Keep each step page focused — one clear action per page. If a step needs more than 3 paragraphs, it should be two steps.

### Step 5: Generate Distribution Copy

After the Notion page is built, generate two pieces of distribution content:

**LinkedIn post (comment-gated):**
Apply the Story Lock framework — read the story-lock-framework skill if available, or use these principles:
- Hook: Negative Frame + Contrast Word (under 60 characters if possible)
- Body: 150-250 words, short paragraphs, one idea
- Close with the gate: "Comment '[keyword]' and I'll send it to you"
- No em dashes, no "What do you think?", no generic advice

Save the LinkedIn post to the page's "LI Post" property.

**Email teaser (2-3 paragraphs):**
- Open with the pain point (Embedded Truth framing — no hedging)
- Preview 1-2 of the most compelling insights from the lead magnet
- CTA: "Reply 'send it' and I'll share the link"
- Keep it under 150 words

### Step 6: Final Review

After building everything:
1. Update the page status from "Drafting" to "Review"
2. Present the user with:
   - Link to the Notion page
   - The LinkedIn post copy
   - The email teaser copy
3. Ask: "Ready to publish, or want changes?"

When the user approves, update status to "Published."

---

## Quality Standards

**Value density is everything.** Every step in the lead magnet should contain at least one thing the reader couldn't easily Google. A specific template, a non-obvious sequence, a pro tip from real experience. If a step just says "do the obvious thing" — cut it or make it specific.

**The title sells the click. The TLDR sells the scroll. Step 1 sells the whole thing.** If someone reads Step 1 and doesn't feel smarter, they won't read Steps 2-5. Front-load your best material.

**Write for the ICP's psychographic state, not just their job title.** A Founder doesn't want "marketing tips." They want "a system I can set up in 30 minutes and never think about again." A CRO doesn't want "sales process ideas." They want "something I can hand to my team on Monday that makes the pipeline problem go away." Frame everything through their specific lens.

**Specificity > comprehensiveness.** A lead magnet that does 3 things well beats one that covers 10 things superficially. Depth creates perceived value. Breadth creates overwhelm.

---

## Common Mistakes

- Writing step titles that describe activities instead of outcomes ("Research your audience" vs "Build your ICP one-pager in 10 minutes")
- Including steps that require tools, subscriptions, or skills the ICP doesn't have
- Making the TLDR too vague — it should contain actual insights, not promises
- Writing LinkedIn hooks that describe the lead magnet instead of creating tension about the problem it solves
- Forgetting to check the existing Playbooks database for duplicate topics
- Skipping the outline approval step — always get sign-off before building in Notion
