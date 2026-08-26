# MAG AI & Automation Training — Slide Spec

13 slides, 60 minutes, 5 modules. Layout pattern names, colors, and fonts all reference `BRAND_SPEC.md` §5 (pattern library) and §2–3 (palette/type). No new colors, fonts, or slides beyond the 13 specified.

## Timing summary

| Module | Slides | Minutes |
|---|---|---|
| 1. Welcome & Quick Win | 1–3 | 10 |
| 2. Smart Querying with `@` Extensions | 4–5 | 15 |
| 3. Custom Gems for MAG Workflows | 6–8 | 15 |
| 4. Workspace Studio & Simple Automations | 9–10 | 10 |
| 5. Hands-On & Q&A | 11–13 | 10 |
| **Total** | | **60** |

## Visual asset note

Two slides call for a bespoke illustration with no matching asset in `output/assets/` (those 62 files are reference-deck AI/platform imagery, not MAG/adventure content) — they get a correctly-sized placeholder shape + caption per the brief's guardrail, logged again in `HANDOFF.md`. Every other icon on this deck (document, envelope, chat-bubble, gem/diamond, checklist, chip, calendar, etc.) is simple enough to construct directly as a flat vector shape using the existing icon-badge recipe (`BRAND_SPEC.md` §4), so no placeholder is needed for those.

---

### 1. Title slide

**Layout:** A — Title slide

**Visual cues:** MAG logo (reused from Deck 1 Slide 1, confirmed) top-left. Full-bleed hero illustration slot, `L=1.11in T=0.48in W=5.51in H=5.54in` — **placeholder graphic needed**: caption "Adventure/team illustration — e.g. a flat-vector trail, tent, or gear scene in the deck's teal/navy palette." Teal (`#00AFDB`) accent bar behind title. Title in Bebas Neue white; session label in Montserrat Bold white.

**On-screen copy:**
- AI & Automation at MAG
- Save time on admin so you can focus on the adventure.
- [Presenter] · [Date]

**Speaker notes:** "Welcome everyone — over the next hour we're turning the AI tools already sitting in your Google Workspace into real time savers for trip planning, client emails, and safety prep. No coding, no jargon, just practical wins you can use today." *[Timing: 0:00–1:00]*

---

### 2. The Why & Mindset

**Layout:** D — Split text/visual

**Visual cues:** Header eyebrow "LESS ADMIN, MORE ADVENTURE" / title "THE WHY & MINDSET". Left column: 3-row icon-list (clock, inbox, repeat icons — simple vector, teal badges). Right column: single large card (fill `#13343D`, `adjustments[0]≈0.059`) containing a constructed "before → after" mini-diagram (grey clock icon → teal checkmark icon, connected by an arrow) — buildable with basic shapes, no placeholder needed.

**On-screen copy:**
- Manual admin eats hours — re-typing trip details, hunting old emails, drafting the same replies
- AI-assisted workflows — ask in plain English, get a first draft in seconds
- Same great service, just less repetitive typing

**Speaker notes:** "Right now a lot of our day gets swallowed by admin — re-typing the same trip info, digging through old email threads, writing similar replies over and over. AI doesn't replace your judgement or your voice with clients, it just takes the first, boring draft off your plate." *[Timing: 1:00–5:00]*

---

### 3. Google Workspace AI Overview

**Layout:** C — Three-tile/card grid (3 cards, one row)

**Visual cues:** Header eyebrow "THE TOOLBOX YOU ALREADY HAVE" / title "GOOGLE WORKSPACE AI OVERVIEW". Cards alternate `#13343D`/`#1A1A1A` fill, teal badge icons: chat-bubble (Gemini), gem/diamond (Gems), @ symbol (mentions) — all simple constructed vector icons.

**On-screen copy:**
- Gemini in Docs, Sheets & Slides — draft, summarize, rewrite
- Gems — your own custom AI assistants
- `@` mentions & smart chips — pull in info without switching tabs

**Speaker notes:** "You already have this toolbox inside Google Workspace, nothing new to install or buy. Today we'll go hands-on with three parts of it: Gemini itself, custom Gems built for MAG's workflows, and the `@` mentions that let you query your files in plain English." *[Timing: 5:00–10:00]*

---

### 4. Master the `@` mentions

**Layout:** C — Card grid (4 cards, 2×2)

**Visual cues:** Header eyebrow "SMART QUERYING" / title "MASTER THE `@` MENTIONS". Icons: document (Docs), triangle/folder (Drive), envelope (Gmail), grid (Sheets) — constructed vector icons in badges.

**On-screen copy:**
- `@Google Docs` — ask questions about a specific doc
- `@Drive` — search across every file by topic, not just filename
- `@Gmail` — find that email without scrolling
- `@Sheets` — ask for totals, trends or specific rows in plain English

**Speaker notes:** "Typing `@` followed by a file or app name points Gemini straight at the thing you need, no more guessing filenames or scrolling through folders. Try `@Drive` next time you're hunting for 'that trip doc from last month' — it searches by meaning, not just the words in the title." *[Timing: 10:00–17:00]*

---

### 5. MAG use case

**Layout:** D — Split text/visual

**Visual cues:** Header eyebrow "FROM MESSY FOLDERS TO CLEAR ANSWERS" / title "MAG USE CASE". Left column: icon-list of 2 example queries. Right column: **placeholder graphic needed** — caption "Before/after mock: a cluttered folder of trip PDFs on the left, transforming into a single highlighted answer card on the right (flat vector, teal/navy palette)."

**On-screen copy:**
- Messy Drive folder → "`@Drive` summarize the safety notes for the Kokoda trek"
- Old client emails → "`@Gmail` what did this client ask about last time?"
- One clear answer in seconds, not twenty tabs

**Speaker notes:** "This is where it gets real for MAG. Instead of digging through a shared drive full of trip PDFs, you just ask. Same goes for client history buried in Gmail threads, one plain-English question pulls the answer straight to you." *[Timing: 17:00–25:00]*

---

### 6. What is a Gem?

**Layout:** F — Quote/callout

**Visual cues:** Single rounded card (`#13343D`, `adjustments[0]≈0.059`) with gem/diamond icon badge, matching Slide 3's quote-card treatment.

**On-screen copy:**
- "A Gem is a mini AI assistant you build once, with your own instructions, and reuse anytime."
- No code. Just plain-English instructions.

**Speaker notes:** "Think of a Gem like training a new team member once, really well, and then being able to call on them anytime, instantly. We'll show you three MAG-specific ones next, then build one together." *[Timing: 25:00–28:00]*

---

### 7. MAG Gem showcase

**Layout:** C — Card grid (3 cards, one row)

**Visual cues:** Header eyebrow "BUILT FOR MAG" / title "MAG GEM SHOWCASE". Icons: map/route (Itinerary), chat-question (FAQ), shield-check (Safety) — constructed vector icons.

**On-screen copy:**
- Itinerary Generator — turns trip notes into a client-ready itinerary draft
- FAQ & Customer Service Assistant — answers common client questions in MAG's voice
- Safety & Prep Checklist Builder — builds a trip-specific safety list in seconds

**Speaker notes:** "These three Gems are built specifically for how MAG works. The Itinerary Generator takes your rough trip notes and drafts something client-ready, the FAQ assistant answers in our tone every time, and the Safety Checklist Builder means nothing gets missed before a trip goes out the door." *[Timing: 28:00–35:00]*

---

### 8. Build a Gem in 2 minutes

**Layout:** E — Step flow (4 numbered bands)

**Visual cues:** Vertically stacked bands alternating `#13343D`/`#1A1A1A`, teal numeral badges 1–4, small icon per step (tag, pencil, paperclip, checkmark) — constructed vector icons.

**On-screen copy:**
1. Name it — e.g. "MAG Itinerary Helper"
2. Instruct it — tell it what to do, in your own words
3. Add files (optional) — trip templates, brand voice guide, price lists
4. Save & chat — it's ready immediately

**Speaker notes:** "It genuinely takes about two minutes. Click new Gem, give it a name and instructions in your own words, optionally attach a couple of reference files, and hit save, it's ready to use immediately." *[Timing: 35:00–39:00]*

---

### 9. Native automations & smart chips

**Layout:** C — Card grid (3 cards, one row)

**Visual cues:** Header eyebrow "SMALL TRICKS, BIG TIME SAVINGS" / title "NATIVE AUTOMATIONS & SMART CHIPS". Icons: chip/tag, dropdown chevron, stacked-blocks — constructed vector icons.

**On-screen copy:**
- Smart chips — `@mention` people, dates, files and they turn into live, clickable info
- Dropdown chips — build a status dropdown right inside a doc or sheet
- Building blocks — ready-made templates for meeting notes, trackers and more

**Speaker notes:** "These are small Workspace tricks that add up. Smart chips turn a name or date into a live, clickable reference, dropdown chips let you build a status tracker without a single formula, and building blocks give you a head start with ready-made templates." *[Timing: 39:00–44:00]*

---

### 10. Lead & booking automation concept

**Layout:** E — Step flow (3 numbered bands)

**Visual cues:** Vertically stacked bands, teal numeral badges 1–3, small icon per step (inbox, checkmark, calendar) — constructed vector icons. Represents enquiry → confirmation → prep email.

**On-screen copy:**
1. Enquiry comes in — AI drafts a first response in MAG's voice
2. Booking confirmed — AI drafts the confirmation email with trip details filled in
3. Trip approaches — AI drafts the prep & safety email automatically

**Speaker notes:** "This is the bigger-picture idea: a lead comes in, gets confirmed, and the trip approaches, and at each step AI can draft the email for you first, so you're editing and sending, not starting from a blank page every time." *[Timing: 44:00–49:00]*

---

### 11. Challenge 1

**Layout:** D — Split text/visual

**Visual cues:** Header eyebrow "YOUR TURN" / title "CHALLENGE 1". Left column: instructions icon-list. Right column: large "3 MIN" numeral badge (reusing the step-flow numeral-badge style, scaled up) as a timer visual — constructed, no placeholder needed.

**On-screen copy:**
- 3-minute challenge — open the sample trip doc
- Use `@Drive` or `@Gmail` to ask one real question you'd normally dig for
- Share what you found with the room

**Speaker notes:** "Now it's your turn, grab the sample trip doc link in the chat, and in the next three minutes ask Gemini one question you'd normally spend five or ten minutes digging for manually. We'll share a few out loud after." *[Timing: 49:00–53:00]*

---

### 12. Challenge 2

**Layout:** D — Split text/visual

**Visual cues:** Header eyebrow "YOUR TURN, ROUND 2" / title "CHALLENGE 2". Left column: instructions icon-list. Right column: paired-circles icon (representing pairs) + gem icon — constructed vector icons.

**On-screen copy:**
- Group exercise — in pairs, sketch instructions for a MAG team Gem
- What would it do? What tone, files or rules does it need?
- We'll build one live from the best idea

**Speaker notes:** "In pairs, spend a few minutes writing plain-English instructions for a Gem you wish existed for your role, what would it do and what would you need to tell it? We'll pick one idea and build it live together." *[Timing: 53:00–56:00]*

---

### 13. Next steps, resources & Q&A

**Layout:** C — Card grid (3 cards, one row)

**Visual cues:** Header eyebrow "READY FOR THE NEXT ADVENTURE" / title "NEXT STEPS & RESOURCES". Icons: document (cheat sheet), speech-bubble-star (feedback), question-mark (Q&A) — constructed vector icons.

**On-screen copy:**
- Cheat sheet — `@` mentions and Gem-building steps, all on one page
- Feedback form — tell us what to cover next
- Questions? Let's talk, then go build something great

**Speaker notes:** "You'll get a one-page cheat sheet with everything we covered today, plus a quick feedback form so we can shape the next session around what's useful to you. Any questions before we wrap, and thanks for being here, now let's go have some adventures with a little less admin." *[Timing: 56:00–60:00]*
