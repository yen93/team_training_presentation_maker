# MAG Training Deck — Brand Spec

Extracted programmatically (via `python-pptx` + raw XML/zip parsing) from the two reference decks. No colors, fonts, or layout values below are invented — every entry traces to a specific shape in one of the two source files. Full raw dumps are in `output/recon_raw.md` and `output/recon_detail.md` if you want to audit a specific number.

Source decks:
- Deck 1 — `Team Training_ AI Use Cases & Prompt Engineering.pptx` (32 slides) — the richer pattern library; used as the build template.
- Deck 2 — `Team Training_ Email Handling.pptx` (7 slides) — confirms the same palette/fonts are used consistently outside deck 1.

## 1. Canvas

| Property | Value |
|---|---|
| Aspect ratio | 16:9 widescreen |
| Slide size | 13.33in × 7.5in (12,192,000 × 6,858,000 EMU) |
| Background | Full-bleed picture fill set on the **slide master** (a dark textured background image) — every slide inherits it automatically; no per-slide background color is set. Do not add a flat background fill on new slides — let the inherited master picture show through. |

## 2. Color palette

Real brand colors, recovered by scanning actual `srgbClr` shape fills across both decks (the theme XML's declared color scheme is unused generic Office defaults — ignore it).

| Name | Hex | Usage observed |
|---|---|---|
| Primary accent (teal/cyan) | `#00AFDB` | Eyebrows/kickers, icon-badge borders, key numerals, accent bars, links |
| Dark card | `#13343D` | Primary card/band fill (dark teal-navy), icon-badge fill |
| Dark card (alt) | `#1A1A1A` | Alternating card/band fill (near-black), used every other row for visual rhythm |
| Card border | `#2E2E2E` | 0.75pt stroke on all rounded cards/bands |
| Secondary text | `#A1A1A1` | Body/description copy, footer text, page numbers |
| Deep teal accent | `#0A6F8C` | Numbered step-badge fill (step flow only) |
| Pale blue tint | `#D6E4EF` | Light accents, deck 1 only (sparing use) |
| Light gray | `#F5F5F5` | Deck 2 only |
| White | `#FFFFFF` | Titles, headings, primary text (on dark background) |
| Black | `#000000` | Rare, outlines/fills |

**Rule for the new deck:** every fill/font color used must come from this table. Primary accent `#00AFDB` = the one color allowed to "pop" (eyebrows, numerals, icons, key phrase highlights); everything else is white/gray text on dark cards.

## 3. Typography

| Role | Font | Sizes observed | Notes |
|---|---|---|---|
| Titles / big headline text | **Bebas Neue** | 50–111pt (title slide), 64–74pt (section dividers) | Always bold, always white, all-caps in practice |
| Slide headers / labels / card headings | **Montserrat** (bold) | 26–30pt (slide title), 12–16pt (card headings, eyebrows) | Bold weight used for anything that needs to stand out; eyebrow kickers use `#00AFDB` |
| Presenter name | **Montserrat SemiBold** | 15pt | Title slide only |
| Body / descriptive copy | **Urbanist** | 9–19pt (10–13pt typical for card body text) | Regular weight, `#A1A1A1` color |
| Code / prompt examples | **Courier New** | 9–10pt | Rare, only for literal prompt-text examples |

Fallback stack for Google Slides import (these are Google Fonts, so they should resolve natively — see `HANDOFF.md` for import risk notes): Bebas Neue → Montserrat → Urbanist → Courier New (monospace fallback).

## 4. Recurring shared components

These show up on nearly every content slide and should be reused as-is:

**Header block** (every content slide except title/section-divider):
- Eyebrow/kicker: Montserrat Bold 12pt, color `#00AFDB`, at `L=0.7in T=0.55in W=11in H=0.3in`
- Title: Montserrat Bold 30pt, color `#FFFFFF`, at `L=0.7in T=0.87in W=12in H=0.8in`

**Footer** (every content slide):
- Left label: Montserrat Bold 8pt, color `#A1A1A1`, at `L=7.83in T=7.0in W=4.3in H=0.32in`
- Page number: Urbanist 9pt, color `#A1A1A1`, at `L=12.48in T=7.0in W=0.35in H=0.32in`

**Icon badge** (used inside cards, checklists, step flows):
- Outer circle: ellipse, ~0.46–0.66in diameter, fill `#13343D` (or `#0A6F8C` for step-flow numerals), border `#00AFDB` 1pt
- Inner icon: small picture, roughly half the badge diameter, centered

## 5. Layout pattern library

Six recurring named patterns, each backed by a specific representative slide. Exact EMU/inch coordinates below are ready to reuse as constants in the Phase 2 build script.

### A. Title slide
*Representative: Deck 1, Slide 1*

- Full-bleed square illustration, `L=1.11in T=0.48in W=5.51in H=5.54in`
- Small logo image, top-left, `L=0.24in T=0.18in W=2.28in H=0.3in`
- Teal accent bar (`#00AFDB` solid rectangle) behind/near title, `L=6.11in T=3.69in W=6.34in H=0.84in`
- Session label (Montserrat Bold 20pt, white), `L=5.82in T=2.61in W=6.95in H=0.59in`
- Title (Bebas Neue Bold 50pt, white), `L=4.91in T=3.16in W=7.85in H=1.18in`
- Presenter name (Montserrat SemiBold 15pt, white), `L=7.77in T=4.82in W=3.0in H=0.25in`
- Date (Montserrat 15pt, white), `L=7.77in T=5.08in W=3.0in H=0.25in`

### B. Section divider
*Representative: Deck 1, Slide 12 ("PART 02 / THE MODELS")*

- Eyebrow "PART 0X" (Montserrat Bold 16pt, `#00AFDB`), `L=0.9in T=2.5in W=6.0in H=0.5in`
- Big title (Bebas Neue Bold 64pt, white), `L=0.85in T=2.9in W=3.55in H=1.6in`
- Description (Urbanist 15pt, `#A1A1A1`), `L=0.9in T=4.35in W=4.11in H=0.8in`
- Full-height square illustration on the right, `L=5.79in T=0.39in W=6.1in H=6.1in`
- Text occupies the left ~45%, illustration the right ~48%, vertically centered as a block.

### C. Three-tile / card grid
*Representative: Deck 1, Slide 2 (Agenda — 6 cards in a 2×3 grid; same recipe scales to 3 cards in one row)*

- Header block (see §4) at top.
- Card: rounded rectangle, `W≈5.9in H≈0.86in` (scale width for 3-across in one row: `W≈3.85in` with ~0.2in gutters), corner radius = `adjustments[0] ≈ 0.093`, fill alternates `#13343D` / `#1A1A1A`, border `#2E2E2E` 0.75pt
- Icon badge (§4) inset top-left of card
- Card heading: Montserrat Bold 13pt white, right of badge
- Card description: Urbanist 10.5pt `#A1A1A1`, below heading
- Footer (§4) at bottom.

### D. Split text/visual
*Composite, adapted from the section-divider composition (B) + the icon-list convention (Slide 3) — the source decks don't have a standalone in-module split slide, so this pattern reuses the exact same left-text/right-visual geometry as pattern B, but with a header block (§4) instead of a PART eyebrow, and a bulleted icon-list (§4 icon badges + Montserrat heading/Urbanist description pairs, stacked vertically) in the left column instead of a single paragraph.*

- Header block (§4) at top.
- Left column (~45% width): stacked icon-list rows — icon badge + Montserrat Bold 13–15pt line + Urbanist 11pt `#A1A1A1` sub-line, repeating (pattern lifted directly from Slide 3's checklist rows).
- Right column (~48% width): either a full-height illustration (matching pattern B's image treatment) or, if no illustration is available, a single large rounded card (`adjustments[0] ≈ 0.059`, fill `#13343D`, border `#2E2E2E`) matching the quote-card treatment in pattern F.
- Footer (§4) at bottom.

### E. Step flow
*Representative: Deck 1, Slide 14 ("The 3-Question Decision Flow")*

- Header block (§4) at top.
- Vertically stacked rounded bands, one per step: `W=11.9in H=1.32in`, corner radius `adjustments[0] ≈ 0.061`, fill alternates `#13343D` / `#1A1A1A`, border `#2E2E2E` 0.75pt, ~0.13in vertical gap between bands.
- Each band: large numeral badge (ellipse `0.66in` dia., fill `#0A6F8C`, border `#00AFDB` 1pt, numeral Montserrat Bold 26pt white centered) at the left edge; small icon badge (ellipse `0.5in` dia., fill `#13343D`, border `#00AFDB`) just right of the numeral; step heading Montserrat Bold 15pt white; step detail Urbanist 12pt `#A1A1A1` below the heading.
- Footer (§4) at bottom.

### F. Quote / callout
*Representative: Deck 1, Slide 3 (embedded quote card)*

- Single rounded card: `W=7.4in H=1.35in`, corner radius `adjustments[0] ≈ 0.059`, fill `#13343D`, border `#2E2E2E` 0.75pt
- Icon picture badge, `0.62in` square, inset left
- Quote text: Montserrat Bold 17pt white, right of icon, quotation marks included in the copy itself (no separate glyph shape)

## 6. Assets exported

62 embedded media files exported to `output/assets/` (47 from Deck 1, 15 from Deck 2), prefixed by source deck. These are photographic/illustration assets already used in the reference decks — available to reuse for MAG slides where a matching illustration exists (e.g. platform icons, workflow illustrations). No separate "MAG logo" file was identified among them; the small top-left image on the title slide (`L=0.24in T=0.18in W=2.28in H=0.3in`) is presumed to be the presenter/company wordmark — flagging for confirmation rather than guessing.

**Open question:** please confirm the small top-left image on Slide 1 of Deck 1 is in fact the MAG logo/wordmark (vs. a generic decorative element) before I reuse it as the MAG branding mark on the new title slide.

## 7. Layout/master inventory

| Deck | Slides | Masters | Layouts |
|---|---|---|---|
| Deck 1 | 32 | 1 | `DEFAULT`, `DEFAULT_1` (custom; content is manually positioned autoshapes, not native placeholders) |
| Deck 2 | 7 | 2 | Standard set (`BLANK`, `TITLE`, `OBJECT`, `SECTION_HEADER`, etc.) present but unused — every slide actually uses `BLANK` with manual text boxes |

**Build decision:** duplicate **Deck 1** as the template for the new file — single clean master, and its 32 slides cover all 6 named layout patterns above with real precedent. Deck 2's two merged masters would carry inconsistent/unused styling into the new file for no benefit, since its slides are manual boxes too.
