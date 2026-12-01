# Journal plan (Round 3, R21): proposal, nothing built yet

Status: **waiting for approval.** Ezekiel is also confirming with the client that the Journal is inside the current scope.
Sources: `ROUND-3-FIXES.md` (R21 and the notes on mockups 10–12). I measured the store on the dev theme on 1 Dec 2026.
The mockup images themselves (Drive folder "Preview 3 review (26 Nov)") weren't readable from here, so the layout follows the written notes. Please check §6 against the pictures.

---

## 1. What exists today (measured)

| Blog (URL) | Title on the store | Articles | Own featured image | Text links to a product |
|---|---|---|---|---|
| `/blogs/nursery-blog` | Room Design & Inspiration | **292** | 292 | 127 |
| `/blogs/advice-to-mum` | Parenting Tips & Advice | **51** | 51 | 21 |
| `/blogs/events` | Shop News & Events | **45** | 44 | 9 |
| `/blogs/coffeewith` | Coffee with Toks | **19** | 19 | 1 |
| **Total** | | **407** | **406** | **158** |

- **Theme:** `blog.json` (Dawn `blog-header` + `main-blog`, 50 per page) and `article.json` (`main-article`). There's also an alternate `article.no-sidebar.liquid`, which none of the articles I checked use. Old blog sections: `blog-list*`, `blog-top*`, `related-blog-*`, `featured-blog`.
- **Tags:** many, used loosely ("designing the nursery" 72, "Nursery Design Secrets" 48, "New Mum Tips" 47, "Inspiration" 38, years like "2024"…).
- **Excerpts:** every article has an SEO description; I didn't check whether each one has a hand-written excerpt (see §5).
- **Authors are spelled inconsistently:** "IULIIA BELOUSOVA" / "Iuliia Belousova", "admin" / "Admin", "The BCS".
- **Feeds:** Atom gives only each blog's latest 30 articles and can't be paged, so it can't power "load more" on its own.

## 2. The "All" view: recommendation

Liquid can't page through four blogs as one list. It *can* take the newest 50 of each blog (`blogs[handle].articles`), join them (`concat`), and sort by date. That's always enough for the first screen.

**Verified on the dev theme (1 Dec)** with a throwaway template: the four blogs joined to 166 articles and sorted newest first across blogs (30 Nov nursery-blog, 27 Nov events, 20 Nov advice-to-mum…). Note: `articles_count` adds up to **409**, but only **407** are visible (probably 2 hidden or scheduled posts). The visible number is the one to show in "Showing X of Y".

| Option | How | Verdict |
|---|---|---|
| **A. Merged page + merged "load more" (recommended)** | `/pages/journal` (page template `page.journal.json`). The server renders the newest 13 across all four blogs: 1 large plus 12 in the grid. "Load more articles" merges the four blogs' own listing pages in the browser, 12 at a time, using the Section Rendering API. "Showing 12 of 407" uses the real counts. | True newest-first across all 407. Every blog URL stays as it is. No redirects. Works for crawlers (first screen is server-rendered; each blog page is still crawlable). |
| B. Grouped page | `/pages/journal` shows the latest 3–4 of each blog in four rows, each with "See all" | Simple and no JS, but not what the mockup shows (one mixed list with load more). |
| C. Consolidate into one blog | Move all 407 articles into one blog and tag them | Changes ~370 URLs, needs 370 redirects, risks SEO and backlinks. **Not recommended.** |

How A's "load more" works:
- The page keeps one queue per blog. Each queue is that blog's listing page in "cards" form (`/blogs/<handle>?page=n&section_id=…`, 12 cards, each carrying its date).
- It always takes the newest card from the front of the four queues, fetching a blog's next page when its queue runs low.
- At most four small requests per click, usually one.
- Without JS, "load more" becomes a link to `/blogs/nursery-blog` (the biggest blog).

## 3. Pills and URLs (same rule as the collections)

Pills are plain links. The current one is filled (`aria-current="page"`). Counts come from `blog.articles_count`.

| Pill | Link | Count |
|---|---|---|
| All | `/pages/journal` | 407 (sum) |
| Room Design & Inspiration | `/blogs/nursery-blog` | 292 |
| Parenting Tips & Advice | `/blogs/advice-to-mum` | 51 |
| Shop News & Events | `/blogs/events` | 45 |
| Coffee with Toks | `/blogs/coffeewith` | 19 |

- **Every `/blogs/...` URL is kept.** The blog pages simply get the new design (same header, pills and grid).
- **Tag filters** are possible on blog pages (`/blogs/nursery-blog/tagged/design-secrets`), but only if the tags are tidied first (§5). The footer's "Expert Guides" link could be one of those tag pages, or simply the Room Design blog. **DECIDE.**
- **"Sort by Newest" (mockup):** Shopify blogs only list newest first, and a true "Oldest first" isn't possible without loading everything. **Recommend:** no sort control. A single-option control would only be decoration. **DECIDE.**

## 4. Templates and sections

| Piece | File | What it holds |
|---|---|---|
| Journal header + pills | `sections/bcs-journal-header.liquid` (new) | Breadcrumb, eyebrow "Inside the nursery", H1 "The Journal" (or the blog's title on blog pages), one-line intro, pills with counts. All editable; pills are blocks (blog + label), like the collection tabs. |
| Article grid | `sections/bcs-journal-grid.liquid` (new) | First article large (image + title + excerpt), then a 3-column grid (2 on tablet, 1 on mobile), "Showing X of Y" + progress bar, "Load more articles" (12 per load). On `/pages/journal` it merges the blogs; on a blog page it pages `blog.articles` by 12. |
| Card | `snippets/bcs-article-card.liquid` (new) | Image (`article.image`, 4:5 or 3:2: **DECIDE** from mockup 11), blog name as eyebrow, Cormorant title, real `published_at` date (the mockup dates are placeholders), 1–2 line excerpt. |
| "All" page | `templates/page.journal.json` (new) + an admin page "Journal" at `/pages/journal` assigned to it | header + grid (merged mode) + newsletter band |
| Blog pages | `templates/blog.json` (replace Dawn sections, like R16) | header + grid (blog mode) + newsletter band. One template for all four blogs. |
| Article | `templates/article.json` (replace) + `sections/bcs-article.liquid` (new) | Centred Cormorant H1, date · blog · author, wide image, narrow text column (~680px), tags as small links |
| Shop the room | `sections/bcs-article-products.liquid` (new) | "Pieces from this nursery": product cards (`bcs-product-card`, "From £5,880.00") + "View all cots" link. See §5 for where the products come from. Hidden when there are none. |
| Design CTA | reuse `bcs-cta-band` | "Let our design team plan it with you" + "Book a design consultation" → `/pages/luxury-nursery-interior-design#book` |
| Related | `sections/bcs-article-related.liquid` (new) | 3 articles: same blog, sharing a tag if possible, otherwise the newest; never the current one. Uses the same card. |
| Newsletter | reuse `bcs-newsletter` | as on the homepage |
| Homepage strip | `sections/bcs-journal-strip.liquid` (new) | "From the Journal": the 3 newest across all blogs (same concat + sort), "View all stories" outline pill → `/pages/journal`. Placed between "As seen in" (press strip) and the Instagram strip. |
| Old alternate | `article.no-sidebar.liquid` | Turned into `article.no-sidebar.json` with the new sections, like R16, so any article still assigned to it gets the new design. |

Nav and footer, which are menu data, not code:
- **Header:** add "Journal" between Interior Design and Our Story (order: Shop · Collections · Interior Design · Journal · Our Story).
- **Footer:** a JOURNAL column with The Journal, Expert Guides, Room Design & Inspiration, Parenting Tips & Advice. The footer already supports a links block with a Shopify menu. James creates the menu (e.g. "journal") in Online Store → Navigation; I add the block.

Everything follows the existing rules:
- pill buttons and global classes;
- customizer settings for texts, counts and spacing;
- 1440 / 390 checks;
- no new apps or keys.

Old blog sections stay in the theme, unused.

## 5. What James (or the client) needs to provide

1. **Shop the room products.** Two sources, in this order:
   - **a. Hand-picked:** an article metafield `custom.shop_the_room` (list of products, max 8) and an optional `custom.shop_the_room_link` (a collection, e.g. Cots, for "View all cots"). James creates both definitions once in Settings → Custom data → Blog posts, then picks products per article.
   - **b. Automatic fallback:** the products the article already links to in its text. 158 of the 407 articles have such links, so they get a "Shop the room" with no work. **DECIDE** whether the fallback should be on.
2. **Card images:** 406 of 407 have one. One `events` article has no featured image and needs one. For the large first card, a landscape image of 2000px or more looks best.
3. **Excerpts:** the cards show the article's excerpt (Shopify's "Excerpt" field), otherwise the first ~25 words of the text. James can write excerpts for the newest articles first.
4. **Tidy tags** (only if tag pages or "Expert Guides" are wanted): agree a short list (e.g. Design Secrets, Nursery Inspiration, New Mum Tips, Gift Ideas, Events) and merge the variants ("Nursery Design Secret" / "Nursery Design Secrets" / "Design Secrets").
5. **Author names:** make them consistent (Iuliia Belousova, Toks Aruoture, James Okon). Hide "admin" posts' author, or set it to "The Baby Cot Shop".
6. **In admin:** create the page "Journal" (`/pages/journal`, template `journal`), the "Journal" header link, and the footer "journal" menu.
7. **Copy:** the intro line under "The Journal", the homepage strip heading, and the CTA wording on articles. Placeholders from the mockup until then.

## 6. Decisions needed before building

| # | Question | My recommendation |
|---|---|---|
| D1 | "All" view: A (merged), B (grouped) or C (consolidate)? | **A** |
| D2 | Sort control? | None (newest first only) |
| D3 | "Expert Guides": a tag page or the Room Design blog? | Room Design blog until the tags are tidied |
| D4 | Shop the room: hand-picked only, or with the automatic fallback from text links? | Hand-picked first, fallback on |
| D5 | Card image shape | 3:2 (editorial); 4:5 if mockup 11 shows tall cards |
| D6 | Scope: inside the current job? | Client confirmation |

## 7. Order of work once approved (one commit each)

1. Card snippet + grid section (blog mode) + `blog.json` → the four blog pages get the new design.
2. Journal header + pills.
3. `/pages/journal` merged view + merged "load more".
4. Article template (article, shop the room, CTA, related, newsletter) + `article.no-sidebar.json`.
5. Homepage "From the Journal" strip.
6. Footer JOURNAL block and the header link once James has made the menus. Then checks at 1440 / 390: no console errors, no sideways scroll; lazy images except the first row.

**Rough size:** 5 new sections, 1 snippet and 3–4 templates. Comparable to the collection page work.
