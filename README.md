# Shine Enforcement Mobile Spa &amp; Pressure Washing — demo site

Single-page demo build for Shine Enforcement Mobile Spa &amp; Pressure Washing, a mobile auto detailing
and RV washing operation based in Winter Haven, FL.

## Provenance

- **Wave:** 68 (lead index 8)
- **Built:** 2026-08-21
- **Tier:** 2 — Showpiece (dark premium / patrol-navy glow)
- **Business data:** Google Business Profile, supplied via `wave68_manifest.json`. Business name, phone,
  rating, review count, hours, owner first name and all five review texts were taken from that entry.
- **Live demo:** https://wilsoninnovations.net/shine-enforcement-detailing/

## Facts used

- Phone: (321) 805-7861 (GBP number; exact, `tel:`-linked everywhere it appears)
- Rating: 5.0 across 15 Google reviews
- Hours: Mon–Fri 9:00 AM – 7:00 PM, Sat/Sun closed — presented as posted, with a call-ahead line
- Owner first name (Gregory) is evidenced directly in Nolda N.'s review ("Gregory is very professional
  & talented") and corroborated by the solo-operator voice across the rest ("he is professional",
  "he came right to our campground")
- Reviews: quoted verbatim, attributed first name + last initial, no dates
- Services shown are limited to what the reviews evidence: on-site RV wash and wax at a campground,
  full auto detailing (cars, trucks, duallys), interior cleaning, heavy caked-on exterior removal,
  and schedule flexibility including a last-minute booking. Pressure washing appears once, framed as
  "ask when you call", because it is in the business name but is not described in any review.

**"Every one is five stars"** — the listing shows 5.0 across 15 reviews. With 15 ratings, the highest
average reachable with even one sub-five rating is 74/15 = 4.93, which Google would display as 4.9.
A displayed 5.0 at n=15 therefore means all 15 are five stars. The manifest's per-review star check
independently confirmed 5,5,5,5,5 on the five retrievable reviews.

No invented facts: no founding year, no years-in-business, no certifications, no pricing, no email
address, no crew size, no equipment claims (no "brings his own water/power"), no insurance claims, and
no service-area claims beyond the manifest-sanctioned Winter Haven / Auburndale / Lakeland / Polk
County RV parks framing.

### Review-age note — the thing to resolve on the call

The Google review book is **3–4 years old**. Per the manifest, this is the single biggest risk on this
lead, and the manifest's resolution is followed here: **the site was built as-is on the existing
review set, and Wilson confirms Gregory is still operating as the first question on the call.** The
secondary pitch, if the business has gone quiet, is the flywheel restart — a live site plus a reason
for new reviews. Nothing on the page asserts current activity, recency, or "still serving customers
today"; every claim is tied to what a reviewer wrote, not to when they wrote it. Review dates are
omitted entirely, so no stale timestamps are surfaced to a visitor.

### Address privacy — no street address anywhere

The GBP address (Winter Haven 33881) is **residential** and the service is mobile. Per the manifest's
address-privacy directive:

- No street address appears anywhere in the page copy, meta tags, or footer.
- JSON-LD `PostalAddress` is **locality-only**: `addressLocality`, `addressRegion`, `postalCode`,
  `addressCountry`. There is **no `streetAddress` property**.
- **No map embed** and no map link of any kind.
- Location is expressed only as service-area framing (Winter Haven · Auburndale · Lakeland · Polk
  County RV parks and campgrounds) plus an explicit "there is no shop to drive to" line.

### Badge motif — guardrail

The "Enforcement" name is a shine pun, and the site keeps it winking rather than literal. There is
**one** mark: an abstract shield outline crossed by a diagonal gloss streak, used in the header and
repeated in the footer lockup. It deliberately contains **no star, no star-in-circle, no eagle, no
banner text, no "POLICE"-adjacent styling and no law-enforcement insignia of any kind**, and the copy
makes no enforcement, authority, inspection or citation claims. No further badge iconography appears
anywhere on the page.

## Images

All photography is Unsplash, hotlinked with sizing parameters. Sourced with `order_by=latest` because
the detailing/RV stock pool is heavily mined across the portfolio. Every ID below was checked against
a fresh grep of `websites/*/index.html`, `websites/*/README.md` and `templates/*/index.html`
immediately before and again immediately before committing — **zero overlap**, including zero overlap
with the RV sibling `cs-mobile-rv`. Each image was also viewed at full size before selection.

| Photo ID | Placement | Subject |
| --- | --- | --- |
| `photo-1767910279899-ee0c51c1481d` | Hero + og:image | Motorhome parked under palm trees at sunset |
| `photo-1766083639110-ec7c4ad90490` | RV feature split | Camper at a campsite at night, lights on in the trees |
| `photo-1782235869551-8c97bda46387` | Gallery | Detailer pressure washing a car wheel in a home driveway |
| `photo-1756608653837-d9412d0d6630` | Gallery | Dually pickup in an empty lot at sunset |
| `photo-1778362561071-f5dae527def3` | Gallery | Car covered head to tail in thick wash foam |
| `photo-1782235869336-4e26ba448b55` | Gallery | Detailer pressure washing a car in front of a garage |
| `photo-1785448213517-c0b1e7b4b23c` | Gallery | Spotless dark car interior, wheel and dashboard |
| `photo-1786738059090-2a41eef20934` | Gallery | Chrome badge on a mirror-black polished hood |

**Perceptual dedup:** every image above was dHash/aHash-compared against the self-hosted image sets in
`woods-fencing`, `da-costa-construction`, `coastal-irrigation`, `out-fox-welding` and `marquez-pavers`
(the folders whose Unsplash IDs are unknown). Minimum dHash distance across all pairs was 25 — nowhere
near a match. A handful of low aHash values were checked by eye and are the expected false-positive
mode for images with similar overall brightness, not duplicates.

**Painted-phone / signage check:** no shipped photo contains a phone number, a business sign, a
competitor's branding or a service vehicle's lettering. Candidates that did (a rental-branded
motorhome, a "SURF OUTPOST" sign, a detailer in a branded competitor's shirt) were rejected during
visual inspection. Only factory vehicle badges and small aftermarket-parts decals remain, which do not
read as business identity.

## Build notes

- Self-contained `index.html` (inline CSS + JS), mobile-first, no build step, no external JS.
- Fonts: Krona One (display) + Public Sans (body) — a pairing used by no sibling in the portfolio.
- Palette: patrol-navy base (`#050C18` / `#081428` / `#0C1E3A`) with **aged-brass** gold
  (`#B98B3E` / `#E3C283`) and gloss-white (`#F4F8FD`). The manifest flagged a possible read-alike with
  `jr-champions-barber` (near-black navy + bright championship gold `#f0b53c`); Shine was shifted per
  that instruction — the navy here is a visibly blue, lifted patrol-navy rather than near-black, and
  the gold is a muted brass rather than a bright amber. Also deliberately distinct from the detailing
  siblings: `qj-foam-shine-detailing` (ocean-black/aqua), `ps-custom-garage` (onyx/oil-slick iridescent),
  `pr-detailing` (white/crimson with navy only as an accent), `devildog-mobile-detailing` (black/red),
  `optimum-mobile-detailing` and `template-detailing-1` (black/violet).
- Ambient treatment is a navy/brass glow pair plus a fine diagonal gloss-sweep — no aurora, no grain.
- Scroll reveals are JS-gated behind an `html.js` class; with JavaScript disabled all 32 reveal
  elements render at full opacity and the entire page is readable.
- All motion is gated behind `prefers-reduced-motion`.
- No fixed bottom call bar. The sticky header call button is the persistent contact affordance.
- Verified headless at 360, 390, 768 and 1440 px: zero horizontal overflow at every width, H1 holds
  exactly 2 lines at all four, and every link and button measures ≥ 44 px tall.
- Aggregate rating tiles (5.0 / 15 / 0 below five stars) are stat tiles, visually distinct from the
  review cards — no aggregate is styled as a quote, and no quote is fabricated.
- Exactly one "Website by Wilson Innovations" credit, in the footer.
- `noindex, nofollow` is set while this is a demo — remove it when the site goes live.
