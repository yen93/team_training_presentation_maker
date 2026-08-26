# MAG AI \& Automation Training Deck — Build Prompt (Claude Code)

## Mission

Build a **60-minute interactive training deck** on AI \& Automation for the team at **My Adventure Group (MAG)**, delivered as a `.pptx` that imports cleanly into Google Slides, plus a written slide-by-slide spec with speaker notes.

Branding, colours, fonts and layout patterns must be **extracted from the reference decks — not invented.**

\---

## Inputs (local paths, Windows)

Reference decks — read these first:

```
"C:\\Users\\Cloverly\\claude\_code\\team\_training\\Team Training\_ AI Use Cases \& Prompt Engineering.pptx"
"C:\\Users\\Cloverly\\claude\_code\\team\_training\\Team Training\_ Email Handling.pptx"
```

Working directory: `C:\\Users\\Cloverly\\claude\_code\\team\_training\\`
Output directory: `C:\\Users\\Cloverly\\claude\_code\\team\_training\\output\\` (create if missing)

> Paths contain spaces — always quote them in shell commands. Prefer Python (`python-pptx`) over shell parsing for anything inside the files.

\---

## Audience \& framing

* **Audience:** non-technical office staff — operations, trip leads, customer service, marketing, logistics.
* **Ecosystem:** Google Workspace (already in daily use). Gemini in Workspace, Gems, `@` mentions, smart chips.
* **Tone:** jargon-free, encouraging, adventure-flavoured. Every feature framed as *"here's the admin time you get back."*
* **Constraint:** assume zero prior AI experience. No API talk, no code on slides.

\---

## Phase 0 — Recon (do this before writing any content)

1. Install/verify `python-pptx`.
2. For **each** reference deck, programmatically extract and report:

   * Theme colours (`slide\_master`, theme XML) — hex values for primary, secondary, accents, background.
   * Font families and sizes for title / heading / body / caption.
   * Slide dimensions and aspect ratio.
   * The full list of slide layouts actually used, with placeholder positions.
   * Recurring layout patterns (title slide, section divider, 3-tile grid, split text/visual, step flow, quote/callout).
   * Any logos or repeated image assets — export them to `output/assets/`.
3. Write findings to `output/BRAND\_SPEC.md` as a table.
4. **Stop and show me `BRAND\_SPEC.md` before proceeding.** If colours or fonts are ambiguous, ask rather than guess.

\---

## Phase 1 — Slide spec

Write `output/SLIDE\_SPEC.md`. For **every** slide provide:

|Field|Requirement|
|-|-|
|Slide number \& title|—|
|Layout|Named pattern from the reference decks (e.g. "3-tile grid", "split 60/40 visual-left")|
|Visual cues|Graphic/illustration description, icon set, colour assignments from `BRAND\_SPEC.md`|
|On-screen copy|Max 40–50 words. Bulleted. No paragraphs.|
|Speaker notes|2–3 sentences of natural spoken script, plus timing marker|

### Deck structure (13 slides, 60 min)

**Module 1 — Welcome \& Quick Win (10 min)**

1. **Title slide** — training title, MAG branding, adventure hook: *"Save time on admin so you can focus on the adventure."*
2. **The Why \& Mindset** — manual admin → AI-assisted workflows.
3. **Google Workspace AI Overview** — the toolbox they already have.

**Module 2 — Smart Querying with `@` Extensions (15 min)**
4. **Master the `@` mentions** — querying `@Google Docs`, `@Drive`, `@Gmail`, `@Sheets` in plain English.
5. **MAG use case** — pulling trip details, safety notes, client history out of messy Drive folders.

**Module 3 — Custom Gems for MAG Workflows (15 min)**
6. **What is a Gem?** — custom AI assistants, explained simply.
7. **MAG Gem showcase** — Itinerary Generator, FAQ \& Customer Service Assistant, Safety \& Prep Checklist Builder.
8. **Build a Gem in 2 minutes** — numbered visual workflow.

**Module 4 — Workspace Studio \& Simple Automations (10 min)**
9. **Native automations \& smart chips** — dropdowns, building blocks, Workspace tricks.
10. **Lead \& booking automation concept** — flow diagram: enquiry → confirmation → prep email.

**Module 5 — Hands-On \& Q\&A (10 min)**
11. **Challenge 1** — 3-minute `@` extension prompt challenge on sample trip docs.
12. **Challenge 2** — group exercise: write instructions for a MAG team Gem.
13. **Next steps, resources \& Q\&A** — cheat sheet, feedback form, adventure-themed sign-off.

Include per-slide timing so the modules sum to 60 minutes.

**Stop and show me `SLIDE\_SPEC.md` before building.**

\---

## Phase 2 — Build

1. **Duplicate a reference deck as the template**, then strip its content slides — do **not** build from a blank `Presentation()`. This is the reliable way to inherit theme, masters, fonts and logos.
2. Populate slides using the existing layouts. Substitute text and images only; do not restyle placeholders.
3. Write speaker notes into each slide's notes placeholder — not just into the markdown.
4. Save to `output/MAG\_AI\_Automation\_Training.pptx`.

### Visual rules

* Flat/modern vector style consistent with the reference decks — clean figures, icon tiles, structured cards, process flows.
* No generic stock photography.
* Consistent corner radii, icon weight, and font pairing across all slides.
* High contrast — must read on a projector *and* on a shared screen.
* Where a custom illustration is needed but unavailable, insert a correctly-sized placeholder shape with a caption describing the intended graphic, and list it in the handoff notes.

\---

## Phase 3 — QA \& handoff

Run and report a checklist:

* \[ ] Every slide has notes populated.
* \[ ] No slide exceeds 50 words of on-screen copy.
* \[ ] All colours trace back to `BRAND\_SPEC.md`.
* \[ ] No text overflows its placeholder (check shape bounds vs. estimated text height).
* \[ ] Deck opens without repair warnings.
* \[ ] Timings total 60 minutes.

Then write `output/HANDOFF.md` covering: Google Slides import steps, any placeholder graphics still to be swapped, and known fidelity risks on import (fonts, gradients, custom shapes).

\---

## Guardrails

* Do not invent brand colours, fonts, or logos — derive them or ask.
* Do not add slides beyond the 13 specified without asking.
* Do not modify the source reference decks. Copy them first.
* Pause at the end of Phase 0 and Phase 1 for review; run Phases 2–3 straight through.
* If `python-pptx` can't do something cleanly, say so and propose an alternative rather than producing a broken file.

## Definition of done

`output/` contains `BRAND\_SPEC.md`, `SLIDE\_SPEC.md`, `MAG\_AI\_Automation\_Training.pptx`, `HANDOFF.md`, and `assets/` — and the QA checklist passes.

