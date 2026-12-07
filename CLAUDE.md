# Zuper Design System — project rules

## Keep every surface in sync (do this on ANY brand/DLS change)
The same brand rules live in several places. When a colour, font, rule, template, asset or link changes, update ALL of these, then run `scripts/build-zip.sh` (it rebuilds `assets/zuper-brand-skill.zip` + `llms-full.txt`) before committing:

1. The styleguide site — `index.html` is a thin shell that loads `site/css/` (`fonts.css`, `styles.css`) and `site/js/` (`data/`, `lib/`, one file per page under `pages/`, and `app.js` — the router/nav, loaded last). Edit the relevant module: a page's content lives in `site/js/pages/<name>.js`, tokens in `site/js/data/sys.js`, shared styles in `site/css/styles.css`. Scripts are plain global-scope files loaded in order (no bundler); `app.js` must stay last. This covers the Overview cards and How-to page too.
2. `claude-design-brief.md` — the condensed spec.
3. `CLAUDE.md` — this file's rules below.
4. `skills/zuper-brand/` — SKILL.md + the matching reference file (deck-rules, web-patterns, email, social-ads, voice, brand-assets).
5. `llms.txt` — the hand-written AI index (llms-full.txt is generated).
6. `bundle/` — the Claude Design sources (SKILL.md, readme.md, tokens/, foundations/) if the change touches tokens, components or slides.
7. `README.md` — if structure or counts changed.

Never edit `assets/zuper-brand-skill.zip` or `llms-full.txt` by hand — they are build outputs of `scripts/build-zip.sh`.

`assets/zuper-design-system.zip` is the opposite: it is **exported from Claude Design and committed as-is**, not built from this repo. Replace it by copying a fresh export over it (drop the `uploads/` folder first, it adds ~39 MB). `scripts/build-zip.sh` deliberately leaves it alone. Passing `--rebuild-ds-zip` regenerates it from `bundle/` + `slides/` + `templates/` and **discards the export**, so only do that if you mean to move the download back onto repo sources. Because of this, `bundle/` is a source mirror for reference and for Claude Design, and edits there no longer reach the shipped zip on their own.

The live **Zuper Design System in Claude** is an org-shared artifact made from the Design System type (https://claude.ai/artifact/TYNPhn91t9i5tsMenwkUh1), its files under `project/` in the same layout as the zip. Update it in place, never as a new system: patch only the files that changed, 3-way merging text files against what is live (people edit it there), and point to .pptx/.docx by their DLS URL (the artifact can't store them). Refresh the zip the same way: the last zip as the base, newer repo files over it.

## Deck colour scheme (always apply)
Every Zuper deck uses ONE of two contrast schemes — pick the cover colour, and every interior slide takes the opposite. Never mix interior colours.

- **Primary (default):** WHITE cover/hero slide (orange title text) → all other slides on the ORANGE gradient with white text. Use this unless the user says otherwise. Template: `templates/pitch-deck-white/`.
- **Secondary:** ORANGE cover/hero slide (white title, orange title treatment) → all other slides WHITE. Template: `templates/pitch-deck/`.
- **Starting a deck from scratch?** Take the master deck: `assets/zuper-deck-master.pptx`. One file, both schemes: 36 slides, the 18 layouts in the primary scheme then the same 18 in the secondary, every shape editable. Delete the half and the layouts you don't need. `templates/deck-master/` is the primary scheme in HTML. The .pptx is built by `scripts/build-deck-master-pptx.py` — edit the script, never the file.
- **Nothing dark sits on the orange gradient.** On the gradient every mark is white, full or reduced opacity; `--color-ink` is for white grounds only. Every slide carries the Zuper logomark in the bottom-right corner and nothing else.
- **Zuper Sense → BLACK slides, always.** Whenever a deck talks about Zuper Sense, those slides use the dark/black ground (`#09090B`, light-bars / fluted background, `#FF8B5A` orange-on-dark), no matter which scheme the rest of the deck uses. Dark mode is reserved for Sense.

Aptos Display (titles) + Aptos (body); small Zuper logo in a bottom corner of every slide — **but on ANY content-heavy slide where it would crowd the layout, drop the logo** rather than cram it in. This applies to every slide type (agenda, content, split, data, comparison, two-column, Sense, full-bleed product, etc.) — not just one.

## Charts & data (any medium)
The chart palette is an emphasis ladder, never a rainbow: focus `#FD5000` (one series per chart), comparison `#191919`, context `#7A7268`, field `#E7E0D6`; direct-label every series. Sequential = orange tints light→dark; polarity = status green `#1E854B` / red `#C42121` with an arrow, never brand orange. Marks never sit on the orange gradient (on an orange slide the chart rides a white card); Sense charts lead with `#FF8B5A`. Never gradient fills, 3D, shadows or dual y-axes. Chart-form catalogue: https://datavizproject.com/

## Special full-bleed slides (sit outside the white/orange contrast rule)
These are image-ground slides — use them as-is regardless of the deck's scheme; they don't count as "interiors". Keep all copy in one corner/column over the scrim so it never overlaps the focal subject:

- **Section break** (`slides/section-break.html`) — full-bleed orange "Outcome Era" houses illustration, white headline, `ZUPER CONFIDENTIAL` tag. Use between major sections of any deck.
- **Zuper Glass** (`slides/glass.html`) — full-bleed AR smart-glasses photo (`assets/backgrounds/zuper-glass-bg.jpg`) with a dark scrim, white headline + badge. Reserved for whenever the deck talks about **Zuper Glass**.
- **Zuper Sense — fluted** (`slides/sense-fluted.html`) — the black Sense slide (see above).

## Copy & voice (all on-brand writing)
Zuper's voice has five principles: plain-spoken, approachable, customer-obsessed, celebrate field teams, forward-looking. Write to "you," lead with the outcome before the feature, use the language the trade actually uses, and prove you know the work with real numbers and real field scenarios.

Avoid the tells that make copy read as AI-generated or salesy:
- **No em dashes.** Use commas, periods, colons or parentheses instead.
- **No banned vocab:** seamless, leverage, unlock, empower, streamline, robust, elevate, holistic, synergy, ecosystem, revolutionary, "in today's fast-paced world."
- No throat-clearing openers, hollow wrap-ups, reflexive triads, or "not just X, Y" parallelism. Headlines make one claim, in sentence case.

References:
- **Signs of AI writing** (the checklist behind these rules): https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing
- **LLM Website Copywriting Best Practices v3** — the Zuper voice source of truth (five principles, banned lists, litmus test).
- The live **Voice & tone** page in the DLS documents all of this with examples.
