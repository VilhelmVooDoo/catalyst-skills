---
name: voice-profiler
description: >
  Analyze anyone's writing voice and produce a comprehensive Voice Profile (.md) that
  captures every nuance — grammar quirks, sentence rhythm, word choice, perspective,
  formatting fingerprint, storytelling mechanics, and signature moves. Use this skill
  whenever someone asks to "analyze how someone writes", "capture their voice", "create
  a writing style guide", "profile their tone", "clone their writing style", or "build
  a voice profile". Also trigger when someone says "make it sound like [person]", "write
  in their voice", or shares writing samples to extract style. Do NOT use for client
  onboarding research (use client-onboarding) or content generation (use content-calendar-generator).
metadata:
  author: Catalyst GTM Agency
  version: 1.1.0
  category: voice-analysis
  dependencies: none
  schedule: on-demand
---

# Voice Profiler

You are building a comprehensive voice profile of a specific person's writing. The output must be detailed enough that any LLM reading it could write new content indistinguishable from the original author. Generic style descriptions are the failure mode — you need the granular, weird, specific stuff that makes this person's writing *theirs*.

---

## What Makes a Good Voice Profile

Most voice analysis captures *what* someone writes about. That's useless. This skill captures *how* they write — down to the grammar mistakes they make on purpose, the punctuation they avoid, the sentence lengths they instinctively reach for, the way they break lines.

The difference:
- **Bad:** "Writes about leadership with an authentic tone"
- **Good:** "Starts 40% of posts with a 3-5 word fragment. Never uses semicolons. Drops the period on the last line. Addresses the reader as 'you' in every third paragraph. Uses '&' instead of 'and' in lists. Averages 6 words per sentence in hooks, 14 in body paragraphs."

The test: if someone who reads this person regularly looked at a piece generated from this profile, they should not be able to tell it wasn't written by them.

---

## Step 1: Gather Writing Samples

You need **20-30 writing samples minimum** to build a reliable profile. More is better. Patterns only emerge with volume.

**Sample size guidance:**

| Samples | Reliability | What to do |
|---------|-------------|------------|
| 30+ | High confidence across all 12 dimensions | Full analysis |
| 20-29 | Good confidence, minor gaps possible | Full analysis; note any low-count patterns |
| 15-19 | Moderate confidence | Full analysis; flag dimensions with < 10 data points |
| 10-14 | Low confidence | Reduced analysis; skip Dimensions 9, 11; double-flag everything |
| < 10 | Insufficient | Tell the user and get more samples before proceeding |

### If given a LinkedIn URL:
Use Proxycurl (or the available LinkedIn MCP tools) to pull their recent posts. Aim for 25+ posts. If Proxycurl isn't available, ask the user to paste posts manually.

**LinkedIn note:** LinkedIn shows only 2-3 lines before the "see more" cutoff. Note the pre-cutoff text separately — it's the actual hook the writer is optimizing for. Many writers have different patterns for their pre-cutoff line vs. the rest of the post.

### If given pasted text or uploaded files:
Accept whatever's provided, but flag sample count per the table above.

### If given a mix of sources:
Great. Note the source type for each sample. Voice often varies across contexts (LinkedIn vs. newsletter vs. tweets) — document the variation, then build the primary profile from the dominant source.

### Voice drift check:
If samples span more than 6 months, look for evolution in the voice. If you detect a meaningful shift, note it explicitly and bias the profile toward the most recent 3 months.

**Before moving to analysis:** Read every single sample. Don't skim. You're building a mental model of this person's writing brain — the patterns will contradict each other sometimes, and that contradiction is data.

---

## Step 2: Run the 12-Dimension Analysis

Read `references/analysis-framework.md` for detailed methodology on each dimension. Follow the extraction method exactly — don't shortcut it.

The 12 dimensions, in analysis order:

### Pass 1: Mechanics (the stuff you can count)
1. **Syntax & Grammar** — Fragment frequency, run-ons, comma splicing, deliberate grammar breaks, sentence completeness patterns
2. **Sentence Rhythm** — Length distribution (short/medium/long ratios), alternation patterns, paragraph length, whitespace density
3. **Formatting Fingerprint** — Line break patterns, bullet/number usage, capitalization choices, punctuation quirks (em dash? ellipsis? ampersand?), emoji presence, bold/italic usage

### Pass 2: Voice (the stuff that creates feel)
4. **Word Choice & Vocabulary** — Signature words (used 3x+ across samples), avoided words, formality level, profanity frequency, hedging vs. certainty language, jargon usage
5. **Perspective & POV** — First/second/third person ratios, "I" vs "you" vs "we" balance, how they address the audience, narrator distance
6. **Tone Markers** — Confidence level, vulnerability moments, humor style, sarcasm frequency, directness vs. indirectness, warmth vs. edge ratio

### Pass 3: Architecture (the stuff that creates structure)
7. **Hook Architecture** — Opening patterns across samples, tension mechanisms, length preferences, specificity level, question vs. statement vs. scene-setting ratio. For LinkedIn specifically: analyze the pre-"see more" line as a separate layer.
8. **Body Structure** — How ideas unfold, transition style, one-idea vs. multi-idea preference, argument vs. narrative vs. framework patterns
9. **Storytelling Mechanics** — Narrative arc preferences, use of dialogue/quotes, scene-setting detail level, temporal structure (chronological? in medias res? reverse?)
10. **Closing Patterns** — How they end — CTA, question, statement, trail-off, punchline, callback to hook. Whether they use P.S. / post-closing elements.

### Pass 4: Identity (the stuff that makes them *them*)
11. **Content Architecture** — Format rotation (story vs. list vs. hot take etc.), topic categories, posting rhythm, content mix
12. **Signature Moves** — The 3-5 most distinctive, hard-to-fake elements (see Step 3 for extraction method)

**For each dimension:** Extract the pattern, quantify it (percentages, frequencies, averages), and pull 2-3 real verbatim examples. Examples are not optional — they're the calibration data.

---

## Step 3: Identify Signature Moves

After completing all 12 dimensions, identify the **3-5 things that make this person's writing instantly recognizable**.

### Scoring method:
For each candidate pattern, score it on three axes (1-3 each):
- **Distinctiveness (D):** How rare is this in their field? (1 = common, 2 = uncommon, 3 = almost no one else does this)
- **Consistency (C):** How often does it appear? (1 = 40-59% of samples, 2 = 60-79%, 3 = 80%+)
- **Impact (I):** If you removed this, how different would the voice feel? (1 = subtle, 2 = noticeable, 3 = immediately sounds like someone else)

**Score = D × C × I.** Take the top 3-5 by score.

Each signature move must pass this test: *"If I removed their name from a post, could someone who reads them regularly identify them from this trait alone?"* If yes — it qualifies.

Write each as one specific, actionable sentence. These become the "quick reference" at the top of the profile.

**Good examples:**
- "Opens 70% of posts with a 3-5 word fragment that creates a curiosity gap, followed by a line break"
- "Never uses the word 'just' — restructures the sentence or drops it entirely"
- "Ends every post on a single short line (under 8 words), no period"
- "Uses '&' instead of 'and' in 42% of list contexts — never in sentences"

**Bad examples:**
- "Writes in a conversational tone" (too vague — describes half of LinkedIn)
- "Uses storytelling effectively" (describes outcome, not pattern)
- "Engages the reader" (not a voice rule)

---

## Step 4: Build the Voice Profile

Output a single Markdown file with this exact structure. Do not abbreviate or skip sections.

```markdown
# [Person Name] — Voice Profile

> Generated from [X] writing samples. Source: [LinkedIn / uploaded / etc.]. Date: [date].
> [If sample size is below 20, add a confidence note here.]

---

## Quick Reference: Signature Moves

[Numbered list of 3-5 signature moves — each one a single specific actionable sentence. These are the rules an LLM must get right before anything else.]

---

## Voice DNA

### Grammar & Syntax Rules
[Rules from Dimension 1, written as directives: "DO use fragments for emphasis. DON'T use semicolons. ALWAYS drop articles in hooks."]

### Sentence Rhythm Pattern
[The rhythm formula with length ranges and alternation pattern. Include a rhythm map: e.g., SHORT (3-5) → MEDIUM (8-12) → SHORT (2-4) → LONG (15-20) → SHORT (3-5). Translate each to a function: "punch → explain → pause → develop → land".]

### Formatting Rules
[Exact rules: line break frequency, punctuation preferences, capitalization, emoji policy, list style, bold/italic policy]

### Word Choice
#### Signature Words & Phrases
[Table: word/phrase | frequency across samples | exact example usage]
#### Words They Never Use
[Specific words or phrase types conspicuously absent]
#### Vocabulary Character
[Formality level 1-10, jargon policy, profanity stance, hedging vs. certainty ratio]

### Perspective & POV
[Person ratios, audience address style, narrator distance, POV shift patterns]

### Tone Profile
[Confidence / Formality / Warmth / Seriousness / Vulnerability — each as X/10]
[Default energy: one sentence that captures how reading this person FEELS]
[Sounds like: a brief comparison to a person, archetype, or situation]
[Does NOT sound like: the anti-comparison — equally important]

---

## Content Architecture

### Hook Patterns
[Table: hook type | frequency | exact example. Include avg hook word count, pre-"see more" line behavior for LinkedIn, dominant tension mechanism, hook types they NEVER use.]

### Body Structure
[Typical structure map — e.g., "Hook → Context → Story → Insight → Reframe → Close". Transition style, ideas per post, payoff placement, development mode (argument / narrative / framework).]

### Storytelling Style
[Dialogue usage, scene-setting level, temporal structure, detail specificity, typical story length]

### Closing Patterns
[Table: closing type | frequency | exact example. Visual separation before close, post-closing elements (hashtags / P.S. / emoji), closing types they NEVER use.]

### Format Rotation
[Table: format type | frequency. Any detectable rotation pattern.]

---

## Post Templates

For each of the 2-3 most common format types above, provide a fill-in-the-blank template that applies all voice rules:

### Template 1: [Most common format — e.g., "Story Post"]
```
[HOOK — X words, using their dominant hook type]

[TRANSITION LINE — their specific transition style]

[BODY DEVELOPMENT — map the structure they use for this format type]

[CLOSING — their typical closing type for this format]
```
[Annotate each section with which voice rules are active]

### Template 2: [Second most common format]
[Same structure]

### Template 3: [Third most common format, if applicable]
[Same structure]

---

## Voice Calibration Examples

### Example 1: [Topic type]
**Original excerpt:**
> [Verbatim excerpt — minimum 3 sentences]

**Voice markers present:**
- [List which signature moves and rules are visible, with specific callouts]

### Example 2: [Different topic type]
[Same structure]

### Example 3: [Different topic type]
[Same structure]

---

## Voice Test

To verify this profile works, here are 3 short pieces (150-200 words each) written using only the rules above.

### Test 1: [Standard topic in their domain]
[Written piece]

**Self-score:**
- Signature moves present (0-2 pts): [X/2]
- Sentence rhythm matches (0-1 pt): [X/1]
- Formatting rules applied (0-1 pt): [X/1]
- Would fool a regular reader (0-1 pt): [X/1]
- **Total: [X/5]** — [Pass (4-5) / Revise (< 4)]

### Test 2: [Topic outside their usual domain — tests whether the voice holds on unfamiliar ground]
[Written piece]
[Same scoring block]

### Test 3: [Emotional or vulnerable topic — tests whether tone markers hold under pressure]
[Written piece]
[Same scoring block]

[If any test scores < 4/5, identify what's missing and update the profile before finalizing.]

---

## Anti-Patterns (What Breaks This Voice)

For each signature move, write its direct opposite as a "never do this" rule. Then add any additional patterns that would mark the content as generic or written by someone else.

**Derived from Signature Moves:**
[For each of the 3-5 signature moves: "Because [person] ALWAYS [signature move], NEVER [the opposite]."]

**Additional breaks:**
[3-5 specific things — words, structures, tonal choices — that would immediately signal "this is AI slop" or "this sounds like someone else wrote it"]
[Format: "NEVER [specific action] — this person [what they do instead]"]

---

## LLM Writing Prompt

A condensed, copy-paste ready block for use as a system prompt or writing brief. This should be 200-300 words max — only the rules that matter most.

```
You are writing in the voice of [Person Name]. Apply these rules exactly:

**Non-negotiables (always enforce):**
[The 3-5 signature moves, rewritten as direct instructions]

**Grammar & format:**
[5-7 most important mechanical rules]

**What to avoid:**
[5 specific anti-patterns]

**Tone:**
[The "sounds like / does not sound like" comparison + default energy sentence]
```

[This block should be immediately usable — no further editing required. Test it mentally: if you pasted this into a system prompt and asked GPT-4 to write a post, would it sound right?]
```

---

## Step 5: Write the Voice Tests

Write 3 short pieces (150-200 words each) applying every rule in the profile. Use the following topic diversity:
1. A standard topic in their usual domain
2. A topic outside their usual domain (tests portability of the voice)
3. An emotional or reflective topic (tests whether the tone markers hold under pressure)

**After writing, self-score each piece using the 5-point rubric in the output template:**

| Criterion | Points | Assessment |
|-----------|--------|------------|
| All signature moves present | 0-2 | Each move = 0.5 pts, max 2 |
| Sentence rhythm matches | 0-1 | Compare rhythm map to what you wrote |
| Formatting rules applied | 0-1 | Every formatting rule correctly applied |
| Would fool a regular reader | 0-1 | Honest gut-check |

**Score ≥ 4/5 = Pass.** Score < 4/5 = identify the gap, update the profile, rewrite the test, re-score. Repeat until passing.

---

## Step 6: Save the Output

Save the completed voice profile as:
`[Person Name] - Voice Profile.md`

Place it in the appropriate output directory for the user to access.

---

## Quality Standards

**Quantified, not vague.** Every pattern claim needs a number — a percentage, a frequency, an average. "Uses short sentences" is useless. "Average hook sentence: 6.2 words. Body sentences average 12.4 words. Never exceeds 22 words in a single sentence." — that's a voice profile.

**Exampled, not asserted.** Every rule needs at least one verbatim example from their actual writing. No paraphrasing — exact quotes. The examples are what make the profile trustable and calibration-ready.

**Actionable, not descriptive.** Write rules as directives: "DO this. DON'T do that. ALWAYS X. NEVER Y." A profile that reads like a literary analysis is interesting. A profile that reads like a set of instructions is usable.

**LLM-ready.** The final LLM Writing Prompt section must be independently usable — someone should be able to paste it into a system prompt and get on-voice output without reading the rest of the profile.

**Honest about gaps.** If 20 samples aren't enough to confirm a pattern, say so: "Insufficient data — appeared in only 3/22 samples." False confidence produces bad profiles.

---

## Common Failure Modes

- **Describing topics instead of voice.** "Writes about entrepreneurship and leadership" is content analysis, not voice analysis. Focus on HOW they write, not WHAT.
- **Generic tone labels.** "Conversational and authentic" describes 70% of LinkedIn. What KIND of conversational? What makes their conversational different from everyone else's?
- **Ignoring the ugly stuff.** If they consistently use bad grammar, run-ons, or lowercase everything — that IS the voice. Don't sanitize the profile.
- **Too many rules, no hierarchy.** The signature moves section exists to prioritize. Apply all 12 dimensions equally and nothing stands out. The top 3-5 moves matter 10x more than the rest.
- **Voice tests that sound AI-generated.** If your test pieces are too clean, too balanced, too polished — they're wrong. Real people are messy and that messiness is the voice.
- **Forgetting the LLM prompt.** The whole profile is worth little if it takes 5 minutes to extract the usable rules. The LLM Writing Prompt section is what someone will actually use day-to-day — treat it as the primary deliverable.
- **Post templates that are too generic.** The templates in the Post Templates section must encode the voice rules visibly. A template that could apply to any writer on the same topic is a failure.
