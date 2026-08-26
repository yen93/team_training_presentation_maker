# Handoff — MAG AI & Automation Training Deck

## QA checklist results

| Check | Result |
|---|---|
| Every slide has notes populated | **PASS** — all 13 slides |
| No slide exceeds 50 words of on-screen copy | **PASS** — max 35 words (slides 3, 4, 9), min 0 (title slide, which is headline/tagline only, not bulleted copy) |
| All colours trace back to `BRAND_SPEC.md` | **PASS** — every fill/line/font color on every slide is one of the 10 palette hex values |
| No text overflows its placeholder | **PASS** — checked via a wrapped-line-count estimate (font-aware character width per typeface) against each text box's height, plus an out-of-slide-bounds check (0 shapes exceed slide edges) |
| Deck opens without repair warnings | **PASS (proxy)** — file re-opens cleanly via `python-pptx` and the zip package validates (`[Content_Types].xml`, `ppt/presentation.xml` present, no corrupt zip entries). This can't fully substitute for launching real PowerPoint — see risks below |
| Timings total 60 minutes | **PASS** — 13 sequential `[Timing: MM:SS-MM:SS]` markers in the speaker notes run 0:00→60:00 with no gaps or overlaps |

## Google Slides import steps

1. Open [slides.google.com](https://slides.google.com), **File → Import slides**, or in Drive: right-click `MAG_AI_Automation_Training.pptx` → **Open with Google Slides**.
2. Google Slides auto-converts on open — no separate "convert" step needed. Save a copy first if you want to keep the original `.pptx` untouched (**File → Make a copy**).
3. Check the two flagged placeholder slides (1 and 5, below) render as dashed boxes with captions — this is expected until real artwork is dropped in.
4. Spot-check slide 1 and slide 12 (the two slides with full-bleed reference-deck imagery) since large embedded pictures are the most common place Slides re-flows layout slightly differently from PowerPoint's renderer.

## Placeholder graphics still to swap

Two slides have a dashed-border placeholder box in place of custom artwork (no matching asset existed in either reference deck — see `BRAND_SPEC.md` §6):

1. **Slide 1 (Title)** — hero illustration, `L=1.11in T=0.48in W=5.51in H=5.54in`. Caption: *"Adventure/team illustration — flat-vector trail, tent, or gear scene in the deck's teal/navy palette."*
2. **Slide 5 (MAG use case)** — right-column visual, roughly `L=6.7in T=2.05in W=5.2in H=4.65in`. Caption: *"Before/after mock: a cluttered folder of trip PDFs transforming into a single highlighted answer card (flat vector, teal/navy palette)."*

Every other icon in the deck (documents, envelopes, gem/diamond, chat bubble, chips, checklists, calendars, etc.) is a constructed flat-vector shape built directly in the file — no external assets needed, nothing further to swap there.

## Known fidelity risks on import

- **Fonts** — Bebas Neue, Montserrat, and Urbanist are Google Fonts, so Google Slides should resolve them automatically without a manual font install. Courier New isn't used in this deck (that was a reference-deck-only usage for code snippets, not carried into the MAG content), so no monospace risk. If a font ever fails to resolve, Slides silently substitutes a default sans — check title slide and section-style headers first, since Bebas Neue's condensed look is the most visually distinct.
- **Custom shape adjustments (corner radius)** — the rounded-rectangle corner radii (`shape.adjustments[0]`) are standard OOXML `roundRect` presets and should carry over faithfully; PowerPoint and Slides both support this natively.
- **No gradients used** — every fill in this deck is a flat solid color from the palette, so there's no gradient-rendering risk on import.
- **Master background picture fill** — the dark background is inherited from the slide master's picture fill (from the duplicated template), not redrawn per-slide. Google Slides generally preserves master-level picture backgrounds on import, but it's worth a first-slide visual check after import in case it needs to be reapplied as a Slides theme background.
- **Speaker notes** — carry over via standard `notesSlide` XML, supported by both PowerPoint and Slides.
- **Embedded picture on slide 1** (the reused MAG logo) is a raster PNG placed at fixed size — no vector/rasterization risk.

## Files delivered

- `output/BRAND_SPEC.md` — extracted palette, fonts, dimensions, and the 6-pattern layout library, all traced to source shapes in the reference decks.
- `output/SLIDE_SPEC.md` — full 13-slide content/layout/timing spec.
- `output/MAG_AI_Automation_Training.pptx` — the built deck.
- `output/HANDOFF.md` — this file.
- `output/assets/` — 62 media files exported from the two reference decks (available for future reuse; not all are used in this deck).
