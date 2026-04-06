---
name: linkedin-comment-engine
description: >
  Generates thoughtful, personalized comments on target LinkedIn accounts to build visibility
  before the pitch. Use this skill whenever someone asks to "write comments for [list of people]",
  "warm up these prospects with engagement", "build visibility before outreach", "comment on
  target accounts", or "create a comment strategy". Comments convert 3x better than cold DMs
  because they establish presence before the ask. Do NOT use for writing posts (use
  linkedin-content-drafter) or DM sequences (use linkedin-dm-funnel-builder).
metadata:
  author: Catalyst GTM Agency
  version: 1.0.0
  category: linkedin-lead-gen
  dependencies: none
  schedule: daily (3-5 comments per target, 5+ days before outreach)
---

# LinkedIn Comment Engine

Comments are the warmest cold outreach channel on LinkedIn. A thoughtful comment on someone's post puts your name in their notifications, in front of their audience, and in their comment section — all before you send a single DM. Done right, they make you familiar. Done wrong, they make you annoying.

This skill generates comments that build genuine visibility — not "Great post!" spam that gets ignored.

---

## Why Comments Before DMs

Comments convert 3x better than cold DMs because:
1. The prospect sees your name 3-5 times before you message them
2. You've added value in their own comment section — you're associated with their content
3. When your DM arrives, you're not a stranger
4. Your comments are visible to their entire audience — secondary visibility

The rule: **comment for 5+ days before sending a connection request or DM.** Let familiarity do the work.

---

## Inputs Needed

Ask the user (one AskUserQuestion call):

1. **Target list** — names, LinkedIn URLs, or paste the posts you want commented on
2. **Goal** — warming up for a connection request? Pre-DM visibility? Staying top of mind with existing connections?
3. **Your POV** — what topic or angle are you known for? What perspective can you consistently add?
4. **Volume** — how many comments per day, how many targets?

---

## Step 1: Categorize the Post Type

Before writing any comment, identify what kind of post it is — each type needs a different comment strategy:

| Post Type | What it is | Comment Strategy |
|-----------|------------|-----------------|
| **Opinion/Take** | A strong claim or contrarian view | Extend, challenge gently, or add evidence |
| **Story** | Personal narrative with a lesson | Connect to the lesson with your own experience |
| **Framework/List** | Tactical or educational content | Add the one thing they missed, or reinforce the strongest point |
| **Win/Announcement** | Company news, results, milestone | Acknowledge specifics, not just congratulations |
| **Question** | Asking their audience something | Answer with a specific, non-generic response |
| **Observation** | A trend or market insight | Add data, nuance, or a contradicting signal |

---

## Step 2: Write the Comment

Apply the right comment structure based on post type:

### For Opinion/Take posts:
```
[Affirm or acknowledge the core idea in 1 sentence — not "great post" but what you actually agree with]

[Add one specific piece of evidence, experience, or context that strengthens or nuances the take]

[Optional: a mild counter-signal or "the one exception" — this sparks a reply]
```
Example: "The part about discovery calls being longer in 2025 tracks with what we're seeing too. Most reps are treating them like demos in disguise — the discovery never actually happens. The companies getting it right are separating the two completely."

### For Story posts:
```
[Name the specific moment in the story that resonated — not "this is inspiring" but which part and why]

[Connect it to something real from your own experience — brief, not self-promotional]
```
Example: "The moment where the client pushed back on the first proposal but you held the price — that's where most agencies fold. The ones who don't are the ones who know what the outcome is actually worth."

### For Framework/List posts:
```
[Acknowledge the strongest point specifically]

[Add the one thing the list missed, or the edge case that matters to this audience]
```
Example: "Step 3 is the one most people skip. What you're describing as 'activation' is usually where the handoff between marketing and sales breaks — the lead exists but nobody owns the next move."

### For Win/Announcement posts:
```
[Reference the specific metric or milestone — not just "congratulations"]

[1 sentence on why that particular milestone matters or what it signals]
```
Example: "1,000 customers from content alone is the benchmark most agencies promise and almost none hit. What's the channel breakdown been — mostly LinkedIn or did other organic sources contribute?"

### For Question posts:
```
[Give a direct, specific answer — not a hedge]

[1-2 sentences of context that makes your answer credible]
```

---

## Step 3: Quality Check

Each comment must pass:

- [ ] Minimum 2 sentences — single-sentence comments look automated
- [ ] References something specific from the post (a line, a point, a number)
- [ ] Does NOT start with "Great post", "Love this", "So true", or "Couldn't agree more"
- [ ] Does NOT promote your service or include a CTA
- [ ] Does NOT ask a question just to seem engaged — only ask if genuinely curious
- [ ] Reads like it was written by a person who has a POV — not a neutral observer

---

## Step 4: Comment Cadence Plan

If the user wants a full warmup sequence for a target list, produce a 5-day plan:

```
Target: [Name] at [Company]
Goal: Warm up before connection request on Day 6

Day 1: Comment on [most recent post] — [comment text]
Day 2: Comment on [second most recent post] — [comment text]
Day 3: Skip (avoid looking like you're watching too closely)
Day 4: Comment on [another post or a shared mutual's post where target commented] — [comment text]
Day 5: Final comment — leave a genuine question that invites a reply
Day 6: Send connection request using the best-performing signal
```

---

## Output Format

For single comment:
```
Target: [Name]
Post topic: [3-5 word description]
Comment:
[comment text]

Fallback if post is too thin to personalize:
[alternative comment — more general but still specific to their topic]
```

For batch:
```
| Target | Post Topic | Comment | Type |
|--------|------------|---------|------|
| [name] | [topic] | [comment] | [Opinion/Story/etc.] |
```

---

## What Not to Do

- **"Great post!"** — gets hidden in the algorithm as low-quality engagement
- **Tagging people for no reason** — comes across as spam
- **Asking for a call in a comment** — immediately signals you're there to sell
- **Generic encouragement** — "Keep it up!" signals you didn't read the post
- **Being sycophantic about their company** — comments that read like vendor outreach get ignored
