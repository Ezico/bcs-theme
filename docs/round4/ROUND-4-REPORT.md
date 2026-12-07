# Round 4 report (7 Dec 2026)

Dev theme "NEW BCS 02-11-26" (#187283800442). Everything below is on that theme and on GitHub `master`.
Done = built and measured in the browser at 1440 and 390 (hover checked on every button type).
Waiting = needs someone else. Checked = looked at, no change needed.

## Items

| Item | Status | What was done / what is needed |
|---|---|---|
| **N1 / M1** PDP buttons | Done | ADD TO BAG = primary pill, no bag icon. Book a consultation = outline pill. Baby registry (Swym) = outline pill, same size. "Ask for help" = one style (#3B3838, underlined). |
| **N4 / M2** `/pages/collections` tiles | Done | One 51px pill per tile, one line, centred, 13px/600 #3B3838. The whole tile is one link; hovering the tile hovers the pill. New setting: pill dark / light. |
| **N2 / M3** Header over the hero | Done, choice open | 12px/400 menu, white over the hero with a soft top shade (contrast 4.3 → 5.5:1 at the worst point). Customizer settings: menu weight 300/400, shade height 80–300px. **Toks** confirms which option. |
| **R2 / R5 / M4** Cots "Book your nursery vision session" bar | Done | Primary pill, 800×51 at 1440, one line on phones (360–430). |
| **N5 / M5** "You may also like" / Similar products | Done | The same 200×51 pill as the collection cards. No size jump on hover. Adds to the bag through the drawer. |
| **N3 / M6** Homepage hero photo | Waiting: James | Placeholder only; photos per `docs/image-brief-james.md`. |
| Sweep: every non-pill button | Done, 3 groups left | The old buttons on about-us, welcome, consultation, personal-shopping, concierge, events, revealry, Harrods, Signature, the registry pages, Lindo Wing and form-submitted are now pills. "Shop all" is the prototype head link. Left: see "Not pills yet" below. |
| **R3** New chapters prices | Done | "From £…" on all 4 cards (Show price on, homepage template). James can switch it off in the customizer. |
| **R3** "Add to cart" vs "bag" | Done | "Add to bag" everywhere: product pages (also after a variant change), card buttons, the old "added" pop-up. Your decision, 7 Dec. |
| **R3** "Customise" vs "Choose options" | Left as is | As agreed; you tell Julia. |
| **R8** Live-domain links | Done in code | None of James's content needed editing. Links to the store's own domain are made relative when the page is printed: product descriptions, page content, blog articles, expert guides, policy text, the baby-registry section, link settings in older sections, and two hard-coded links. Crawl: none left (see below). |
| **R8** "Our Story": footer vs header | Ready, waiting: Julia | One setting: Theme settings › BCS brand › Links › Our Story page. Once filled in, the header and footer both use it. Empty = today's links (header `/pages/about-us`, footer `/pages/welcome-to-baby-luxury`). |
| **R8** Footer "Personalisation" is `#` | Waiting: James | From his admin menu "services". Suggested `/pages/custom-made-orders`. |
| **R8** Interior "Find out more" → `edit.thebabycotshop.com` | Checked | Intended: the Nursery Edit card. The prototype inventory records that link, new tab. The live prototype could not be opened on 7 Dec. |
| **R8** Card hearts | Done | Hidden until the wishlist exists. Theme settings › BCS brand › Wishlist (off). |
| **R16** Default sort, 9 collections | Done (admin) | Set to "Manually" by Ezekiel; all 9 open on FEATURED in the preview. |
| **R16** Empty collections | Checked | 14 are empty: keep or hide is for Julia/James. Each shows the designed empty state (monogram, "A little more room to dream", "Explore all nursery" pill), not a blank grid. |
| **R16** Chat bubble | Done where possible | The bubble is fixed to the screen corner, so it passes over cards while scrolling (only moving or hiding the widget avoids that). At the end of the page it hid "PayPal" in the footer: fixed. Nothing stays hidden now (1440/1024/768/390). |
| **R5** Text over photos | Done | Collection banner top shade default 45 → 55%. The Cots eyebrow is now 4.86:1 at its worst point (was 4.28). Measurements: see below. |
| **R5** Mobile hero caption | Done | 10px from 375px (was 8px): 2 lines, clear of the dots. 360px keeps 8px (10px would wrap to 3 lines). |
| Collection pages end at the pagination | Done (extra) | SEO text, note from Toks, design prompt and FAQ hidden on collection pages, like the prototype. |
| "What we offer" sections on phones | Done (extra) | Photo and text stack on phones. Before, the button was squeezed onto 2 lines. |

## Text contrast over photos (R5)
Worst point of the photo behind the text; small text needs 4.5:1, headings 3:1.

| Where | Eyebrow | Other |
|---|---|---|
| Homepage hero (3 slides) | 5.3–6.5:1 (1440), 5.6–10:1 (390) | intro text 4.5–5.2:1 |
| Interior Design hero | 6.0:1 | |
| Collection banners (Cots, Moses baskets, Balmoral) | 4.86–6.4:1 | breadcrumb 9–13:1, titles 3.3–5:1 |
| Cots banner description, 390 | | 3.92:1 at the worst point, 95% of it 5.1:1+. Only a darker side shade would fix it; kept at the prototype value. |

## Final crawl (135 pages × 1440 and 390 = 270 loads)
- **Status:** 268 × 200. 2 × 404 = the test address for the 404 page (intended).
- **Liquid errors:** none.
- **Live-domain links:** none from the theme. The only one is "Privacy Policy" in Shopify's cookie banner, which Shopify adds itself. It points to the live domain, which only matters in the preview.
- **Not pills yet:**

| What | Pages | Why left |
|---|---|---|
| Blog tabs (default blue link), SEARCH (taupe), "See all post" (beige) | `/pages/inside-the-nursery`, the 4 `/blogs/*` lists | R21 Journal: no change until it is discussed. |
| Zoho form "Submit" (taupe, green) | product-registration, trade-application, walk-in-customers | Third-party form; only partly restylable from outside. |
| Swym registry "Search" / "Create an Account" | find-baby-registry, swym-registry-manage | Third-party app; the same applies. |

## Waiting for others
- **James:**
  - Harrods hero: needs a slide added in the customizer. The old Harrods.jpg, heading and buttons are no longer in the template; same on all 4 Harrods pages.
  - Footer "Personalisation" link.
  - Hero and Interior photos (N3, R7, R9).
  - Product photo order (R20).
  - Content fixes:
    - concierge, mobile: a button labelled "MAILTO:DESIGN@THEBABYCOTSHOP.COM";
    - complimentary-consultation / personal-shopping: "Book **an** private consultation".
- **Julia:** Our Story target; the empty collections.
- **Toks:** header menu option (N2).

## Known, not from Round 4
- `/search`: JS error "SearchForm is not defined" (an old theme script).
- Collection pages on the local preview: "Failed to fetch" from the minmaxify app (it wraps every request; Omnisend/Shop Pay refuse 127.0.0.1).
- Prices show in ₦ in automated checks (Shopify guesses the country); Julia sees £.

## Before sending to Julia
Use the preview link `https://thebabycotshop.myshopify.com/?preview_theme_id=187283800442`. It does not expire; `shopifypreview.com` share links expire after about 2 hours.

## Files changed (commits on `master`)
| Commit | Item | Files |
|---|---|---|
| 8961d18 | M1 PDP buttons | assets/bcs-global.css, sections/enquire-product.liquid, sections/main-product.liquid, snippets/buy-buttons.liquid, snippets/enquire-buttons.liquid |
| 758ccbc | M2 collections tiles | sections/collection-grid-with-button.liquid |
| 49097d1 | M1/M2 measured fixes | assets/bcs-global.css, sections/collection-grid-with-button.liquid |
| beadcaf | Collection pages end at pagination | templates/collection.json, collection.new.json, collection.notte-template.json, collection.rooms.json (flags only) |
| 6072b8f | M3 header | sections/bcs-header.liquid, sections/header-group.json (4 values only) |
| 5123890 | M4 vision-session bar | sections/design-prompt.liquid |
| 2b19bad | M5 similar products | assets/bcs-global.css, snippets/card-product.liquid |
| 5139e4f | Hearts hidden | config/settings_schema.json, snippets/bcs-product-card.liquid |
| eb1d328 | Sweep: old page buttons, Dawn .button | assets/bcs-global.css |
| ad16129 | Sweep: Harrods | snippets/bcs-base.liquid, sections/bcs-cta-banner.liquid, bcs-directions.liquid, bcs-ways-to-work.liquid |
| aa53e5d | Sweep: Signature | sections/signature-hero.liquid, signature-cta.liquid |
| 94f11c9, e8461dd | Sweep: registry | sections/baby-registry.liquid, shop-baby-registry.liquid |
| 1701f3d | Sweep: one-offs | assets/about.css, assets/bcs-global.css, sections/about-card.liquid, cta-section.liquid, hero-section.liquid, success-hero.liquid |
| e1d95c7 | "What we offer" on phones | assets/bcs-global.css |
| 4d82045 | Add to bag | locales/en.default.json, snippets/card-product.liquid, card-product-bolder.liquid, card-product-new.liquid, sections/main-product.liquid, enquire-product.liquid, main-product-sample.liquid, main-search.liquid, main-collection-product-grid.liquid, main-collection-product-grid-new.liquid, product-carousel.liquid, product-carousel-new.liquid, bestsellers-carousel-nottie.liquid |
| 6f08ac1 | New chapters prices | templates/index.json (1 value) |
| 30af523 | Live-domain links | new snippets/bcs-clean-html.liquid; snippets/expert-guid-card.liquid, product-media-gallery.liquid; sections/main-product.liquid, enquire-product.liquid, main-page.liquid, main-article.liquid, article-no-side.liquid, main-expert-guid.liquid, policy-inner.liquid, homepage-video.liquid, baby-registry.liquid, bcs-cta-banner.liquid, bcs-directions.liquid, bcs-ways-to-work.liquid, blog-section.liquid, collection-grid-with-button.liquid, cta-section.liquid, eventPage.liquid, gallery-section.liquid, signature-info-block.liquid, warranty-content.liquid; templates/page.trade-application.liquid |
| f4f44c5 | Our Story setting | config/settings_schema.json, sections/bcs-header.liquid, sections/bcs-footer.liquid |
| f2f5c8f | Chat bubble / footer | sections/bcs-footer.liquid |
| 2c7f56e | Banner shade 55% | sections/bcs-collection-header.liquid |
| 8cfabe3 | Mobile hero caption | sections/bcs-hero.liquid |

`bcs-global.css` changes were additions in the Dawn bridge (end of the file) only: card hover pill, PDP extras, Swym registry pill, `.slider_action` pill, Dawn `.button` colours, "Shop all" head link, "What we offer" stacking.
