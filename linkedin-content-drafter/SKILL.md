---
name: linkedin-content-drafter
description: >
  Drafts full LinkedIn posts in the contributor's voice — hook, body, CTA — ready to post.
  Use this skill whenever someone asks to "draft a LinkedIn post", "write a post about [topic]",
  "help me post today", "write this week's content", or "I need something to post". Also trigger
  for daily posting workflows and quick-turn single posts. For full weekly batches with humanizer
  and rubric scoring, use linkedin-post-writer instead. This skill is optimized for speed and
  single-post drafts when the user already has a topic or story in mind.
metadata:
  author: Catalyst GTM Agency
  version: 1.0.0
  category: linkedin-lead-gen
  dependencies: none
  schedule: on-demand (daily posting workflow)
---

# LinkedIn Content Drafter

Drafts a single LinkedIn post in the contributor's voice from a topic, story, or rough idea. Optimized for speed. The output should be ready to copy-paste into LinkedIn — not a draft to be significantly rewritten.

---

## Inputs Needed

Ask in one AskUserQuestion call (or infer if the user has already provided context):

1. **Topic or idea** — what's the post about? (Can be rough: "I want to post about a client win", "I have a take on AI in sales", "something happened on a call yesterday")
2. **Voice profile** — do you have a voice profile for this person, or should I infer from examples?
3. **Format preference** — story, hot take, framework, list, or let Claude pick based on the topic?
4. **ICP** — who should this resonate with? (defaults to whatever's in the voice profile)
5. **Any specific detail to anchor on** — a number, a name, a moment, a quote from the conversation

If the user provides a story or idea, don't ask — just draft.

---

## Step 1: Pick the Format

Match the idea to the right format:

| If the input is... | Use this format |
|--------------------|----------------|
| Something that happened (a call, a client moment, an observation) | Story |
| A strong opinion or contrarian take | Hot Take |
| A process, system, or set of steps | Framework |
| A quick observation with a punchline | Insight |
| Something uncomfortable or honest to admit | Confession |
| A list of things the ICP would bookmark | List |

If the user specified a format, use that.

---

## Step 2: Write the Hook

The hook is everything. Write 3 hook options before picking one.

Hook checklist (each hook must pass before writing the body):
- [ ] Would you stop scrolling for this? (honest gut check)
- [ ] Is there a specific detail — a number, a name, a scene, a confession?
- [ ] Does it create a gap that only the post can close?
- [ ] Could this have been written by anyone, or does it sound like this person?
- [ ] Does NOT start with "I" (opens on the writer, not the reader)
- [ ] Does NOT use em dashes
- [ ] Under 60 characters if possible (shorter hooks get more stops)

Pick the strongest hook. If none pass all criteria, write a fourth.

---

## Step 3: Write the Body

Follow the format rules:

**Story:**
```
Hook (1-2 lines)

[Setup — 2-3 lines of scene or context. One specific detail.]

[Turning point — what changed, what was revealed, what happened next]

[The insight — what it means. One clear, direct statement.]

[Optional: what you did / what they should do]
```

**Hot Take:**
```
Hook (1-2 lines)

[The take, stated directly — no hedging]

[Why most people get this wrong — the mainstream mistake]

[What's actually true — your reframe]

[Closing line — a sharp, short statement that lands the point]
```

**Framework:**
```
Hook (1-2 lines)

[Context — why this matters or why you built this]

[Step 1: [Name]]
[1-2 lines]

[Step 2: [Name]]
[1-2 lines]

[Step 3: [Name]]
[1-2 lines]

[Closing — what this unlocks or what happens when you do all three]
```

**Body rules (all formats):**
- Paragraphs: 1-3 lines max
- Total length: 150-250 words
- No bullet lists in story or hot take formats
- No jargon unless it's in the contributor's vocabulary
- No em dashes
- Short sentences after complex ones — rhythm matters

---

## Step 4: Write the Close

The close either ends the thought cleanly or adds a layer. Pick one:

- **Sharp landing** — a single short sentence that reframes the whole post (most powerful)
- **Callback** — references a word or image from the hook
- **Implication** — states what this means for the reader's world
- **Honest admission** — something vulnerable that creates connection

**Never use:**
- "What do you think?" — weak, cliché
- "Drop a comment below" — signals low confidence
- "Like and share if this resonated" — desperate
- A question that's really just begging for engagement

---

## Step 5: Voice Check

Before outputting, verify:
- [ ] No em dashes
- [ ] No "delve", "crucial", "landscape", "game-changer", "at the end of the day", "in today's world"
- [ ] No "As a [title]..." opener
- [ ] No sentences starting with "I" in the first 2 lines
- [ ] The hook is the strongest line in the post
- [ ] It sounds like one specific person wrote this — not a content agency

---

## Output Format

```
---
**Format:** [Story / Hot Take / Framework / etc.]

[POST — ready to copy and paste]

---
**Hook alternatives if you want to test:**
1. [Alt hook 1]
2. [Alt hook 2]

**Note:** [One sentence flagging anything to double-check — accuracy, sensitivity, or if a specific detail needs verification]
```
