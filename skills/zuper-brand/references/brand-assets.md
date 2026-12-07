# Logo usage, imagery & hosted assets

## Logo rules

- **Variants:** Logomark / Horizontal / Vertical, each in Full-colour / Gray / White / Inverted. Full-colour on light grounds; **white** on charcoal, dark UI or the orange gradient. Never the full-colour (dark) logo on a dark or busy ground.
- **Clear space:** padding on all sides ≥ x, where x = the height of the Zuper mark. No text, edges or other logos inside that zone.
- **Minimum size:** horizontal lockup ≥ 100px web / 10mm print; logomark ≥ 24px. Below that, use the logomark alone.
- **Never:** stretch, rotate, recolour, add shadows/effects/outlines, reduce opacity, or place on low contrast. The mark is fixed artwork; use the supplied files as-is.
- **Co-branding (partner lockups):** Zuper first, a 1px hairline divider, then the partner mark. Clear space ≥ x either side of the divider, both marks at the same optical height. Full-colour Zuper + partner's own colours on white/light; both marks white on dark or orange. Never merge the marks, let the partner outweigh Zuper, recolour a partner mark orange, or pair on a ground either mark can't clear. Partners follow the same clear-space and misuse rules; every co-branded asset needs Zuper marketing sign-off before it ships.

## Asset files

The files below are **bundled inside this skill** under `assets/` — copy them out and use relative paths for decks, pages, artifacts and mocks. The identical files are hosted at `https://zuper-dls.vercel.app/assets/` (same paths); use the hosted URLs only for emails, signatures and anything that must load images from the web.

- **Logos** (`logos/`): `zuper-horizontal.svg|png`, `zuper-vertical.svg|png`, `zuper-logomark.svg|png`, plus `-white` variants (bundled). `-gray` and `-inverted` variants are hosted-only, and every lockup/variant is also hosted as `.eps` for print.
- **Mini humans** (`mini-humans/`): `carrying-gear.gif`, `crew.gif`, `on-the-job.gif`, `on-the-ladder.gif`, `on-the-tools.gif`, `reaching-up.gif`, `ready-to-work.gif`, `waving.gif`.
- **Email** (`email/`): `zuper-vertical-tight.png` (signature logo), `zuper-emailer-sense.png`, `zuper-emailer-trades.png` (380×95 banners).
- **Backgrounds** (`backgrounds/`): `zuper-glass-bg.jpg` (Zuper Glass slide), `zuper-sense-bg.jpg` (Sense), `zuper-breaker-bg.jpg`.
- **Agent avatars** (`agents/`): `ar-agent.png` (Max, AR Agent), `business-analyst.png` (Mark, Business Analyst), `front-office.png` (Nova, CSR Agent), `field-technician.png` (Bob, Field Agent), `review-analyser.png` (Ruby, Review Analyser), `sales-coach.png` (Ted, Sales Coach), `weather.png` (Skye, Weather Forecast): portrait tiles for AI-agent UI; use on peach card grounds. Call each agent by its name.
- **Custom-agent avatars** (41 faces, bundled at `assets/agents/custom/agent-01.png` … `agent-41.png`): the faces customers pick when they create an agent in Agent Studio. Also online at https://zuper-dls.vercel.app/#agents or `https://zuper-dls.vercel.app/assets/agents/custom/agent-01.png` … `agent-41.png` (640px, transparent, bottom-aligned; zips: `zuper-custom-agent-avatars.zip`, `-2x.zip` at 1280px). Use for custom agents only, never for a ready-made agent, and give each custom agent one face and keep it.
- **Headshots** (`people/`, bundled): square .webp photos, `assets/people/<name>.webp`, also hosted at `https://zuper-dls.vercel.app/assets/people/<name>.webp`. Customers: `jt-ulyatt` (JT Ulyatt, Founder and CEO, Maven Roofing), `david-keester` (David Keester, CEO, Oklahoma Generator), `rosalynn-verges` (Rosalynn Verges, CEO, AI Roofing Revolution). `chris-little` (Chris Little, Office Manager, Dickinson Roofing), `noe-madrigal` (Noe Madrigal, Founder and CEO, A&A Roofing), `lisa-crocker` (Lisa Crocker, Chief Admin Officer, Roof Doctors), `cooper-knutson` (Cooper Knutson, Bookkeeper, Russell's Quality Roofing), `john-marrah` (John Marrah, CEO, Marasun). Zuper team: `anand` (Anand Subbaraj, CEO and Co-founder), `raghav` (Raghav G, CTO and Co-founder), `seth` (Seth Nesbitt, Chief Revenue Officer), each with an on-the-roof version (`anand-roof` etc.), and `ramya` (Ramya Vijaya Ragavan, SVP, Customer Experience). Use a customer photo only with that person's own quote, name and title; never recolour or cut out.
- **Templates** (bundled): `zuper-deck-master.pptx` (start every new deck here: 36 editable slides, the 18 layouts in the primary scheme then in the secondary; delete what you don't need) and `zuper-document-template.docx` (branded Word document).
- **Zoom backgrounds** (`zoom/`, hosted only, 1920×1080): `zuper-zoom-wordmark.png`, `zuper-zoom-logomark.png`, `zuper-zoom-roofing.png` (roofing street at sunset).
- **LinkedIn covers** (`linkedin/`, hosted only): `zuper-linkedin-trades.png`, `zuper-linkedin-sense.png`.

## Mini humans (imagery rule)

The product is the hero; never stock photography. Mini humans are small animated pixel-render workers that add warmth: place ONE in a corner beside a headline or product screen, thumb-sized, 2-3 per deck or page, never repeated on one screen. If you notice the person before the message, scale it down.

## Icons

Single-weight outline set (Phosphor regular weight), 256px grid, `currentColor`. Ink on light, white on dark, orange only as a deliberate accent. Render at 16-32px on whole pixels in UI. Need a glyph? Pull the matching Phosphor `regular` icon; it's automatically on-brand. Browse and export at https://zuper-dls.vercel.app/#icons.
