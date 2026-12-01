# Round 3 fixes: status and handover (1 Dec 2026)

Status of the Round 3 client review (`ROUND-3-FIXES.md`, items R1–R21) for the Shopify theme in this repo.
Read `CLAUDE.md` first; its rules apply.

- **Shopify theme:** duplicate theme **"NEW BCS 02-11-26", #187283800442**, on `thebabycotshop.myshopify.com`. It's unpublished; never touch the live theme.
- **Pushed to that theme:** all work listed as done below.
- **Git:** `master`, one commit per item; local commits are ahead of `origin`, which hasn't been pushed to.

---

## 1. Summary

| Item | Status | Commit(s) |
|---|---|---|
| R2 Buttons (prototype pills + hovers) | Done, pushed | `02c90e9` |
| R17 Drawer buttons | Done, pushed | `13a305e` |
| R19 Interior Design page | Done, pushed; 2 client questions | `9286e12` |
| R4 Remove hover image swap / zoom | Done, pushed | `4f47bc3` |
| R20 First media image | Checked, no change needed | (in `4f47bc3` message) |
| R3 Card labels, "From £", Icons prices | Done, pushed | `076867c` |
| R16 New template on all collections | Done, pushed; admin tasks open | `60a2a8d`, `ee06d36`, `06ebf44` |
| R5 Typography | Done (via R2/R13/R16) | — |
| R6 + R8 Links | Done, pushed; 2 client questions, 1 admin fix | `fd9a263` |
| R9 Homepage Interior block | Done, pushed; photo waiting (R7) | `e00e822` |
| R13 Mobile hero | Done, pushed | `dd2c6d5` |
| R18 `/cart` page | Done, pushed; screenshots for Ezekiel's review | `30f0b98` |
| R21 Journal | Plan only (`docs/journal-plan.md`), waiting for approval | `e203c9d` |
| R7, R10, R12 | Waiting on James / Iuliia / Toks | — |
| R14, R15 | Re-check after publishing / fonts | — |

## 2. What was done, per item

### R2 Buttons
- **Decision:** buttons follow the **prototype pills** again; this replaces the 2px brand-guide buttons from Nov 11. CLAUDE.md "Brand" section updated.
- **`assets/bcs-global.css`, button tokens:** 51px high, padding 0 36px, 13px / 600 / caps / .06em (0.78px), pill radius, .3s colour-only transitions.
- **Variants:**
  - **Primary** (`.bcs-btn`, old `--dark`): #3B3838 fill; hover #F3EFEA fill, #3B3838 text and border.
  - **Outline** (`--secondary` / old `--outline-dark`): hover dark fill.
  - **Hero** (`--light` / `--outline-light`): 45px, and 44px with 11px type on mobile (set in `bcs-hero`).
  - **New `--compact`:** 47px / 11px, for the Interior cards.
  - **Selected state:** `aria-current` / `aria-pressed` / `.is-selected` = filled.
  - **`.bcs-link`:** the prototype text link (13px / 600, #3B3838, underline 6px below).
  - **Icon buttons:** heart / "+" / arrows / header ghost ring hovers.
- **Bug fixed:** `assets/base.css` had `button:hover { border: 0 }`, which wiped every border on hover. Removed; never re-add.
- **Old buttons mapped onto the pills** in the Dawn bridge at the end of `bcs-global.css`: `.btn-notte` (ENQUIRE), `.quick_add_btn` (View Product) and Dawn `.button`.
- **Side effects, all intended:** the newsletter and header search inputs use the same tokens, so they are 51px pills too. The category tile label was set back to the 10px eyebrow style.

### R17 Drawer
- **Buttons:** CHECKOUT and CONTINUE SHOPPING are pills, measured against the prototype bag.
- **Icon buttons:** close and quantity −/+ are 40px ghost circles with a 1px ring on hover. Nothing else changed.

### R19 Interior Design page
- **Buttons:** all pills; the service-card buttons are 47px (one was 60px).
- **Links:** seven content links pointed at `https://www.thebabycotshop.com/...` and are now relative. They're stored in `templates/page.interior-design-v2.json`.
- **Not changed:** hero and "approach" photos (the client decides) and `edit.thebabycotshop.com` (the client confirms).

### R4 + R20 + R3 Product cards (`snippets/bcs-product-card.liquid`)
- **R4:** no second image, no 1.03 zoom; hover is a soft shadow. The "Show second image on hover" setting is removed from the carousel, grid and collection sections; Shopify accepts the old stored values.
- **R20:** cards use `product.featured_image` (the first media). The product page gallery opens on media #1 too, checked on Balmoral, Cadogan and Tribeca.
- **R3 labels:**
  - "Add to bag" for simple products.
  - "Choose options" (Ezekiel's choice) for products with several variants or BCPO app options.
  - On touch screens: "+" circle vs a "Choose options" pill.
- **R3 prices:** "From £…" when the price varies or the product has options. The price style is the prototype's (Cormorant 22px / 300, 21px on mobile) on every card. The homepage Icons now show prices: `show_price: true` in `index.json`.
- **R16 addition:** products on the `enquire` product template show "Enquire", no price and no sold-out tag, as the old cards did.

### R16 Collections
All 127 collections use the new design. The old alternate templates are still assigned in admin, so they now hold the new sections:

| Template | Collections |
|---|---|
| `collection.json` | 83 |
| `collection.new.json` | 36 (cots, cribs, Moses baskets, lighting, blankets…); note from Toks, design prompt and FAQ kept below |
| `collection.rooms.json` (was `.liquid`) | Athens, Balmoral, Cadogan, Chelsea, Kensington, Regency, Tribeca |
| `collection.notte-template.json` (was `.liquid`) | Notte Fatata |

- **Pills:** "Category tab" blocks in `bcs-collection-main`, rendered by `snippets/bcs-collection-tabs.liquid`. Order: All, Cots & Cot Beds (`luxury-baby-cots`), Cribs (`baby-cribs-and-bassinets`), Moses Baskets (`luxury-moses-baskets`), Nursery Furniture (`all-furniture`, guessed), Bedding & Canopies (`baby-bedding-by-collection`, guessed), Blankets (`luxury-baby-blankets`).
  - A Shopify menu chosen in the section wins over the blocks.
  - A collection that isn't one of the tabs gets its own selected pill, scrolled into view.
- **SEO text:** new section **"BCS Collection text"** (`bcs-collection-description`) shows the description under the grid, with "Read more".
- **Banner line:** the `custom.banner_text` metafield if set, else the default line.
- **Default sort:** `/collections/all` is a real collection in admin (Name A–Z); set it to Featured there.

### R6 + R8 Links
- **Hero:** "Shop cots" → `/collections/luxury-baby-cots` on all 3 slides. "Book a design consultation" → relative `/pages/luxury-nursery-interior-design`.
- **Homepage:** "Our story, your next chapter" → `/pages/about-us`, same as the header, until the client decides. The Interior block button → the Interior page.
- **New `snippets/bcs-url.liquid`:** makes links to the store's own domain relative and strips a leading `%20`. Used for header mega-menu and footer menu links. Collection descriptions get the same clean-up (fixes the Balmoral product links and the `%20` link).
- **Wishlist icon:** hidden until the header's "Wishlist link" is set.
- **Still `#`:** footer "Personalisation" comes from James's admin menu "services" (suggested: `/pages/custom-made-orders`).

### R9 Homepage Interior block (`bcs-banner` in `index.json`)
Prototype values, measured:
- eyebrow "Interior design service" (#7A5B50);
- heading "Your dream nursery, / from first sketch to final cushion" and text in **#3B3838**, full copy;
- "Book a consultation" → `/pages/luxury-nursery-interior-design#book`.

The photo is still `mother-and-baby.jpg` (also hero slide 2) until James supplies a new one.

### R13 Mobile hero (`sections/bcs-hero.liquid`)
- **Caption:** it's a `<p>`, and Dawn's `p { font-size: 14px }` under 950px made it 4–5 lines on the dots. It now inherits the bar's 8px: two lines at the prototype's positions (checked at 360, 390 and 430).
- **"Discover below" on mobile:** it moved above the caption, clear of the chat bubble. The bubble is **Chatwoot** (`chatwoot.thebabycotshop.com`), an external widget.

### R18 `/cart` (new `sections/bcs-main-cart.liquid`, `templates/cart.json`)
- **Look:** styled like the drawer. Two columns on desktop, one on mobile.
- **Behaviour:** quantity and remove go through `window.updateCart()`, then the section re-renders via the Section Rendering API. Without JS, the form posts to `/cart`.
- **Fixed:**
  - CHECKOUT no longer greyed out;
  - tidy "Add a note to your order";
  - no price/× collision, green link or stray "Loading…";
  - terms link no longer default blue on mobile;
  - empty bag shows one button and no £0 checkout;
  - stock-limit message.
- **T&C tick:** kept (legal). Pressing Checkout without it shows a message and focuses the box.
- **Old sections:** Dawn `main-cart-*` stays in the theme, unused.

### R21 Journal (plan only)
`docs/journal-plan.md`. Decisions D1–D6 are open; build nothing until Ezekiel approves.
- **Measured:** 407 visible articles (292 / 51 / 45 / 19 across `nursery-blog`, `advice-to-mum`, `events`, `coffeewith`). 406 have a featured image; 158 link to products in their text.
- **Recommendation:** a merged `/pages/journal`. Liquid `concat` + `sort: 'published_at'` over the first 50 of each blog was verified to work. "Load more" merges the blogs' pages in the browser.
- **URLs:** every `/blogs/...` URL is kept.

## 3. Open questions

**For Ezekiel**
- R21 decisions D1–D6 (see `docs/journal-plan.md` §6).
- T&C: the drawer has no tick, so most customers check out without it. Keep it on `/cart` only, or add it to the drawer?
- Review the R18 cart screenshots before they go to the client.

**For the client**
- Our Story: `/pages/about-us` (header) or `/pages/welcome-to-baby-luxury` (footer menu)?
- Interior "Find out more" → `edit.thebabycotshop.com`: intended?
- Interior page photos (R19): keep the current ones or use the prototype's?
- Pills: confirm Nursery Furniture = `all-furniture` and Bedding & Canopies = `baby-bedding-by-collection`; add Lighting?
- Wishlist: an app or a custom build? (The icon is hidden until then.)

**Waiting on**
- **R7, James:** 3 hero images (2400px+, plus mobile versions) and a separate Interior block photo, none reused in the Instagram strip.
- **R10, Iuliia:** the "New in" collection, then link the product rail and "Discover new arrivals".
- **R12, Toks:** intro copy.
- **R15:** Ametis + Avenir Roman web-font files and licences.
- **R14:** Lighthouse and console on the published theme.

**Shopify admin**
- "All" collection sort → Featured.
- Footer "services" menu: Personalisation `#` → a real page.
- Optional: `custom.banner_text` metafield for collections.
- Optional: a "Shop categories" menu (otherwise the tab blocks are used).

## 4. How to work safely here (lessons from this round)

- **James edits the theme in the customizer at the same time.** His work lives in `templates/*.json`, `sections/*.json` (header/footer groups) and `config/settings_data.json`. Those files are usually uncommitted in the working copy; never commit them wholesale.
- **Code push, always this form:**
  `shopify theme push --store thebabycotshop.myshopify.com --theme 187283800442 --nodelete --ignore "templates/*.json" --ignore "sections/*.json" --ignore "config/settings_data.json"`
- **Changing a value in one of James's JSON files:**
  1. Pull his current file into a scratch folder.
  2. Re-apply only your values.
  3. Validate the JSON and diff it against his version.
  4. Write it, and push only that file with `--only` straight away.
  5. To commit only your lines, build a blob from `HEAD` with the same edit (`git hash-object -w` + `git update-index --cacheinfo`).
- **Never open a file for writing before the new content is built and validated.** A script did this once and emptied `index.json`. It was recovered from the dev theme (`shopify theme pull --theme <dev id> --only templates/index.json`).
- **Full theme pulls overwrite local code** with whatever is on the theme. Code is now pushed, so a full pull is safe again, but prefer pulling only the JSON files.
- **Replacing a `.liquid` template with `.json` of the same name:** the `.liquid` must be deleted on the theme first. Shopify uploads before it deletes, so push the JSON again after the delete.
- **Dawn rules that bite:**
  - `p { font-size: 14px }` under 950px;
  - `div:empty { display: none }`;
  - `button span { color: white }`;
  - section CSS loads before `bcs-global.css`, so section rules need extra specificity;
  - theme check limits: max 40 settings, section name ≤ 25 characters, range settings ≥ 3 steps, Liquid complexity.
- **Preview:**
  - Every collection template: `/collections/<handle>?view=<suffix>`.
  - Prices show in NGN locally because of Shopify Markets (location).
  - Omnisend, Shop and Chatwoot errors on localhost are expected.
