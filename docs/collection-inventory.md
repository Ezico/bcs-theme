# Collection page inventory (prototype `/shop`, "All Nursery")

Measured 15 Nov 2026 with headless Chrome on https://babycotshop-prototype-aleksei-kirdiaev.vercel.app/shop at 1440x900 and 390x844 (computed styles), plus the prototype's JS bundle for the behaviour rules.
The store was checked on `shopify theme dev` (127.0.0.1:9292).

Container padding throughout: **60.48px** at 1440 (the same 4.2vw gutter as the homepage) and **20px** at 390. `.shop-content` max-width 1728px.
Colours: text #3B3838, line rgb(129,124,121), image bg #F7F5F2, progress track #F3EFEA, progress fill #C0B6A8.

---

## 1. Sections, in order

| # | Block | What it holds |
|---|---|---|
| 1 | **Catalog hero** (image banner) | Full-bleed image (`banner-wide.jpg`, cover, centred) + left-to-right dark scrim. Overlaid top-left: breadcrumb (Home / Shop / *Category*), eyebrow "Thoughtfully made. Forever treasured.", H1 (category name or "All Nursery"), one-line description (per category, see §3). **No product count here.** |
| 2 | **Category tabs** | Row of pills: "All 42", "Cots & Cot Beds 7", Cribs, Moses Baskets, Nursery Furniture, Bedding & Canopies, Blankets, Lighting. Count in a small `<small>`. Active = filled dark; the rest = outline. Scrolls sideways (scrollbar hidden), bottom border. |
| 3 | **Toolbar** (sticky under the header) | "Filter" outline pill with a 3-line icon (shows "(n)" when filters are on), result count "42 pieces" (`aria-live`), column toggles (desktop 2/3/4, mobile 1/2), "Sort by" select. Bottom border. |
| 4 | **Active filter chips** (only when filtered) | One outline pill per active filter with an ×, then a "Clear all" text link. |
| 5 | **Product grid** | 3 columns desktop (switchable 2/4), 2 mobile (switchable 1). 4:5 cards. |
| 6 | **Editorial tile** inside the grid | After the 2nd row: photo + bottom scrim, eyebrow "A little guidance, a little magic", H2 "Need help designing / your nursery?", text link "Let's dream together ↗" → /interior-design. Spans 2 columns (full row on mobile). Only on the unfiltered "All" view with 6+ products. |
| 7 | **Pagination** ("load more") | "You've viewed 10 of 42 pieces", thin progress bar, outline button "Discover more pieces +". |
| 8 | **Empty state** (replaces 5–7) | BCS monogram, H2 "A little more room to dream", copy, outline button "Explore all nursery". |
| 9 | **Filter drawer** (overlay) | "Refine your collection": Category, Price, Availability, Brand, Colour checkboxes; sticky footer "View 42 pieces" + "Clear all filters". |
| 10 | **Quick view modal** (overlay) | "A closer look": gallery + thumbnails, category eyebrow, name, price, description, "Add to bag", "View on thebabycotshop.com ↗". |

There is **no search field on the page** and **no SEO text / bottom banner**. Search comes from the header search overlay, which goes to `/shop?q=…`.

---

## 2. Measurements (computed)

### Catalog hero
| | 1440 | 390 |
|---|---|---|
| Height | **340px** | **310px** |
| Scrim (`::after`) | `linear-gradient(to right, rgba(28,24,22,.66), rgba(28,24,22,.64) 70%, rgba(28,24,22,.3))` | same |
| Copy box | absolute, top 28px, left/right = gutter | top 22px |
| Breadcrumb | 10px / 15px, weight 300, gap 12px, margin-bottom 42px, white | 9px / 13.5px, gap 9px, mb 38px |
| Eyebrow | 9px, weight 400, letter-spacing 1.98px (.22em), caps, mb 12px | 7.5px, .22em |
| H1 | Cormorant 300, **68px** / 72.76px (1.07) | **48px** / 51.36px |
| Description | 13px / 24.05px (1.85), weight 300, max-width 550px, mt 20px | 12px / 21.6px, mt 17px |

### Category tabs
| | 1440 | 390 |
|---|---|---|
| Row | padding 16px + gutter, gap 12px, 84px high, `overflow-x:auto`, scrollbar hidden, border-bottom 1px rgb(129,124,121) | padding 16px 20px, same |
| Pill | 51px high, padding 16px 36px, 13px / 600 / .06em caps, radius 9999px | same |
| Active | bg #3B3838, white text | |
| Inactive | transparent, 1px #3B3838 border | |
| Count `<small>` | 8px, weight 600, gap 10px after the label | |

> Brand-guide rule applies: these become **guide buttons** (48px, 2px corners, 14px caps, .15em). Active = `.bcs-btn` primary, inactive = `.bcs-btn--secondary`. The pill shape and 13px type are not copied.

### Toolbar
| | 1440 | 390 |
|---|---|---|
| Bar | sticky, `top:104px` (= header height), z-index 10, bg rgba(255,255,255,.98), padding 15px + gutter, gap 30px, min-height 70px (83px actual), border-bottom 1px | sticky `top:76px`, padding 10px 20px, gap 8px, **wraps to 2 rows** (121px) |
| Filter button | outline pill 52px, padding 16px 36px, 13px caps, icon 18px | same |
| Result count | 11px / 20.35px, weight 300, fills the free space | 9px |
| Column toggles | 40px round icon buttons, gap 12px, active = dark fill; icons = 4x14px bars, 3px gap | mobile set (1/2) only |
| Sort | label "Sort by" 10px + select 178x40, padding 0 40px 0 20px, 12px/600 caps, 1px rgb(129,124,121) border, pill, custom chevron | label hidden, select 130x40, padding 0 28px 0 12px, on the 2nd row |

### Active filter chips
1440: row gap 10px, margin-bottom 30px; chip = outline pill 51px, 12px caps, × icon 12px; "Clear all" = text link 12px caps. 390: gap 7px, mb 22px, wraps.

### Product grid and card
| | 1440 (3 cols) | 390 (2 cols) |
|---|---|---|
| Content padding | 35px top, 50px bottom, gutter sides | 25px / 35px |
| Grid gap | **40px row / 25px column** (all densities) | **28px / 15px** |
| Columns | 423px each (2 cols: 647px, 4 cols: 311px) | 167.5px (1 col: 350px) |
| Image box | **4:5**, radius **15px**, bg #F7F5F2, overflow hidden | same |
| Image hover | both images scale 1.03, 2nd image fades in (opacity .7s, transform .7s) | n/a (touch) |
| Wishlist heart | 40px white circle, top/right 10px, 21px icon; saved = bg #F3EFEA, heart fill #D0B5AA | same |
| Quick add | "Add to bag" dark pill, bottom 16px, centred, fades/slides in on hover (.3s); disabled + "Sold out" when unavailable | "+" 40px dark circle bottom-right 10px on touch screens |
| Info | padding-top 18px | 13px |
| Name | 10px / 18px, weight 400, .18em caps, min-height 36px (2 lines) | 9px / 16.2px, .15em, min-height 40px |
| Price | **Cormorant 300, 22px / 33px, .05em**, margin-top 5px; "From £x" when prices vary | 21px / 31.5px |

> Differs from the homepage card (`snippets/bcs-product-card.liquid`): radius 15 vs 10, price 22px Cormorant vs 13px Avenir, info spacing. See D7.

### Editorial tile
1440: spans 2 columns (871x621), radius 10px, bottom-to-top scrim `rgba(28,24,22,.68) → .64 at 65% → transparent`; copy padding 40px, max ~494px wide; eyebrow 10px .22em; H2 Cormorant 300 46px / 49.22px, mt 12px mb 22px; link 13px caps white.
390: full row (`1 / -1`), 350x330 (min-height 330px), padding 30px, eyebrow 8px, H2 36px / 38.52px.

### Pagination
1440: padding 65px top 25px bottom, centred; text 11px / 20.35px; progress bar 240x2px, radius 9999px, track #F3EFEA, fill #C0B6A8, margin 18px 0 28px; button outline 51px "Discover more pieces" + 15px plus icon.
390: padding 45px / 15px, text 10px.

### Empty state
1440: flex column, centred, padding 70px 0, gap 24px; monogram 58x70; H2 Cormorant 300 36px / 38.52px; text 13px / 24.05px, max-width 480px; outline button.
390: H2 33px / 35.31px, text 12px / 22.2px.

### Filter drawer
| | 1440 | 390 |
|---|---|---|
| Overlay | fixed, backdrop rgba(59,56,56,.45), page scroll locked, Esc closes, focus trapped | |
| Panel | **500px**, full height, white, right edge | **full width** |
| Heading | sticky, padding 23px 30px, border-bottom 1px; H2 Cormorant 300 29px; 40px close button | padding 18px 20px, H2 26px |
| Body | padding 30px | 24px 20px |
| Fieldset | padding-bottom 25px, margin-bottom 28px, border-bottom 1px | |
| Legend | 11px / 16.5px, .16em caps, mb 20px | |
| Checkbox row | 12px / 18px, gap 12px, 13px vertical margin; 16px box, radius 5px, accent #4C665A | |
| Footer | sticky bottom, border-top 1px, padding 20px 0 30px, gap 18px; "View n pieces" full-width primary + "Clear all filters" link | |

---

## 3. Behaviour (from the prototype's code)

**URL params (one app page):** `category` (repeatable), `price` (`under250`, `250to1000`, `1000to3000`, `3000plus`), `stock=in-stock`, `brand` (`bcs` / `other`), `colour` (repeatable), `q`, `wishlist=true`, `sort`. Changes push a new URL without scrolling to the top.

- **Category tab:** replaces every `category` value with the one clicked; "All" removes them all. When exactly one category is active, H1 = category name, breadcrumb gets a 3rd crumb and the description changes:
  - Cots: "A beautiful first bed, for little dreams and years of memories."
  - Cribs: "A gentle beginning, nestled in comfort and timeless detail."
  - Moses baskets: "A cosy little nest to keep your newest arrival close."
  - Furniture: "Thoughtfully crafted pieces for the everyday moments you will treasure."
  - Bedding: "Soft layers and delicate details for the sweetest dreams."
  - Blankets: "A little warmth, a little comfort, a keepsake to hold close."
  - Lighting: "A soft glow and a touch of magic, from playtime to goodnight."
- **Filter drawer:** each checkbox applies **immediately** (the URL and the "View n pieces" count update live); the footer button only closes. Within a group = OR, across groups = AND. "Clear all filters" keeps `sort`. Tested: Cots + In stock → `?category=cots&stock=in-stock`, "View 7 pieces", button "Filter (2)", chips "Cots & Cot Beds ×", "In stock ×", "Clear all".
- **Search `q`:** matches the title + description text (case-insensitive) across all products. It shows as a chip "Search: balmoral". There is no input on the page; the header search sends you here.
- **Sort** (in this order): Featured (default), Newest, Price: low to high, Price: high to low, Name A–Z. Adds `&sort=` and keeps the filters.
- **Combining:** everything combines; the count, chips, H1 and pagination all follow.
- **Page size / load more:** unfiltered "All" with 6+ results shows `4 rows × columns − 2` products (10 at 3 cols, 14 at 4, 6 at 2) plus the editorial tile, so every row is full. Any filter: 12 per page, no tile. "Discover more pieces" adds one more block (10 → 22 at 3 cols); the counter and bar update; the button hides at the end. The page number is not in the URL and resets when filters change.
- **Column toggles:** layout only, kept in memory (reset on reload), not in the URL.
- **Wishlist heart:** toggles saved / not saved, `aria-pressed`, label "Save X to wishlist" / "Remove X from wishlist", and the header heart count. It is **React state only: no localStorage, so it is lost on reload**. `/shop?wishlist=true` (the header heart link): H1 "Your little loves", description "The pieces you love, kept together for a beautiful beginning.", chip "Wishlist".
- **Empty state copy:** "We couldn't find a piece with those details. Try a different search or gently clear your filters." With `wishlist=true`: "Tap a heart on any piece to save it here." The button "Explore all nursery" clears the filters (keeps sort).
- **Card clicks:** the image and the name open the **quick view modal**, not a product page (the prototype has no product page). "Add to bag" adds the first variant and opens the bag.
- **Title tag:** "{H1} — The Baby Cot Shop".

## 4. Mobile (390)

- **Category tabs:** one horizontal scroll row (1632px of content in 390), scrollbar hidden, no snap, no dropdown.
- **Toolbar:** wraps to 2 rows. Row 1 is Filter, the count and the 1/2 column toggle; row 2 is the sort select ("Sort by" label hidden). It stays sticky under the 76px header.
- **Filter drawer:** full screen, same content.
- **Grid:** 2 columns by default (1 optional), gap 28/15. The editorial tile spans the full row. Quick add is the "+" circle.
- **Hero:** 310px; the H1 drops to 48px.

---

## 5. What the store has today

**Templates** (theme files; which collection uses which is set in admin):

| Collection | Template it renders with today | Products* | Sold out |
|---|---|---|---|
| `/collections/all` | `collection.json` (Dawn banner + grid, 12/page, vertical filters) | 250+ | 77 of the first 250 |
| luxury-baby-cots, baby-cribs-and-bassinets, luxury-moses-baskets, lighting | `collection.new.json` (`-new` banner/grid, collection panel, note from Toks, design prompt, FAQ) | 13 / 11 / 19 / 12 | 4 / 1 / 3 / 5 |
| balmoral, cadogan (collection pages) | old Liquid template (`collection.rooms.liquid`) | 10 / 12 | 0 |
| notte-fatata | `collection.notte-template.liquid` | 85 | **84** |

\*From `/products.json`.

**Collections that don't exist (or are empty):** nursery-furniture, furniture, baby-furniture, bedding, baby-bedding, luxury-baby-linens, canopies, blankets, baby-blankets, new-in, new-arrivals.
In the link map, "Nursery Furniture" and "Bedding & Canopies" point to **pages** (`/pages/baby`, `/pages/luxury-baby-linens`), not collections.

**Search & Discovery filters already configured:** metafield filters only: `custom.category`, `custom.gender`, `colour.swatch`, `custom.product-size`, `custom.type`, `custom.product-style`, `custom.material`, `custom.types`. Different collections show different subsets.
**Not configured:** Price, Availability, Vendor.

**Vendors:** 36 on `/all`, most of them supplier codes (LL004, C&S50, SF14, …) plus "The Baby Cot Shop, Chelsea".

**Product images:** most products have a 2nd image for the hover swap (206 of the first 250).

**Header search:** already posts to `/search` (`routes.search_url`). `search.json` exists.

---

## 6. Prototype → Shopify mapping

| Prototype feature | Shopify way | Notes |
|---|---|---|
| Catalog hero (image, scrim, breadcrumb, eyebrow, H1, description) | `bcs-collection-header`: image = `collection.image`, falling back to a section image setting; H1 = `collection.title`; description = `collection.description`, falling back to a setting; eyebrow, scrim strength, heights (340/310) and paddings are settings | Breadcrumb: Home / Shop (→ `/collections/all`) / collection title |
| Category tabs with counts | Plain `<a>` links built from a **Shopify menu** setting (`link_list`), each with `collection.products_count` when the link points to a collection. Current one highlighted (`aria-current="page"`). "All" → `/collections/all` | **D1**: menu needs creating in admin (e.g. "Shop categories"). Furniture/Bedding are pages, Blankets doesn't exist |
| Sort | `collection.sort_options` in a `<select name="sort_by">` inside a GET form (submits on change; JS refreshes the grid via the Section Rendering API, falling back to a page reload). Labels come from Shopify unless overridden. Mapping: Featured = `manual`, Newest = `created-descending`, Price low→high = `price-ascending`, high→low = `price-descending`, Name A–Z = `title-ascending` | Shopify also offers Best selling, Name Z–A, Oldest; **D5** |
| Filters drawer | `collection.filters` rendered as checkbox groups in the drawer (`filter.v.availability`, `filter.v.price.gte/lte`, `filter.p.vendor`, `filter.p.m.*`). Live update via the Section Rendering API, "View n pieces" from `results_count`, active-filter chips from `filter.active_values` (`url_to_remove`), "Clear all" = `collection.url` + `sort_by` | **D2**: which filters; admin set-up list in §7 |
| Category filter in the drawer | The `custom.category` metafield filter, which already exists | Its values are the store's categories (Armoires, Baby Cribs …), not the prototype's 7 |
| Price buckets (Under £250 …) | Shopify's price filter is a range (`gte`/`lte`). Buckets can be links with fixed ranges, but only **one** range at a time (no OR between buckets) | **D3** |
| Brand (The Baby Cot Shop / Other designers) | Vendor filter shows all ~36 vendor codes | **D4**: drop, or tag products / add a metafield "Designer: BCS / Other" |
| Search within the page | (b) No field on the page (the prototype has none). Header search → `/search?q=` (already wired). Later, style `/search` with the same grid | Recommend (b); **D6** |
| Wishlist filter (`?wishlist=true`, "Your little loves") | Hearts → `window.bcsWishlist` (get/toggle/has, fires `wishlist:updated`, keeps the existing localStorage key `bcs-wishlist` of handles, so homepage hearts carry over). The "saved" view needs a place to live | **D8** |
| Product count ("42 pieces", `aria-live`) | `collection.products_count` (already the filtered count when filters are on); `collection.all_products_count` for the tab counts | Word "pieces" is a setting |
| Column toggles (2/3/4, mobile 1/2) | Client-side class swap, remembered in localStorage (`bcs-grid-cols`). Defaults are settings (desktop 3, mobile 2) | |
| Grid, card, 4:5, hover 2nd image, sold-out | `bcs-product-card` snippet with a shop variant (D7). Sold-out: the card already shows a "Sold out" tag and hides quick add. Section setting "Hide sold-out products" off by default (filters then work properly; Availability filter covers it) | |
| Editorial tile | A block ("Promo tile": image, eyebrow, heading, link text, URL, position = after row N). Shown on page 1, with no filters active, when there are 6+ products | Customizer-editable; can be removed |
| Pagination "Discover more pieces" | `{% paginate collection.products by 12 %}`. JS "load more" fetches `?page=n&section_id=…` and appends the cards; progress "You've viewed X of Y"; plain next-page link without JS. With the tile on page 1, 10 cards show first and 2 are held back, so every row is full (10 → 22 → 34, same as the prototype at 3 columns); 12 works for 2, 3 and 4 columns | Per-page is a setting |
| Empty state | `results_count == 0`: monogram, heading, copy, "Explore all nursery" → `collection.url` (clears filters). Copy in settings | Also the empty-collection case |
| Quick view modal | Not built by default; the card links to the real product page | **D9** |
| Add to bag | Existing card form → `/cart/add` → caught by `window.updateCart()` / cart drawer | Options products link to the product page (as now) |
| Title | `{{ collection.title }} — The Baby Cot Shop` is the theme's `<title>` logic (no change) | |
| `/collections/all` as "All Nursery" | Collection title is "Products" by default; header section gets a "Title override for /collections/all" setting = "All Nursery" | **D10** |

---

## 7. Decisions for you (DECIDE)

- **D1, category tabs source and the 3 missing categories.**
  - Recommend: tabs come from a Shopify menu you create ("Shop categories"), so the client edits them in Navigation.
  - Furniture and Bedding currently point to pages: a tab linking to a page drops you out of the collection layout.
  - Options: (a) keep them as page links; (b) create real collections "Nursery Furniture", "Bedding & Canopies" and "Blankets" in admin (automated collections by product type or tag would fill them); (c) hide those tabs until the collections exist.
  - Recommend (b), with (c) until done.
- **D2, filters in the drawer.** The prototype has Category, Price, Availability, Brand and Colour.
  - Recommend: Availability, Price, Category (`custom.category`) and Colour (`colour.swatch`), plus whatever metafield filters the client already set up (gender, style, material…). The drawer simply renders whatever Search & Discovery provides, in admin order.
  - Admin to do: in Search & Discovery → Filters, add **Availability** and **Price**.
- **D3, price buckets.**
  - (a) Shopify's native min/max price inputs (any range).
  - (b) Prototype-style bucket checkboxes, but only one bucket at a time (radio-like).
  - Recommend (b) for the look, with the buckets as settings.
- **D4, Brand.** The vendor field holds supplier codes, so "The Baby Cot Shop / Other designers" can't be built natively.
  - Recommend: drop it now. If wanted later, add a product metafield "Designer" and expose it as a filter.
- **D5, sort options.**
  - Recommend: show only the prototype's 5 (Featured, Newest, Price low→high, Price high→low, Name A–Z) with the prototype labels, and hide Best selling, Name Z–A and Oldest. A checkbox can bring back the full Shopify list.
- **D6, search.**
  - Recommend (b): no search box on collection pages; the header search goes to `/search` as it does now. Styling `/search` like this page can be a follow-up task.
  - Option (a), a client-side "filter loaded products" box, would only search the 12 loaded products.
- **D7, product card.** The shop card differs from the homepage card (radius 15 vs 10, price Cormorant 22px vs Avenir 13px, info spacing).
  - Plan: add a `style: 'shop'` parameter that adds `.bcs-card--shop`. The homepage carousels are unchanged.
  - Plus: `window.bcsWishlist` replaces the snippet's inline wishlist script. Same storage key, same `wishlist:change` event kept, `wishlist:updated` added.
  - OK?
- **D8, wishlist view ("Your little loves").**
  - (a) A filter on the collection page: it only sees the products loaded on that page and in that collection, so it's wrong for anything on later pages or in other collections.
  - (b) A dedicated page template `page.wishlist.json` at e.g. `/pages/wishlist`. It reads the saved handles and fetches each product card via `/products/{handle}?section_id=…` (no app, no key). It uses the same grid, H1 "Your little loves", and the empty copy "Tap a heart on any piece to save it here.".
  - Recommend (b), built after the collection page. The header heart then points to `/pages/wishlist` (that also settles the link-map decision on the header wishlist icon). No "Wishlist" chip on collection pages.
- **D9, quick view modal.**
  - Recommend: no quick view; image and name go to the real product page (the prototype only has quick view because it has no product pages).
  - Can be added later with the Section Rendering API if the client wants it.
- **D10, template assignment and `/collections/all`.**
  - `collection.json` (default, used by `/all`) and `collection.new.json` (the 4 category collections, with the collection panel, note from Toks, design prompt and FAQ below the grid) both already exist and hold customizer data.
  - Per the brief, I'd create **`collection.bcs.json`** and you assign it per collection in admin.
  - Alternative: once you're happy, make it the default by replacing `collection.json` (I'd tell you first).
  - Do you want the "note from Toks / design prompt / FAQ" sections kept under the grid on category pages? I can add them to `collection.bcs.json` as they are.
  - Confirm `/collections/all` = "All Nursery" (title override setting).

## 8. Admin set-up needed (whatever you decide)

1. Search & Discovery → Filters: add **Availability** and **Price**; check the order (Category, Price, Availability, Colour, …).
2. Navigation: create a menu "Shop categories" (All, Cots & Cot Beds, Cribs, Moses Baskets, Nursery Furniture, Bedding & Canopies, Blankets, Lighting).
3. Collections: create Nursery Furniture, Bedding & Canopies and Blankets (or decide to hide those tabs).
4. After the build: assign `collection.bcs` to each collection (or make it the default).
5. Optional: collection images (2400px+ wide) for the hero; otherwise the section's default banner image is used.
