---
name: find
description: |
  Find and curate design references, inspiration, and competitive examples
  for a brief before design work starts. Turns a vague style request
  ("something like Linear but warmer") into a shortlist of concrete,
  attributed references grouped by the decision each one informs (layout,
  color, typography, motion, copy tone) — with an explicit note on what
  NOT to copy from each. Useful as a research step ahead of brainstorming,
  design-consultation, or any deck/prototype/design-system skill.
triggers:
  - "find references"
  - "find inspiration"
  - "find examples"
  - "find similar designs"
  - "mood board"
  - "competitive examples"
  - "design research"
od:
  mode: design-system
  scenario: research
  example_prompt: "Find design references for a fintech onboarding flow that should feel trustworthy but not corporate — I want examples for layout, color, and micro-copy tone."
---

# find

A research skill that turns a fuzzy style brief into a small, attributed
shortlist of design references the agent (or a human) can act on. It does
not produce a rendered artifact — it produces the input a design skill
needs before it starts.

## When this skill applies

The user is asking to *find* or *ground* a design direction before
building it: "find me some references for X", "what does good Y look
like", "show me examples like Z but warmer", "find competitors doing
this well". If the user already has references and just wants the
artifact built, skip straight to the matching design/deck/prototype
skill instead.

## Workflow

### 1. Extract the brief

Pull four things out of the request, asking a clarifying question only if
a piece is genuinely missing (don't ask more than one question):

- **Artifact type** — landing page, deck, mobile flow, poster, etc.
- **Audience / tone** — who it's for, and the tone words the user gave
  ("trustworthy but not corporate", "playful", "editorial").
- **Named anchors** — any brand, product, or style the user already
  referenced ("like Linear", "Swiss poster style").
- **Explicit exclusions** — anything the user ruled out ("not another SaaS
  gradient hero").

### 2. Search

Use whatever live lookup tools are available (web search / fetch) to pull
real, current examples. If no live lookup tool is available in this
context, say so explicitly and fall back to naming specific, real
products/sites/campaigns from established design knowledge — never invent
a plausible-sounding source. A reference with a fabricated URL or a
misattributed screenshot is worse than no reference.

Search across a few angles, not just one:

- Direct competitors or category peers for the artifact type.
- Adjacent categories with strong execution of the specific element the
  user cares about (e.g. a fintech brief pulling typography from an
  editorial site, not another fintech).
- The named anchors themselves, if any, plus one or two things commonly
  compared to them.

### 3. Curate, don't dump

Aim for 3–6 references, not a wall of links. For each one, capture:

- **Source** — name + URL (or "internal knowledge, no live lookup" if that
  was the fallback path).
- **Informs** — the single design decision this reference is for: layout,
  color, typography, motion, copy tone, or structure. One reference can
  inform more than one, but say which explicitly rather than leaving it
  vague.
- **What to take** — the specific, nameable thing to borrow ("the two-column
  proof-point grid", "the restrained two-color palette with one warm
  accent"), not "the vibe."
- **What to leave** — the thing about this reference that would fight the
  brief if copied wholesale (an exclusion, a mismatched tone, a pattern
  that doesn't fit the audience). This is required for every reference —
  it's what keeps the shortlist from becoming a copy target.

### 4. Hand off

Close with a short synthesis, not just the list: one or two sentences on
how the references combine into a single direction, and which downstream
skill this should feed (brainstorming, design-consultation, a specific
deck/prototype skill, or a `DESIGN.md` under `design-systems/`). If the
user's next step is building the artifact, name the skill and trigger
phrase to use next.

## Output shape

```
## References for <brief in one line>

1. **<Source name>** — <URL or "internal knowledge">
   Informs: <layout | color | typography | motion | copy tone | structure>
   Take: <specific element>
   Leave: <what not to copy>

...

## Direction
<1-2 sentence synthesis>

## Next step
<downstream skill + trigger phrase, or "ready to build" if none needed>
```

## Anti-patterns to avoid

- **Vibes instead of specifics.** "It has a modern, clean feel" is not a
  usable reference note. Name the actual layout grid, palette, or type
  pairing.
- **Fabricated sources.** Never invent a URL, a company, or a screenshot
  that doesn't exist. If you can't verify a source, label it as
  internal-knowledge-based and keep the claim general.
- **A shortlist with no "leave" notes.** Every reference has something
  that doesn't fit the brief — naming it is what makes the shortlist safe
  to hand to a downstream skill instead of copied verbatim.
- **Ten links and no synthesis.** The value of this skill is the curation
  and the "so what," not the search itself.

## Bundled resources

- `references/checklist.md` — the gates to check before handing the
  reference set off.
