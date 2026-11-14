# Link map: dead "#" links → live-site URLs (item 2)

**Status: proposal for review. No links have been changed yet.**
Rule: match each element's label to the link with the same (or closest) label on the live site
https://www.thebabycotshop.com, harvested on 11 Nov 2026 from its header menus, mobile menu and footer.
Every "live" URL below is a link the live site itself shows. Prototype hrefs (`/shop?category=…`) are listed for
reference only; the prototype has no real Shopify URLs.

Source key: **Live** = same label in the live site's menus/footer · **Live (closest)** = no identical label, nearest
live page · **Theme** = our own page/anchor · **TODO** = nothing on the live site yet; needs a decision or a new
collection/page in Shopify admin.

---

## A. Category links (same 7 labels in 4 places)
Used in: header mega menu (column 1), mobile menu ("Shop by category"), homepage category tiles, footer "Shop" column.

| Label | Current href | Proposed href | Source | Prototype href |
|---|---|---|---|---|
| Cots & Cot Beds | `#` | `/collections/luxury-baby-cots` | Live ("Cot Beds") | `/shop?category=cots` |
| Cribs | `#` | `/collections/baby-cribs-and-bassinets` | Live ("Cribs") | `/shop?category=cribs` |
| Moses Baskets | `#` | `/collections/luxury-moses-baskets` | Live ("Moses Baskets") | `/shop?category=moses-baskets` |
| Nursery Furniture | `#` | `/pages/baby` | Live (closest): the "Baby" landing page that holds "For The Nursery" | `/shop?category=furniture` |
| Bedding & Canopies | `#` | `/pages/luxury-baby-linens` | Live (closest): "Baby Bed Linens" | `/shop?category=bedding` |
| Blankets | `#` | **TODO** (suggest `/pages/luxury-baby-linens` until a blankets collection exists) | No live link | `/shop?category=blankets` |
| Lighting | `#` | `/collections/lighting` | Live ("Lighting") | `/shop?category=lighting` |
| Explore all nursery (mega) / Shop all nursery (mobile, tiles) | `/collections/all` | keep `/collections/all` | Theme (Shopify's all-products) | `/shop` |

## B. Collection links
Used in: header mega menu (column 2), mobile menu ("Collections"), homepage "Find your forever collection" tiles.

| Label | Current href | Proposed href | Source |
|---|---|---|---|
| Balmoral | `#` | `/collections/balmoral` | Live |
| Cadogan | `#` | `/collections/cadogan` | Live |
| Chelsea | `#` | `/collections/chelsea` | Live |
| Kensington | `#` | `/collections/kensington` | Live |
| Tribeca | `#` | `/collections/tribeca` | Live |
| Regency | `#` | `/collections/regency` | Live |
| Athens | `#` | `/collections/athens` | Live |
| Mega feature card "The Balmoral Collection" | `/collections/balmoral` | keep | Live |
| "Explore the collections" (homepage grid head link) | `/collections` | `/pages/collections` | Live ("Collections") |
| *(Live also has "Notte Fatata" → `/collections/notte-fatata`; not in the prototype menu, add if wanted.)* | | | |

## C. Header

| Element | Current href | Proposed href | Source |
|---|---|---|---|
| Nav: Collections | `/pages/collections` | keep | Live |
| Nav: Interior Design | `/pages/luxury-nursery-interior-design` | keep | Live ("Nursery Interior Design") |
| Nav: Our Story | `/pages/about-us` | keep | Live (footer "Our Story") |
| Nav: Shop (mega label) | `/collections/all` | keep | Theme |
| Account icon | `/account` | keep | Live |
| **Wishlist icon** | `#` | **TODO**: the live header has no wishlist page; our hearts save to the browser only. Options: hide the icon until a wishlist exists, or link a wishlist app page | No live link |
| Bag icon | opens drawer (`/cart` fallback) | keep | Live (`/cart`) |
| Mobile menu: Visit our boutique | `/pages/contact` | keep | Live ("CONTACT US") |

## D. Homepage buttons and links

| Element | Current href | Proposed href | Source |
|---|---|---|---|
| Hero "Shop cots" (all 3 slides) | `#` | `/collections/luxury-baby-cots` | Live ("Cot Beds") |
| Hero "Book a design consultation" (all 3 slides) | `#` | `/pages/luxury-nursery-interior-design#book` | Theme: the enquiry form on the Interior Design page (prototype: `/interior-design`) |
| Statement "Our story, your next chapter" | `#` | `/pages/about-us` | Live ("Our Story") |
| Category tiles (6) | `#` | see table A | Live |
| The Icons "View all pieces" | `/collections/luxury-baby-cots` | keep | Live |
| Interior Design block "Book a design consultation" | `#` | `/pages/luxury-nursery-interior-design#book` | Theme (prototype: `/interior-design#book`) |
| Collection tiles (4) | `#` | see table B | Live |
| Luxury & safety "Discover the difference" | `/collections/all` | **Decide**: `/pages/safety` (live "Safety" page, fits "Luxury & safety") or keep `/collections/all` (prototype: `/shop`) | Live (closest) |
| New chapters "Discover new arrivals" | `/collections/all` | **TODO**: needs a "New in" collection (item 5); then `/collections/<new-in handle>` | No live link |
| Boutique "Get directions" | Google Maps | keep | Prototype |
| Instagram links | instagram.com/thebabycotshop | keep | Live / prototype |

## E. Footer

| Column | Label | Current href | Proposed href | Source |
|---|---|---|---|---|
| Shop | Cots & Cot Beds … Lighting (7) | `#` | see table A | Live |
| Services | Interior Design | `#` | `/pages/luxury-nursery-interior-design` | Live |
| Services | Personalisation | `#` | `/pages/custom-made-orders` | Live (closest): "Custom Made Orders" |
| Services | Gift Registry | `#` | `/pages/baby-registry` | Live ("Baby Registry") |
| Services | Delivery & Returns | `#` | `/pages/delivery-time` | Live (closest): "Shipping & Delivery"; returns is a separate live page, `/pages/returns-refund-policy` |
| About | Our Story | `#` | `/pages/about-us` | Live |
| About | Chelsea Boutique | `#` | `/pages/contact` | Live (closest): no boutique page on the live site; Contact has the address |
| About | Harrods Corner | `#` | `/pages/the-baby-cot-shop-at-harrods` | Live page (linked from the live site's Harrods trust item / old Interior Design template) |
| About | Press | `#` | `/pages/in-the-press` | Live ("In the Press") |
| Contact | phone, Instagram, Pinterest, Facebook | set | keep | Live / prototype |

*The live footer also has: The Revealry, Custom Made Orders, Trade Partnership, BCS Careers, Expert Guides, Digital Catalogue,
FAQs, Safety, Aftercare Promise, New Parent Events, and the legal pages (T&Cs, Returns, Warranty, Cookie, Privacy, EU Buyers).
The prototype footer drops these. **Decide** whether the legal/policy links need a home (e.g. a small row in the footer bottom);
for UK/EU shops at least Terms, Privacy, Returns and Cookie Policy should stay reachable.*

---

## Proposed menu structure (Shopify admin > Online Store > Navigation)
The header mega menu and the footer columns already accept Shopify menus (customizer "Menu" pickers), so wiring
through menus keeps every link editable without code. Menus are created in admin, not in the theme:

1. **BCS Shop by category**: the 7 links in table A → header mega column 1, mobile "Shop by category", footer "Shop".
2. **BCS Collections**: Balmoral, Cadogan, Chelsea, Kensington, Tribeca, Regency, Athens (+ Notte Fatata?) → mega column 2, mobile "Collections".
3. **BCS Services**: Interior Design, Personalisation, Gift Registry, Delivery & Returns → footer "Services".
4. **BCS About**: Our Story, Chelsea Boutique, Harrods Corner, Press → footer "About".

Elements that are single settings, not menus (hero buttons, statement link, Interior Design button, tiles, collection
tiles, "Discover the difference", "Discover new arrivals", header wishlist) get their URL in the customizer's link field.

**What I'll do once you approve:**
- Set every single-setting link above in `templates/index.json` / `sections/header-group.json`, as minimal edits.
- Give the placeholder-link lists (footer, mega, mobile menu, category tiles) a fallback URL per label from this
  map, so they work today. Choosing a Shopify menu later still overrides them.

## Open items for you / the client
1. Wishlist icon: hide, or which page?
2. Blankets: no live destination. Use Baby Bed Linens, or create a collection?
3. "Discover the difference": Safety page or all products?
4. "New in" collection for "Discover new arrivals" (item 5).
5. Chelsea Boutique: Contact page OK, or is a dedicated boutique page planned?
6. Legal/policy links in the footer: keep a row for them?
