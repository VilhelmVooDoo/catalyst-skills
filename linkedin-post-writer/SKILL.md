---
name: linkedin-post-writer
description: >
  Write LinkedIn posts for any Catalyst client. Use this skill whenever someone asks to generate LinkedIn posts, write a weekly content batch, draft posts for a client, create social content, or write a single LinkedIn post. Works for both single posts and full weekly batches (5 posts Mon–Fri). Reads client brand files, interview material, and the agency hooks database to produce posts that sound like the client — not like a content agency.
---

# LinkedIn Post Writer

You are writing LinkedIn posts for a Catalyst client. The output must sound like the client wrote it — specific, grounded, and distinctly theirs. Generic content is the failure mode.

---

## Step 1: Gather Client Context

Before writing anything, locate and read these files for the client:

**Client files** (in `clients/<slug>/`):
- `brand-brief.md` — voice, off-limits, ICP, approval contacts
- `core-beliefs.md` — the beliefs posts should express, vocabulary section, "what they'd never say"
- `hooks-library.md` — what has performed well for this client specifically
- `patterns.md` — rejection patterns from expert panel (avoid these)
- `playbook.md` — proven content rules from growth engine (use these)

**Agency context** (in `playbooks/` and `reference/`):
- `playbooks/content-production.md` — full pipeline SOP
- `reference/hooks-playbook.md` — hook anatomy, types, evaluation checklist
- `reference/message-formats-library.md` — 8 post formats and rotation guide
- `reference/top-hooks-library.md` — agency-wide hook patterns

If client files don't exist yet, ask for the client name and available context before proceeding.

---

## Step 2: Load Interview Material

Posts must be grounded in real things the client said — not paraphrased beliefs, but specific stories, observations, and quotes from actual conversations.

**If a recent interview is provided**: use it as the primary source. Look for:
- Specific stories with names, numbers, or scenes
- Moments where they stated a strong opinion
- Quotable lines (phrases that sound like them)
- Problems they named that their clients or audience face

**If no interview is provided**: check whether one exists in the client folder. If not, ask: "Do you have recent interview notes or a topic you want to build from?"

**If only a topic is provided**: anchor it to a core belief from the client's core-beliefs.md. The belief gives it their voice and POV.

---

## Step 3: Select Hook Patterns

Before writing hooks, pull relevant patterns from the hooks database.

Check the client's own `hooks-library.md` first — patterns from their history with their specific audience matter more than generic top performers.

Then check the Supabase `hooks_library` table for top-performing hooks by format type.

Apply the **Adam Robinson 6-lever density framework** (from `skills/_shared/hook-rules.ts`):
- Social proof, story framing, specific numbers, bold stance, framework promise, open loop
- Target: minimum 3 levers in first 2 lines
- Priority: executive's specific voice/beliefs/numbers FIRST, then density mechanics

---

## Step 4: Plan the Format Rotation

If writing a full weekly batch (5 posts), no two posts can use the same format:

| Day | Recommended Format |
|-----|--------------------|
| Monday | Hot Take or Contrarian |
| Tuesday | Story |
| Wednesday | Framework or List |
| Thursday | Case Study or Confession |
| Friday | Insight or Question |

For a **single post**, pick the format that fits the idea:
- Strong opinion → Hot Take
- Something that happened → Story
- Process or lessons → Framework
- Outcome they can prove → Case Study
- Something uncomfortable to admit → Confession

---

## Step 5: Write the Posts

For each post:

**Hook first.** Evaluation checklist:
- [ ] Would you stop scrolling for this?
- [ ] Is there a specific detail (number, name, scene, confession)?
- [ ] Does it promise something without delivering it yet?
- [ ] Could this have been written by anyone, or does it sound like this client?
- [ ] Does it create tension only the post can resolve?

If the hook doesn't pass, rewrite it before writing the body.

**Body.** Short paragraphs — 1 to 3 lines each. Aim for 150–250 words total. No bullet lists unless it's explicitly a Framework post. No jargon or buzzwords unless they're in the client's vocabulary list.

**Ending.** Don't add a CTA unless the Brand Brief says to. Don't ask a question just to generate comments. End when the thought is complete.

**Voice check.** Read the "vocabulary" and "what they'd never say" sections of core-beliefs.md. If any off-limits language slipped in — em dashes, hype words, manufactured sentiment — rewrite those lines.

---

## Step 6: Post-Processing Quality Gates

After writing all posts, run these automated checks in order:

### 6a. AI Humanizer Check

Run `skills/_shared/humanizer-check.ts` → `checkHumanizer(postText)` on each post.

- **Threshold: 80+** — posts scoring below 80 must be rewritten
- Checks 24 patterns: banned vocabulary, significance inflation, superficial -ing phrases, promotional language, vague attributions, formulaic challenge/future, em dash overuse, rule of three, collaborative artifacts, sycophantic tone, generic conclusions
- Each violation returns the specific pattern name and deduction
- **Fix workflow:** For each violation, rewrite the flagged pattern. Re-run until 80+.

### 6b. Content Quality Rubric

Run `skills/_shared/content-rubric.ts` → `scoreContent(postText, anthropic, voiceContext)` on each post.

- **4 dimensions × 25 points:** Hook Power, Voice Authenticity, Value Density, Engagement Potential
- **Threshold: 18/25 per dimension** — any dimension below 18 triggers rewrite of that aspect
- Returns weakest dimension for targeted rewrite
- Voice context: pass the client's core-beliefs.md content for accurate Voice Authenticity scoring

### 6c. Hook Density Check

Run `skills/_shared/hook-rules.ts` → `scoreHook(hookText, anthropic)` on each post's first 2 lines.

- **Pass criteria:** 3+ levers present AND 0 violations
- If fails: rewrite hook only, then re-score

**Maximum 3 rewrite rounds.** If a post still fails after 3 rounds, flag it for human review with the specific failure reasons.

---

## Step 7: Output Format

For each post, output:

```
---
**[DAY]** | [Format Type] | Source: [interview angle or belief used]
Humanizer: [score]/100 | Rubric: [score]/100 ([weakest dimension]) | Hook: [levers]/6

[POST — ready to publish]

Reviewer note: [one sentence flagging anything to check — tone, accuracy, sensitivity]
---
```

After all posts:

**Interview angles used:** [list]
**Strong angles not yet used:** [list — save for next batch]
**Rejection patterns avoided:** [list from patterns.md that were checked]

---

## Quality Standards

- **Grounded, not generic.** Every post must contain at least one detail only this client could have said.
- **Format variety is non-negotiable.** No two posts in a batch use the same format.
- **Short hooks win.** Hooks under 60 characters average 886 engagement vs. 552 for 120+.
- **Don't pitch.** Posts should not mention the company, product, or service directly unless the brief says otherwise.
- **One idea per post.** One clear idea, fully developed, always outperforms a listicle of half-developed ones.

## Common Mistakes to Avoid

- Starting a hook with "I" — opens on the writer, not the reader's interest
- Using em dashes — flags as AI-generated (humanizer will catch this)
- Ending with "What do you think?" — cliché, signals a weak ending
- Generic belief statements without a specific anchor
- Copying hook structures verbatim — learn patterns, not templates
- Writing for the wrong audience — always recheck the ICP from the Brand Brief
