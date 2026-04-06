# Notion Page Template Reference

This documents the exact structure for lead magnet pages in the Catalyst Playbooks database, based on the gold-standard example "3 Docs That Write Your Newsletter in 30 Minutes."

---

## Database Details

- **Database name:** Playbooks
- **Database ID:** `1f871f4be48180648bcdc0c3cfd926db`
- **Data source:** `collection://1f871f4b-e481-8076-b9ea-000b88918183`
- **Parent:** Catalyst Home

## Properties to Set

| Property | Type | Value |
|----------|------|-------|
| Name | title | The lead magnet title |
| Description | text | Bold subtitle (transformation promise) |
| Asset Type | select | "Gated Asset / Playbook" |
| Status | status | "Drafting" → "Review" → "Published" |
| Gated? | checkbox | true (always) |
| LI Post | text | The full LinkedIn distribution post |
| Landing Page URL | url | Set after publishing if a landing page is created |

## Parent Page Content Structure

The parent page follows this exact sequence. Each section is separated by a horizontal divider.

### Section 1: Hero Block
```markdown
**[Bold subtitle — one line that sells the transformation, not describes the content]**

**TLDR:**
- [Concrete takeaway 1 — an actual insight, not a promise]
- [Concrete takeaway 2]
- [Concrete takeaway 3]
- [Concrete takeaway 4]
```

The TLDR bullets should contain real value. Someone reading only the TLDR should learn something. Bad: "Learn how to improve your process." Good: "The 3-doc system eliminates the 'blank page' problem for newsletters."

---

### Section 2: The Playbook
```markdown
# The playbook
*Based on [source / methodology / experience — adds credibility]*

## Phase 1: [Phase name — outcome-oriented]
[1-2 sentences introducing what this phase accomplishes]

→ [Linked sub-page: Step 1 title]
→ [Linked sub-page: Step 2 title]

## Phase 2: [Phase name]
[1-2 sentences]

→ [Linked sub-page: Step 3 title]
→ [Linked sub-page: Step 4 title]

## Phase 3: [Phase name]
[1-2 sentences]

→ [Linked sub-page: Step 5 title]
```

Group steps into 2-3 phases. Each phase should represent a logical stage (Setup → Build → Execute, or similar). Sub-pages are created as child pages and linked inline.

---

### Section 3: Problem Statement
```markdown
## The problem
[2-3 sentences. Name the specific pain. Be visceral — the reader should feel recognized. Don't describe the problem abstractly; describe how it shows up in their day.]
```

Example: "You sit down to write your newsletter and stare at a blank page for 20 minutes. Then you check Slack. Then you draft something, hate it, delete it, and push it to next week. Again."

---

### Section 4: Who This Is For
```markdown
## Who this is for
[1 sentence. Specific. Name the role AND the situation, not just the title.]
```

Example: "B2B founders who know they should be sending a newsletter but keep pushing it because writing feels like pulling teeth."

---

### Section 5: CTA Callout Block
```markdown
> 🔥 **Want help implementing this?**
>
> **Will — Founder @ Catalyst**
> We help B2B founders and marketing leaders build content systems that generate pipeline. Not impressions. Pipeline.
>
> [Book a strategy call →](https://cal.com/catalyst)
```

This CTA block appears at the bottom of every lead magnet. It uses a callout/quote block for visual distinction.

---

## Step Sub-Page Structure

Each step is a child page of the parent.

### Page Title Format
`[emoji] [N]. [Outcome-oriented step title]`

Examples:
- `📝 1. Create your "Tone of Voice" source of truth`
- `⚡ 2. Build your content bank in 10 minutes`
- `🔄 3. Set up the weekly automation`

### Content Format
```markdown
[1-2 sentences of context. Why does this step exist? What does it unlock?]

### What to do
[The specific action. Be concrete enough that someone could do this in one sitting. If there's a template, include it. If there's a tool to use, name it. If there's a specific sequence, number the sub-steps.]

### Why it matters
[The reasoning. Connect this step to the overall outcome. 2-3 sentences max. This is where you explain the "so what" — why this specific approach works better than the obvious alternative.]

### Pro tip
[The insider edge. Something they wouldn't find in a generic guide. A shortcut, a non-obvious insight, a common mistake to avoid, or a way to get 80% of the result with 20% of the effort. This section is what makes the lead magnet worth gating.]
```

### Writing Guidelines for Steps

- **One action per step.** If you're describing two different things to do, make them two steps.
- **Specificity wins.** "Open a Google Doc and title it '[Your Name] - Tone of Voice'" beats "Create a document for your brand voice."
- **Include templates when possible.** A fill-in-the-blank template is worth more than a paragraph of explanation.
- **Pro tips should be genuinely surprising.** If the pro tip is obvious advice, cut it and find something better.
- **Keep it under 300 words per step page.** Anything longer and the reader loses momentum.

---

## Notion Markdown Notes

When creating pages via the Notion MCP tools, use their enhanced Markdown format. Key things to remember:

- Bold text: `**text**`
- Italic: `*text*`
- Callout blocks: Use `>` quote syntax
- Dividers: `---`
- Links: `[text](url)`
- Child pages are created separately and linked from the parent
- Emoji in page titles: Place before the text

For the complete Markdown spec, fetch the MCP resource at `notion://docs/enhanced-markdown-spec` before creating pages.
