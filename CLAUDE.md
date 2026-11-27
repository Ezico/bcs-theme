# The Baby Cot Shop: Shopify theme (duplicate of the modified Dawn theme)

Goal: make thebabycotshop.com on Shopify look and behave exactly like the prototype
(https://babycotshop-prototype-aleksei-kirdiaev.vercel.app/). Work section by section.
Owner: Ezekiel (expert in Next.js and vanilla JS, does not know Vue).

## Safety rules
- Work ONLY on the duplicate theme "NEW BCS 02-11-26". Never push to the live theme.
- Preview with `shopify theme dev --store <store>.myshopify.com`. Do not run `shopify theme push` without being asked.
- Never ask for or write API keys, tokens or passwords. Never put secrets in theme files.
- Commit to Git in small steps so every change can be reviewed and undone.

## How we build
- Everything must be editable in the theme customizer (text, images, links, spacing, colours).
- Menu links stay dummy (placeholder) until menu data is wired in.
- Use the global classes in `assets/bcs-global.css`; do not write one-off copies of buttons, headings or eyebrows.
  `bcs-global.css` is edited by Ezekiel too: read the current file first, never overwrite it wholesale, change only what is needed and say what you changed.
- Match the prototype by MEASURING it (computed sizes, colours, spacing), not by guessing.
- Dawn sets html font-size 62.5%: use px / clamp() / em, never rem.
- All custom classes are prefixed `bcs-`. Section CSS goes in `{% stylesheet %}`, JS in `{% javascript %}` (no Liquid inside either).
- Section CSS loads BEFORE the global CSS in this theme, so give section rules enough specificity (e.g. `bcs-hero.bcs-hero > .bcs-hero__slides`). A global `.bcs-hero > *` rule once collapsed the hero image and bottom bar; it is now named `.bcs-herobase`. Avoid global rules that target generic children.

## Brand
- Colours: bg #F3EFEA, text #3B3838, blush #F7EDEA (blush text #7A5B50). Guide colours: Slate #666666, Beige #F3EFEA, Taupe #C0B6AB, Dusty Rose #BDA399, White. Editable in Theme settings > "BCS brand"; `snippets/bcs-brand-vars.liquid` writes them to :root.
- Fonts: Cormorant Garamond (headings, weight 300), Avenir with Nunito as the loaded fallback (body). Loaded by `bcs-brand-vars`.
- Buttons are the PROTOTYPE PILLS everywhere (client decision 26 Nov 2026, Round 3 R2; this replaces the 2px brand-guide buttons of 11 Nov). All in `bcs-global.css` section 6:
  `.bcs-btn` primary: 51px pill, #3B3838 fill, white text; hover #F3EFEA fill, #3B3838 text + border. `.bcs-btn--secondary` (= old `--outline-dark`) outline: transparent, #3B3838 text + 1px border; hover #3B3838 fill, white text. `.bcs-btn--light` / `--outline-light` hero: 45px (44px / 11px on mobile, set in bcs-hero). `.bcs-btn--compact`: Interior card buttons, 47px / 11px. Selected (`aria-current="page"`, `aria-pressed="true"`, `.is-selected`) = filled.
  Type 13px / 600 / caps / .06em (0.78px), padding 0 36px, colour-only change in .3s, hover only inside `@media (hover: hover)`, no `:active` colour change, keyboard focus ring 2px #3B3838 3px away. `.bcs-btn--dark` = primary (old name). `.bcs-btn--wrap` lets a long label wrap (51px minimum).
  `.bcs-link` = prototype text link (13px / 600 / .06em, #3B3838, underline 6px below, no hover change). Icon buttons `.bcs-icon-btn` 40px circles: `--light` (heart) / `--dark` ("+") hover beige + 1px dark border, `--outline` (carousel arrows) hover dark fill, plain = header ghost with a 1px ring on hover.
  `assets/base.css` used to have `button:hover { border: 0 }`, which wiped every button border on hover: removed, never re-add. Old card buttons (`button.btn-notte` ENQUIRE, `button.quick_add_btn`) and Dawn `.button` are mapped onto the pills in the Dawn bridge at the end of `bcs-global.css`.

## Cart
- The cart drawer (`sections/bcs-cart-drawer.liquid`, in `sections/header-group.json`) is driven by the global `window.updateCart()`; it queues requests and supports add/change/update/clear/cart/open/close, fires `cart:updated`, `cart:error`, `cart:open`, `cart:close`, and intercepts forms posting to /cart/add. Always add to cart through it.
- Fixed: the cart icon used to open /cart because `assets/app.js` replaced `window.updateCart` with a version polling `/?view=cart` every 5s, so the drawer's API never installed. That override and the polling are gone; the drawer refreshes after every change and once when the tab becomes visible again. Never re-add polling or another `window.updateCart`.
- Dawn gotchas the drawer/header now guard against: `div:empty { display: none }`, `button span { color: white }`, header-group sections forced to `z-index: 4` (use `#shopify-section-{{ section.id }}` rules), and `assets/contact.css` (global h2/h3 overrides, only loaded by contact-form now).

## Status
Built (sections/): announcement bar, header, cart drawer, hero, statement, category tiles, product carousel ("The Icons"), banner (split, interior design), collection grid, trust badges (= "Luxury & safety" split panel + badge row), product grid ("New chapters", 4-col), boutiques (Chelsea + Harrods note), press strip, Instagram grid, newsletter, footer (`sections/bcs-footer.liquid`, used in `sections/footer-group.json`; the old Dawn `footer.liquid` is kept but unused). Header, mega menu, mobile menu, announcement bar and cart drawer are measured against the prototype. Snippets: bcs-image, bcs-product-card (heart = localStorage `bcs-wishlist` until the real wishlist; quick add posts to /cart/add), bcs-cart-icon, bcs-brand-vars. `templates/index.json` stacks all 11 homepage sections in the prototype's order.
Homepage sections from the product carousel down are measured against the prototype at 1440px and 390px (section heights match exactly).
Global helpers added for this: `.bcs-section-pad` (--pt/--pb, scales 90 -> 65 -> 55 like the prototype), `.bcs-link--strong` (prototype head link), `.bcs-btn--outline-dark`, `.bcs-icon-btn` (+ `--light`, `--dark`, `--outline`).Other `bcs-*` sections in this theme (bcs-base, collage-cta, contact-strip, cta-banner, design-cards, directions, gallery, partnerships, press-logos, project-slider, split-feature, trust-bar, ways-to-work) were not built in this workstream: read them before changing, do not delete them.
Interior Design page: built in `templates/page.interior-design-v2.json` (not `page.interior-design.json`: a `page.interior-design.liquid` already exists). New reusable sections: bcs-trust-strip, bcs-intro, bcs-split-panel, bcs-service-cards, bcs-checklist, bcs-steps, bcs-project-gallery (dialog lightbox), bcs-partners-studio, bcs-faq, bcs-enquiry-form (Shopify contact form), bcs-cta-band; bcs-hero gained screen-height / top-shade / stacked-buttons options. In-page anchors use the section "Anchor ID" setting + global `.bcs-anchor`; links point at `/pages/luxury-nursery-interior-design#book` etc. Inventory: `docs/interior-design-inventory.md`.
Collection page (default `templates/collection.json`, used by every basic collection; custom collection templates only when a collection needs a different layout): `bcs-collection-header` (banner) + `bcs-collection-main` (menu-driven category tabs, sticky toolbar, native `collection.filters` in a `<dialog>` drawer applied live via the Section Rendering API, prototype's 5 sorts, column switch, promo tile block + snippet `bcs-collection-promo`, "Discover more" load more that keeps rows full, empty state). Cards use `bcs-product-card` with `style: 'shop'`. Wishlist API: `window.bcsWishlist` (get/has/toggle/set/sync; key `bcs-wishlist`; events `wishlist:updated` + `wishlist:change`). Decisions + measurements: `docs/collection-inventory.md`. Wishlist page (`/pages/wishlist`) not built yet.
Prototype pages that are actually built: Home, Interior Design (/interior-design), Shop (/shop, All Nursery with category/search/sort/wishlist filters). Everything else in the prototype is a "coming soon" placeholder.

## Open items
- SECURITY: `assets/app.js` `updateUser()` fetches a Shopify Admin API key from bcs-auth.onrender.com and calls the Admin API from the browser with it in the URL, exposing it to every visitor. Needs Ezekiel's decision (rotate the key, move the account-update flow server-side or to Shopify's customer account features).
- Wishlist not built (header has only a link field). Real menus not wired. Product page has no prototype reference.
- Sections not yet measured against the prototype use best-guess copy, spacing and column counts.
- Older `bcs-base` sections (`bcs-cta-banner`, `bcs-collage-cta`; Harrods page) still use their own button styles, not the guide.
