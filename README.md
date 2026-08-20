# Alvelo Gutierrez Electric — demo site

Wilson Innovations demo build (wave 60, Polk County).

- **Business:** Alvelo Gutierrez Electric (GBP name "Alvelo Gutierrez Electric Service", cleaned)
- **Trade:** Residential electrician (GBP `primaryType: electrician`)
- **Address:** 1 E Orange St, Davenport, FL 33837 (Polk County — in territory)
- **Phone:** (863) 595-3626 — GBP-verified and manifest-matched. **Painted-phone check:** all ten
  GBP photos were reviewed at full size; none show a van, a shirt, a panel sticker or any other
  painted/printed phone number, so there is no conflicting number. Ships GBP-only.
- **Rating:** 5.0 across 58 Google reviews — shown (≥ 4.4 threshold), all-5-star top set
- **Hours:** Mon–Sat 7:00 AM – 6:00 PM, Sun 9:00 AM – 1:00 PM. **Softened** — see below.
- **Owner:** Oscar (first name only). The business name carries the surnames Alvelo and Gutierrez,
  but nothing evidences which one is his, so copy never asserts a surname for him. Referenced
  factually only (he appears by name in the verbatim reviews); **no owner-personality section**.
- **Existing website:** none
- **Live URL:** https://wilsoninnovations.net/alvelo-gutierrez-electric/

## Design

- **Tier 1 — Clean Slate** (per DESIGN.md)
- **Fonts:** Barlow Condensed (technical condensed display) + Barlow (body) — the manifest-assigned
  approved pair. No electrician sibling in the portfolio uses this pairing.
- **Palette:** clean cool white canvas (`#F6F8FB` / `#FFFFFF`) + **deep navy** brand
  (`#07172E` / `#0D2447` / `#13355F` / `#1B4A80`) + **high-voltage yellow** signal
  (`#F5B800` / `#FFD247`). Per the manifest `palette_hint`.
  **Distinctness note:** the electrician lane is crowded with blue+yellow, so this build stays
  deliberately on a dark, near-ink navy and contains **no bright electric blue at all**. That
  separates it from `trevino-electric` (cobalt `#1741c9` + spark yellow) and from
  `amped-electric` / `roberts-electrical-services` / `a-and-b-electric-sarasota`
  (bright electric blue `#1668e0`/`#0b63ff` + charcoal + high-vis yellow), and from
  `fast-electric` (marine navy-teal + signal orange).
- Single page, inline CSS/JS. Sticky header; **no fixed bottom mobile call bar** (banned).
- `noindex` + DEMO comment in place; remove both when the site goes live.

## Build angle — EV chargers

The manifest's evidenced angle. Zachary D.'s review describes a quote and next-day install of a
**new 240V outlet to charge an EV in the garage**, and the GBP photo set includes their own shot of
an installed Tesla wall connector. That combination carries a dedicated `#ev` section, a hero trust
chip, a trust-strip item, a services card and a contact row — strong positioning for Davenport's
newer housing. No claims are made about local housing stock or EV adoption rates.

## Images

**All twelve shipped images are the business's own Google Business Profile photos** — every one of
the 10 GBP photos was attributed to "Alvelo Gutierrez Electric Service" (the business itself), and
the set was good enough that **zero stock images were needed**. Fetched via the Places API
(`places/photos/media`), cropped with PIL and re-encoded progressive JPEG ≤ 350 KB.

| File | Source photo | Subject |
|---|---|---|
| `assets/hero.jpg` | GBP #6 | Screened pool lanai at dusk, warm LED strip along the enclosure |
| `assets/og.jpg` | GBP #6, recropped 1200×630 | Same — DM link-preview bait |
| `assets/ev-charger.jpg` | GBP #5 | Tesla wall connector mounted in a garage, cable coiled |
| `assets/panel-service.jpg` | GBP #9 | Exterior panel open beside the meter, generator interlock |
| `assets/meter-service.jpg` | GBP #7 | New meter can on a post beside a white house |
| `assets/kitchen-lighting.jpg` | GBP #8 | Kitchen pendants + recessed cans |
| `assets/lanai-fans.jpg` | GBP #0 | Run of matched ceiling fans on a covered lanai |
| `assets/new-room.jpg` | GBP #2 | Room build-out: recessed lights + hard-wired smoke detector |
| `assets/accent-lighting.jpg` | GBP #4 | Screened patio at night, color-changing accent lights |
| `assets/ceiling-fan.jpg` | GBP #3 | Flush-mount fan + light on a tiled ceiling, wall sconces |
| `assets/cta-band.jpg` | GBP #8, 21:9 crop | CTA band backdrop |

One GBP photo (a plain bedroom fan + sconce) was reviewed and dropped as too sparse for a tile.
Every shipped image was opened and visually confirmed to match the alt text written for it.

### Dedup / collision checks

- **Corrected regex** `(premium_)?photo-[0-9]+-[0-9a-zA-Z_-]{8,}` run across
  `websites/*/index.html`, `websites/*/README.md` and `templates/*/`, immediately before download
  **and again immediately before commit**. This build contributes **zero** Unsplash IDs
  (portfolio total at commit time: 2261 distinct IDs), so a stock collision is impossible here.
- **phash (dhash-64) compared** every shipped image against all 35 images in the UNKNOWN
  self-hosted image-ID folders (`woods-fencing`, `da-costa-construction`, `coastal-irrigation`,
  `out-fox-welding`, `marquez-pavers`) — the out-fox distance-0 landmine. Minimum Hamming
  distance **19**; nothing close to a match.

## Content rules applied

- **No invented facts.** No email, no license number (none is visible in their own materials), no
  founding year, no pricing, no employee count, no service-radius mileage.
- **Reviews are verbatim** (light normalization only — a smart apostrophe and paragraph break),
  attributed first name + last initial: Zachary D., Stephen J., John B., C. L., Sandra D.
  No review card was fabricated. The second name in Sandra D.'s review (Yezenia) is left inside the
  verbatim quote but no copy is built around it.
- **Hours softened** per the manifest note (GBP shows zero closed days). The site presents the GBP
  hours under "When to call" and frames them as a mobile residential service with flexible
  scheduling — explicitly *not* a staffed 7-day walk-in office.
- **Address handled carefully** per the manifest note (`1 E Orange St` reads commercial/central but
  is unconfirmed as a real office). The page shows a **service area** ("Davenport & Polk County")
  and "Davenport, FL 33837" in the footer, with **no map pin and no directions link**. The full
  street address appears only in the JSON-LD `PostalAddress`.
- Phone `(863) 595-3626` in all display text, `tel:` and `sms:` links, and JSON-LD.
- `og:` absolute URLs at `https://wilsoninnovations.net/alvelo-gutierrez-electric/` with `og:image`.
- "Website by Wilson Innovations" footer credit.

## Verification

puppeteer-core + Edge, true viewports, every screenshot inspected:

- **Fold shots proving the full hero stack with no scroll:** at **1440×900** the hero bottom is
  845px and the trust chip bottom is 703px; at **1366×768** the hero bottom is 731px and the chip
  bottom is 641px. Eyebrow → headline → sub → CTA pair → glass trust chip all visible, no scroll.
  The h1 renders as exactly **2 lines** at every width tested.
- **Zero horizontal overflow** at 1440, 1366, 390 and 360 — `documentElement.scrollWidth` equals
  `window.innerWidth` at all four.
- **Layout bug caught and fixed during verification:** `.gal img` carried `aspect-ratio:4/3` but the
  HTML `height` attribute applies as a Chromium presentational hint and won, inflating every
  gallery tile to ~1026px tall (a real bug, not a screenshot artifact). Fixed by moving the
  aspect-ratio onto `.gal figure` and giving the image `height:100%` — the same pattern
  `.split-media .frame` already used. Tiles now measure 349×262 (exact 4:3) and total page height
  dropped from 9577px to 7847px.
- All motion (Ken Burns, scroll reveals, hovers) gated behind `prefers-reduced-motion`.

## Facts deliberately left out

License/registration number, email address, years in business, crew size, pricing or hourly rate,
any named service towns beyond Davenport/Four Corners/Polk County, a map pin or directions link,
and any surname attribution for Oscar.
