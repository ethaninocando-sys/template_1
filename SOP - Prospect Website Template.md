# Prospect Website SOP

**A repeatable process for producing outreach website prototypes.**
Paste this whole document into a new Claude design session as your starting brief, then fill in the Intake section with the prospect's details.

---

## 0. How to use this document

1. Copy everything from **Section 1** onward into a new design session.
2. Replace the bracketed placeholders in **Section 1** with the prospect's real details.
3. Attach the prospect's photos and menu/service list.
4. Tell Claude: *"Follow this SOP. Build the prototype."*

Do not skip Section 1. Every bad prototype traces back to missing intake.

---

## 1. Intake — gather before designing

Never start designing without these. If the prospect has not supplied something, ask; do not invent it.

**Business basics**
- Legal / trading name, and how the name should be set as a wordmark (all caps? stylized?)
- One-line description of what they do
- City and state
- Year established — **only if confirmed.** If unknown, omit the "EST." badge entirely
- Full street address
- Phone number
- Instagram / LinkedIn / primary social handle

**The conversion goal**
- What is the single action the site should drive? (reserve, book, call, request a quote, buy)
- What platform handles it? (OpenTable, Resy, Calendly, Square, phone only)
- The exact destination URL for that action
- Secondary action, if any (view menu, see pricing, browse services)

**Content**
- Complete list of offerings with real prices and real descriptions — menu, service list, class schedule, practice areas
- How those offerings group into categories (aim for 3–6 categories)
- Any recurring promotion or offer worth a dedicated band (happy hour, first-visit discount, free trial)
- Hours of operation, including any days closed
- Real customer reviews with names and source, plus their aggregate rating and review count

**Photography**
- 12–20 images minimum: exterior, interior, product/food/treatment close-ups, people in the space
- Flag which single image is the strongest — that becomes the primary hero
- Note any images that are stock or borrowed and cannot ship

**Brand**
- Existing logo files, brand colors, fonts — if any
- Any competitor or reference site they admire
- Anything they explicitly dislike

---

## 2. Content integrity rules

These are non-negotiable. Violating them damages credibility during outreach.

- **Never invent facts.** No made-up founding years, hours, awards, staff counts, certifications, or statistics.
- **Never invent reviews.** Use real quotes or clearly marked placeholders.
- If a fact is needed for the layout and unavailable, either omit that element or flag it to the client as "confirm before sending."
- Prices and descriptions come verbatim from the client's own materials.
- Every claim on the page must be traceable to something the client provided.

---

## 3. Asset preparation

Client photos usually arrive as phone screenshots — full of interface chrome and wildly oversized.

1. **Inventory first.** Build a contact sheet: downscale every image into a labeled grid so you can see filenames alongside content in one view. Never guess what a file contains from its name.
2. **Sort into categories:** hero candidates, interiors, product/detail shots, people, exterior, and discards (reviews screenshots, social UI, blurry frames).
3. **Crop the chrome.** Remove status bars, home indicators, app UI, and any watermarks.
4. **Resize.** Cap the long edge around 1400px and export as JPEG at ~85% quality. Screenshot PNGs are 5–10× larger than needed and slow the page badly.
5. **Rename semantically** — `storefront.jpg`, `interior-tables.jpg`, `signature-dish.jpg`. Never leave timestamped screenshot names.
6. **Write real alt text** for every image as you place it.

---

## 4. Design system

Commit to one system up front and apply it consistently. Do not improvise per section.

**Type — three roles, no more**
- **Display:** headlines, wordmark, prices. A high-contrast serif for hospitality and professional services; a heavy grotesque for fitness and trades.
- **Body serif:** descriptive copy and pull quotes. Sets the tone as considered rather than corporate.
- **UI sans:** navigation, buttons, labels, eyebrows, form fields. Always uppercase with wide letter-spacing for labels.

**Color — five values, maximum two backgrounds**
- `dark` — the deep brand background
- `cream` — the light background
- `accent` — the metallic or saturated brand color used for CTAs, prices, eyebrows and rules
- `accentLight` — a lighter tint for text on dark backgrounds
- `ink`, `body`, `muted` — the text ramp on light backgrounds

Never introduce a third background color. Section separation comes from alternating dark and light, not from new hues.

**Spacing and scale**
- Section padding: `clamp(80px, 12vh, 150px)` vertical
- Content max-width: 1100–1250px
- Body copy never below 17px; hero headlines scale with `clamp()` and viewport width
- Eyebrow labels: 11–12px, uppercase, `.36em` letter-spacing

**Motion — restrained**
- One 8s slow zoom on the hero image
- Staggered fade-up on hero text (0.1s / 0.2s / 0.38s / 0.52s delays)
- Fade-up-on-scroll for section content, triggered once
- Image scale on hover, 0.7s ease
- Nothing else. No parallax, no bouncing, no scroll-jacking.

---

## 5. Page architecture

Build in this order. The rhythm alternates dark and light to create separation without new colors.

1. **Fixed nav** — transparent over the hero, solidifies to dark on scroll. Desktop shows links plus a bordered CTA; mobile collapses to a full-screen overlay.
2. **Hero** — full viewport height. Wordmark, kicker line, one-sentence positioning statement, primary CTA plus secondary link.
3. **Story / philosophy** *(light)* — two columns: three or four paragraphs of real narrative copy plus a pull quote and three stat figures on one side; stacked photography with an offset "EST." badge on the other.
4. **Featured** *(dark)* — three hero offerings with large photography, name, price, and description. Clickable to a lightbox.
5. **Catalog** *(light)* — the full offering list with category tabs and live search. Two-column dotted-leader rows. Support a compact price-list format for categories with many short items (drinks, add-ons).
6. **Promo band** *(dark, image underlay at ~16% opacity)* — one offer, stated large.
7. **Gallery** *(near-black)* — a 2 or 3 column grid of 3:4 images, clickable to lightbox.
8. **Reviews** *(light)* — aggregate score and star row, then three real testimonials on white cards.
9. **Contact / visit** *(dark)* — address, phone, social, hours, primary CTA, and an embedded map filtered to match the dark palette.
10. **Footer** — wordmark, one-line descriptor, two links.
11. **Lightbox** — full-screen overlay, click anywhere to dismiss.

---

## 6. The four-hero rule

**Always build four hero treatments and give the prospect a switcher.** It converts a single opinion into a choice, which is a far better sales conversation.

- **A — Full Bleed.** Centered wordmark over the strongest image, dark gradient wash. The safe, cinematic default.
- **B — Split.** Dark text panel beside a full-height image. Editorial and premium; strongest for service businesses.
- **C — Light Panel.** Bright image with a translucent light panel and dark text. Airy; suits daytime, wellness, and hospitality.
- **D — Corner.** Wordmark bottom-left over a diagonal gradient, image fully visible on the right. Product-forward.

Ship the switcher in the prototype. Keep it as normal component state so it survives handoff to a developer.

---

## 7. Interaction standards

- **Anchor navigation must jump instantly.** Smooth-scrolling a long page flies the viewer through every section and reads as broken. Use instant scroll with `scroll-padding-top` set to clear the fixed nav.
- **Responsive breakpoints:** 720px and 900px. Drive multi-column layouts from these two thresholds and let everything else flow.
- **Mobile nav** is a full-screen overlay, not a cramped dropdown.
- **Search** filters across every category at once and shows a graceful empty state.
- **Category tabs** show the active state with an animated underline in the accent color.
- **Every tap target** is at least 44px.
- **Lightbox** closes on any click and on the close control.

---

## 8. Build the prototype config-driven

Structure the design so that all prospect-specific content lives in a single configuration block: brand, palette, type, CTA, navigation, hero images, story copy, catalog, promo, gallery, reviews, and location.

Editing that one block should produce a complete site for a new prospect without touching layout. This is what makes the template worth having.

Where a prospect has not supplied photography yet, render labeled placeholder blocks in their palette rather than stock imagery — it reads as an intentional slot rather than a filler photo.

---

## 9. Pre-send checklist

- [ ] Every fact on the page came from the client
- [ ] No invented dates, hours, awards, or statistics
- [ ] All four heroes render correctly and the switcher works
- [ ] Nav links jump instantly and land below the fixed header
- [ ] Layout holds at 375px, 768px, 1440px
- [ ] All images cropped, resized, renamed, and given alt text
- [ ] Primary CTA points at the real booking URL and opens in a new tab
- [ ] Phone is a working `tel:` link; address opens in maps
- [ ] Category tabs, search, empty state, and lightbox all function
- [ ] No placeholder text anywhere the prospect will see
- [ ] Anything unverified is listed for the client to confirm

---

## 10. Handoff

When sending to a developer or to Claude Code, include:
- The prototype file
- The image assets folder
- This SOP
- A short list of items awaiting client confirmation

Keep the hero switcher intact so the prospect can still choose after handoff.
