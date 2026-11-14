# Task: Homepage fixes from client review (BCS, 9 Nov 2026)

Source: "BCS Homepage Preview – Fixes for Eizekel (Nov 2026)" from Iuliia Belousova (Marketing Manager). Annotated screenshots are in the PDF; put a copy in `docs/` if you want to look at them.
Read `CLAUDE.md` first. All its rules apply (duplicate theme only, no `shopify theme push`, no secrets, `bcs-` prefix, global classes, customizer-editable, small Git commits, never overwrite `bcs-global.css`, `templates/index.json` or `config/settings_data.json` wholesale).
Preview (client's): https://pm403bnu2nl11fzv-60351905997.shopifypreview.com  Prototype: https://babycotshop-prototype-aleksei-kirdiaev.vercel.app/

## DECISION CHANGES (update CLAUDE.md too)
- **Buttons: the client chose the brand style guide, NOT the prototype pills.** This settles the open item in CLAUDE.md. Remove the pill exceptions (`.bcs-btn--light`, `.bcs-btn--outline-light`, `.bcs-btn--dark`) from use, or restyle them to the guide while keeping class names working.
- **Heading colour #7A5B50 is off-palette.** Use Slate #666666 or Teal #799889 (client's choice, ask which; default Slate).
- Update the "Brand" and "Open items" sections of CLAUDE.md to match once done.

## Work order (Must, then Should, then Nice)

### 3. Buttons, sitewide (MUST)
Spec: 
- Primary: bg Slate #666666, white text. Hover: bg Beige #F3EFEA, Slate border (1px, keep size stable so no layout shift), text Slate.
- Secondary: white bg, Slate outline. 
- All: 2px radius, 48px high, uppercase, 0.15em tracking, 0.2s colour-only transition, hover only in `@media (hover: hover)`.
- **Remove the colour-flip on click/pressed** (preview flips to #3B3838). No `:active` colour change; keep the focus ring.
- Audit every CTA: hero, statement, tiles, banner, carousels, boutiques, newsletter Subscribe, cart drawer, header. Edit `bcs-global.css` minimally and report the diff. Check the hero buttons on images stay readable (white-on-image needs a defined variant that still follows: 2px, 48px, caps, colour-only).

### 4. Hero (MUST)
- Full-viewport height as in prototype: desktop ~868px, mobile ~816px at the client's viewport. Measure the prototype hero height vs its viewport height and replicate the rule (likely `100svh`-based, minus announcement + header if the prototype does that). Keep a `min-height` setting in the customizer.
- Add 3rd slide, heading "Little dreams. Lasting memories." Needs an image from the client; build the block with a placeholder and tell me what is missing.
- Use image width 2400px+ (`bcs-image` sizes/srcset; do not downscale). The two current images are only ~691/799px wide: new files needed from the client.
- Do not reuse hero images in lower sections (Interior Design block uses hero slide 2 today).

### 2. Dead "#" links (MUST)
Wire: both hero CTAs ("Shop cots", "Book a design consultation"), "Our story, your next chapter", "Book a consultation" (Interior Design block), header wishlist icon, all footer links (~15 in Shop / Services / About), mobile drawer items, mega-menu image tiles.
Destinations = same as live site / prototype. Do NOT guess URLs: first produce a table "element, current href, proposed href, source (live site / prototype)" in `docs/link-map.md` and show it to me before editing. Where a page does not exist yet, leave a clear `TODO` and list it. Prefer Shopify `routes.*`, collection and page handles, and customizer link fields / menus over hard-coded URLs. (CLAUDE.md says menus stay dummy until menu data is wired; the client now wants them wired, so propose the menu structure.)

### 1. Logo (MUST)
Header shows "THE BABY COT SHOP CHELSEA" typed text. Replace with the official logo (SVG preferred, high-res PNG fallback), keep the Chelsea lockup as in the prototype, desktop + mobile. Add an `image_picker` (or SVG upload) in the header schema with alt text. The logo file must come from the client's brand assets: ask me if it is not in the repo. Do not recreate it with fonts.

### 5. "New chapters" rail (MUST)
Currently 4 colour variants of the Carolina Moses Basket, linked to the moses-baskets collection. Point the section's collection setting and "view all" link at a mixed "New in" collection. If that collection does not exist, tell me; it is created in Shopify admin (Products > Collections), not in code.

### 6. Icons rail (SHOULD)
Remove sold-out "Notte Small Pink Cot by Savio Firmino". Do it by removing it from the collection in admin or, better, add a customizer option "Hide sold-out products" in `bcs-product-carousel` (default on for The Icons). Tell me which you did.

### 7. Interior Design block (SHOULD)
- Restore the full prototype editorial copy (measure/copy from the prototype; the preview text is shortened).
- Heading colour: Slate #666666 (or Teal #799889). Make it a colour setting.
- Use a different photo (not hero slide 2). Needs a new image or a choice from existing uploads: ask me.
- Wire the "Book a consultation" button.
- This block also touches the Interior Design page work: keep both consistent.

### 8. Intro copy (SHOULD)
Preview intro differs from the prototype. Do NOT change until the client confirms final wording with Toks. Prepare: show a side-by-side of prototype text vs preview text in `docs/intro-copy.md`.

### 9. Mobile (SHOULD)
- Announcement bar wraps to 2 lines; make it 1 line where possible (smaller type or letter-spacing, tighter padding, shorter default copy if needed). Prototype is 1 line at 390px.
- Hero caption wraps to 4 lines and overlaps the slider dots; keep it to 1 line (prototype is 2 lines max) and clear of the dots. Check at 360, 390 and 430px.

### 10. Performance (SHOULD)
- Reduce render-blocking CSS/JS on first paint (defer non-critical scripts, `preload` the hero image, avoid unused CSS in `{% stylesheet %}`).
- ~320KB unused JS: run Lighthouse/Coverage, report the biggest offenders. Some may be Dawn or apps; list what is ours vs not.
- Fix console error "contentWindow is null": find the source (likely an iframe handler, e.g. video/section script or a third-party embed) in the preview console.

### 11. Nice to have
- Skip-to-content link (check Dawn's existing one is not broken by our header).
- Accessible `title` on all iframes.
- Brand fonts Ametis + Avenir Roman: only when the client supplies web licences/files. Do nothing now; Avenir/Nunito stays.

## Palette (add to Theme settings > BCS brand where missing)
Soft Pink #F7EDEA, Sea Foam #DFEFEA, Taupe #C0B6A8, Beige #F3EFEA, Rose #D0B5AA, Dusty Rose #BDA399, Duck Egg #C0CDC3, Teal #799889, Slate #666666.
Note: the client's Taupe is #C0B6A8; our token is #C0B6AB. Ask before changing it. Add Teal at least.

## Needs from the client (do not invent)
1. Official logo file (SVG/high-res PNG).
2. Three hero images at 2400px+ wide (incl. slide 3) and a separate Interior Design photo.
3. Link destinations for the footer/menu items (or approval of `docs/link-map.md`).
4. "New in" collection contents, and final intro copy from Toks.
5. Heading colour choice: Slate or Teal.
6. Web font licences (later).

## Verify when done
- 1440 and 390 side by side with the prototype; hero height, buttons (all states incl. pressed), mobile fold.
- No console errors; cart icon still opens the drawer; no horizontal scroll.
- Summarise: done / waiting on client / guessed. Commit per item.
