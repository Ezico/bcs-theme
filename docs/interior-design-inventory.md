# Interior Design page: prototype inventory (Step 1)

Source: https://babycotshop-prototype-aleksei-kirdiaev.vercel.app/interior-design
Measured on 2026-11-10 with headless Chrome (computed styles) at **1440 × 900** and **390 × 900**.
Page height: 11,172px at 1440, 15,787px at 390. 12 blocks between the shared header and footer.

## Page-wide values (apply to every block unless noted)

| Item | 1440 | 390 |
|---|---|---|
| Page background | white | white |
| Text colour | `#3B3838` | same |
| Standard section box (`.section`) | padding 90px top/bottom, 60.5px sides (gutter `clamp(20px, 4.2vw, 64px)`), max-width 1728px | padding 55px / 20px |
| Eyebrow | Avenir (Nunito Sans fallback) 10px / 16px, w400, 0.22em, caps | same (10px; the page overrides the global 8px mobile eyebrow) |
| h2 | Cormorant Garamond 50.4px / 1.07, w300 | 34px (33px inside a `.section-heading`) |
| h3 | Cormorant 30px / 1.15, w300 (steps: 26px) | same |
| Body `p` | 14px / 1.85 (25.9px), w300 | same |
| Eyebrow → h2 gap | 12px (h2 `margin-top: 12px`) unless noted | same |
| Radius on images/cards | 10px | same |
| Pill buttons | 13px w600 .06em, padding 16px 36px, 51px tall, radius 9999px | same; full width in some blocks (noted) |
| Text link (`.btn-link`) | 13px w600 .06em caps, underline 6px below, 40px tall | same |
| Brand colours used | beige `#F3EFEA`, blush `#F7EDEA`, sage `#DFEFEA`, sand `#EFECE6`, green text `#4C665A`, line `#817C79` | |

---

## 0. Hero (`.hero.id-hero`)
- **Purpose:** page title over a full-bleed project photo.
- **Layout:** full-bleed image, centred copy near the top (`top: header + 3vh`, max-width 920px, text-shadow `0 1px 14px rgba(0,0,0,.35)`).
- **Height:** `82svh`, min 580px → 738px at 1440×900. Mobile `78svh`, min 540px → 702px. Background `#B0ACA3` while the image loads.
- **Scrim:** `linear-gradient(rgba(28,24,22,.72), rgba(28,24,22,.64) 45%, rgba(28,24,22,.08) 78%)`.
- **Copy:** eyebrow "Interior design"; h1 "Nurseries & children's rooms, designed with care".
- **h1:** Cormorant `clamp(36px, 3.4vw, 52px)` → 49px / 1.05, -0.015em, max-width 800px, margin-bottom 26px. Mobile `clamp(30px, 8vw, 38px)` → 31.2px.
- **Buttons** (gap 14px, 45px tall, padding 13px 30px):
  - "Book your Vision Session": white pill, links to `#book`.
  - "Our design services": outline-white pill, links to `#services`.
  - Mobile: stacked in a column, each 100% wide (max 360px), 44px tall, 11px text, gap 10px.
- **Image:** `id-project-w2.jpg` (green-panelled nursery, W2), object-fit cover, centred. Mobile: same image, portrait crop.
- **Interaction:** none. A single image, not a slider. The copy fades in on load (0.45s).

## 1. Trust strip (`.id-trust`)
- **Layout:** 3 equal columns, centred, beige `#F3EFEA` background, padding 24px × gutter. Each item has 0 24px padding and a 1px `#817C79` right divider (none on the last). Height 64px.
- **Copy (eyebrow style):**
  - "Official nursery design partner to the Lindo Wing"
  - "A concession inside Harrods"
  - "The BCS Aftercare Promise, on every project"
- **Mobile:** 1 column, padding 12px 20px. Items are 15px 0 with a bottom divider instead of the right one. Height 180px.

## 2. Intro (`.section.id-intro`)
- **Layout:** centred, max-width 948px (content 827px), standard section padding. Height 695 / 723.
- **Content, top to bottom:**
  - Monogram 58×70 (contain), 28px below.
  - Eyebrow "Our approach".
  - h2 "Designing for a more extraordinary childhood" (margin 16px 0 26px).
  - Paragraph: "With over 20 years of experience, we design beautiful, functional, and deeply personal spaces for babies and children. From private residences in London to international homes, we create nurseries, children's bedrooms, and playrooms for families who value exceptional design, quality, and service."
  - Text link "Our story" → `/about` (margin 24px 0 36px).
  - Eyebrow "What we design".
  - Chips (gap 12px, 18px above): "Nurseries", "Children's Bedrooms", "Playrooms". Each chip: beige pill, padding 12px 22px, 13px, 44px tall.
- **Mobile:** same, h2 34px; the chips wrap.

## 3. Signature Nursery Experience (`.id-split.id-approach`)
- **Layout:** 2 equal columns, gap 24px, stretched to equal height. Image left, panel right. Height 740 / 980.
- **Image:** `id-what-this-is.jpg` (pink girl's nursery), 648×560, radius 10, cover, min-height 560px.
- **Panel:** blush `#F7EDEA`, radius 10, padding `clamp(28px, 3.2vw, 48px)` → 46px.
  - Eyebrow "The Signature Nursery Experience".
  - h2 "Your baby's nursery, designed from first conversation to final detail." (margin 18px 0 24px).
  - Three paragraphs, 18px apart:
    1. "This is not a mood board service. It is a full design project, led by a senior designer from the first conversation through to installation day."
    2. "We have designed nurseries across London and internationally — from Grosvenor Crescent Mews to Little Venice, from Abu Dhabi to Switzerland. Every project begins the same way: with a conversation about how you want the room to feel, not what you want to put in it."
    3. "From that conversation, we handle everything."
- **Mobile:** stacks with the image first at ratio 1.2 : 1 (350×292); panel padding 28px 24px.

## 4. Our design services (`#services`)
- **Head:** `.section-heading` with eyebrow "Our design services" and h2 "Our design services" (yes, the same text twice in the prototype). Heading block 38px above the cards. Height 675 / 1691.
- **Cards:** grid of 4 equal columns, gap 20px. Each card 315×375, radius 10, padding 30px 24px, a flex column with gap 22px, the price pushed to the bottom (`margin-top: auto`, w500).
- **Card buttons:** full width, padding 14px 16px, 11px, 47px tall.

| # | Background | Eyebrow | h3 (30px) | Text | Price line | Button |
|---|---|---|---|---|---|---|
| 1 | `#F3EFEA` | Begin here | The Vision Session | A complimentary conversation about the nursery you imagine, at our King's Road studio or by video call. | Complimentary · 15–20 minutes | **dark pill** "Book your Vision Session" → `#book` |
| 2 | `#EFECE6` | 01 | The Signature Nursery | Our full design service. Nursery design starts from £3,500 per room. | £3,500 design fee · International clients do not pay VAT | outline "Find out more" → `#included` |
| 3 | `#DFEFEA` | 02 | Multi-Room & Private Residences | For families creating several children's spaces within one home. | By proposal | outline "Find out more" → thebabycotshop.com blog post on multi-room projects (new tab) |
| 4 | `#F7EDEA` | 03 | The Nursery Edit® | Discover your style in 5–7 minutes at home. Our team guides your choice of pieces, at no additional cost. | £395 · credited in full against the Signature Nursery design fee | outline "Find out more" → `https://edit.thebabycotshop.com/` (new tab) |

- **Breakpoints:** 2 columns under 1280px, 1 column under 768px (cards 350 wide, about 350–375 tall).

## 5. What's included (`#included`, `.id-split`)
- **Layout:** 2 columns, gap `clamp(28px, 4vw, 64px)` → 57.6px, top-aligned. Height 829 (my 1440 map read 883 because of a lazy-load shift) / 1407.
- **Left column:**
  - Eyebrow "What's included".
  - h2 "A complete nursery design, developed around your home, your taste, and your timeline." (16px above).
  - Image `id-included.jpg` (fabric and finish samples), ratio 1264 : 848 (1.49), radius 10, 32px above.
- **Right column:** checklist of 9 rows. Each row: flex, gap 18px, padding 18px 0, 1px `#817C79` bottom line, a ✓ in green `#4C665A`, 14px text.
  1. A complete nursery design concept, developed around your home, your taste, and your timeline.
  2. Furniture selection, fabric and finish coordination, and colour palette development.
  3. Spatial planning, layout options, and proportion guidance.
  4. Wallpaper direction, window treatments, lighting, and finishing details.
  5. Physical samples sent directly to you before any decisions are confirmed.
  6. 3D visuals of your finished nursery before a single order is placed.
  7. Coordination with your architect, contractor, or interior designer where required.
  8. A formal Order Confirmation Summary — a complete written record of every piece, finish, and lead time agreed.
  9. A Care and Maintenance Schedule issued on installation day.
- **Mobile:** 1 column (text and image first, then the list); rows 89px tall.

## 6. How it works (`.id-process`)
- **Head:** eyebrow "How it works", h2 "From blank room to finished space". Height 1404 / 2899.
- **Steps:** an `<ol>` grid of 4 columns, gap 36px (rows) × 28px (columns), margin 42px 0.
  - Each step: 1px top line, padding-top 20px.
  - Number: Cormorant 54px in green `#4C665A`.
  - h3: 26px, margin 14px 0. Text 14px.
  1. **Nursery Vision Session**: We begin with a complimentary 15–20 minute conversation, held at our Chelsea boutique or remotely. This is where we understand your vision, your home, and your timeline. There is no obligation at this stage.
  2. **Scope and Proposal**: We issue a formal scope, timeline, and invoice. Once signed and the design fee received, your project opens and we begin work immediately.
  3. **Layout and Design Direction**: We review your floor plan, confirm room dimensions, and develop two layout options alongside initial mood boards, colour palette, and furniture direction. Physical fabric, paint, wood finish, and wallpaper samples are sent to you directly.
  4. **Furniture Sign-Off and Production**: Once you approve your furniture selection and layout, we place your order into production immediately. This two-stage sign-off — furniture first, finishes second — means your furniture is already being made while we finalise your fabrics, paint colours, and wallpaper. Furniture, fabric, wallpaper, and contractor costs are agreed separately from the design fee.
  5. **3D Visuals and Final Confirmation**: We produce 3D visuals of your nursery using your confirmed fabrics and finishes, alongside your final quotation, lead times, and delivery details. Nothing proceeds without your written confirmation.
  6. **Contractor Works**: Wallpaper hanging, curtain fitting, and any other works are completed on site while your furniture is in production, coordinated to finish before your furniture arrives.
  7. **Delivery, Installation, and Handover**: Furniture delivery, contractor works, and installation are coordinated on the same day wherever possible. On completion, your Care and Maintenance Schedule is issued — a complete record of every material, finish, and fabric in your nursery.
- **Then:**
  - h3 "Production timelines".
  - Two sage `#DFEFEA` boxes, 2 columns, gap 20px, margin 24px 0 16px, radius 10, padding 26px:
    - "BCS Collection furniture — approximately 8–10 weeks from order confirmation"
    - "Italian handcrafted furniture — approximately 14–16 weeks from order confirmation"
  - Paragraph "Exact lead times are confirmed at the point of order."
  - Note box (beige, radius 10, padding 24px, 28px above): "Already completed The Nursery Edit? Your £395 fee is credited in full against the Signature Nursery Experience design fee."
- **Breakpoints:** steps in 2 columns under 1280px. Under 768px: 1 column with a vertical line down the left (1px border-left, 24px padding-left) instead of top lines, gap 30px; timelines in 1 column.

## 7. Our recent projects (gallery)
- **Head:** eyebrow "Selected projects", h2 "Our recent projects". Height 1204 / 1772.
- **Grid:** 3 columns, rows 280px tall, gap 32px × 24px, 38px above.
  - Item 2 spans 2 rows (tall portrait). The last item spans the full width.
  - Each item is a button (radius 10, overflow hidden) filled by the image (cover; zooms to 1.035 on hover over 0.5s), with an eyebrow caption 14px below. Images render 424×250 (tall one 424×562, wide one 1319×250).
  1. Little Venice, London: `id-project-little-venice.jpg`
  2. Grosvenor Crescent Mews, London: `id-project-grosvenor.jpg` (tall)
  3. W2, London: `id-project-w2.jpg`
  4. Dulwich, London: `id-project-dulwich.jpg`
  5. Hampstead, London: `id-project-hampstead.jpg`
  6. Chelsea, London: `id-project-chelsea.jpg` (full width)
- **Breakpoints:** 768–1023px: 2 columns, no spans. Under 768px: 1 column, rows 240px (image 350×210), gap 24px, captions 8px with 0.1em spacing.
- **Interaction, lightbox:** clicking an item opens a centred modal. Details:
  - Size: `min(1000px, 100%)` wide, max 90svh tall, radius 10.
  - Backdrop `rgba(59,56,56,.45)`.
  - Head: "Our recent projects" (29px) with an × close.
  - Body: image (max 65svh, contain, radius 10), then a row with ← and → round outline buttons and the caption centred between them (`aria-live`).
  - Closes on Escape, the backdrop or ×.

## 8. Partnerships + studio
- **Head:** eyebrow "Our partnerships", h2 "Partnerships we are proud of". Height 1768 / 1625.
- **Two panels:** 2 columns, gap 24px, 36px above. Each panel: radius 10, padding 46px, h3 30px with 18px below, link 22px above.
  - **Harrods** (blush `#F7EDEA`):
    - "A Baby Cot Shop concession inside Harrods, London."
    - "4th Floor, Brompton Road, SW1X 7XL · Mon–Sat 10am–9pm · Sun 11:30am–6pm"
    - Link "Visit us at Harrods" → thebabycotshop.com `/pages/the-baby-cot-shop-at-harrods` (new tab).
  - **The Lindo Wing** (sage `#DFEFEA`):
    - "Official nursery design partner to the Lindo Wing."
    - Link "Read the story" → thebabycotshop.com events blog post (new tab).
- **Wide image:** `id-gulf-home.jpg` (nursery with a wall mural), ratio 1536 : 708 (2.17), radius 10, margin 50px 0.
- **Studio split:** 2 columns, gap 57.6px, centred vertically.
  - Image `chelsea-boutique-storefront.jpg`, ratio 1.3 : 1, radius 10.
  - Text:
    - Eyebrow "Our King's Road studio".
    - h3 "Chelsea Boutique" (**42px**, margin 16px 0 24px).
    - "408 King's Road, Chelsea, London SW10 0LJ".
    - "Mon–Sat 10am–6pm · Sun closed".
    - Phone link "+44 20 3371 7530" (`tel:+442033717530`).
    - Outline pill "Get directions ↗" → Google Maps (new tab).
    - Paragraphs are 16px apart.
- **Mobile:** everything in 1 column; panels padding 28px 24px; studio gap 28px.

## 9. FAQ (`.id-faq`)
- **Layout:** max-width 1080px (content 959px), left-aligned. Eyebrow "Frequently asked questions", h2 "Good to know", list 36px below. Height 832 / 764.
- **Each item:** 1px bottom line. The question is a full-width button: Avenir 16px / 1.6, padding 24px 0, gap 24px, with a 40px round outline icon "+" on the right. Answer: 14px, padding 0 64px 24px 0.
  1. **Is the design fee separate from the cost of furniture?** Yes. The £3,500 design fee covers the full design service from first conversation to installation. Furniture, fabrics, wallpaper, and contractor costs are agreed and confirmed separately.
  2. **Can you work with my existing interior designer or architect?** Yes. We regularly work alongside architects, interior designers, and contractors. We are experienced in working within an existing design framework, and coordinate with your wider team throughout.
  3. **Do you work internationally?** Yes. For clients outside London, the process is conducted either remotely or on-site, based on your preference. When conducted remotely, we request floor plans and room measurements and conduct all presentations and review calls via video. When conducted on-site, our design team will travel to your location. Travel expenses are separate. International clients do not pay VAT.
  4. **How long does the process take from start to finish?** The design phase takes approximately four weeks. Furniture production runs in parallel with contractor works, taking 8–10 weeks for the BCS Collection and 14–16 weeks for Italian handcrafted pieces. We recommend beginning the process at least five months before your expected due date. Exact lead times are confirmed at the point of order.
  5. **What if I'm not ready to commit to a full project yet?** Begin with a complimentary Nursery Vision Session. It is 15–20 minutes, there is no obligation, and it will give you a clear sense of whether this is the right service for where you are.
  6. **Do bespoke terms and conditions apply?** Yes. As with all made-to-order and bespoke pieces at The Baby Cot Shop, our bespoke terms and conditions apply. Full details are provided at the point of agreement.
- **Interaction:** a single-open accordion. Opening one closes the other. The icon changes to "−", `aria-expanded` toggles, and the answer animates with `grid-template-rows: 0fr → 1fr` over 0.3s.
- **Mobile:** questions 14px, gap 14px; answers lose the 64px right padding.

## 10. Enquiry form (`#book`, `.id-book.id-split`)
- **Layout:** one beige `#F3EFEA` card, radius 10, padding `clamp(28px, 4vw, 60px)` → 57.6px. 2 columns (intro | form), gap 57.6px, top-aligned. Height 988 / 1441.
- **Left column:**
  - Eyebrow "Begin your project".
  - h2 "Tell us about your home" (margin 18px 0 24px).
  - Paragraph "We would love to hear about your property and the rooms you would like us to design. A member of our interiors team will be in touch to discuss your project."
  - Text link (11px) "Prefer to choose a time yourself? Book online ↗" → `https://calendly.com/thebabycotshop/nursery-vision-session` (new tab), 22px above.
- **Form:** flex column, gap 22px.
  - Two-column grid (gap 20px) of fields:
    - "Full name*" (text, required)
    - "Email*" (email, required)
    - "Phone" (tel)
    - "Due date (optional)" (date)
  - "Room size" select: Not sure yet / Under 10 m² / 10–15 m² / 15–20 m² / Over 20 m².
  - "Service of interest": radio pills (gap 10px, 12px above; pill padding 12px 16px, 12px text, `#817C79` border; checked = dark fill, white text). Options: Vision Session (default) / Signature Nursery / Multi-Room / Nursery Edit.
  - "Message" textarea, 5 rows.
  - Consent checkbox (20px, dark accent), required: "I'm happy to be contacted about my enquiry".
  - Submit: dark pill "Request my Vision Session", full column width (573px).
  - Field styling:
    - Labels: 13px / 1.6, 9px above the field.
    - Inputs and select: white, 1px `#817C79` border, pill radius, 52px tall, padding 0 18px, 14px.
    - Textarea: radius 10, padding 16px 18px, resizes vertically.
    - Focus ring: 2px `#3B3838`, 4px offset.
- **Validation (client side, `novalidate`):** inline errors in blush text (`#7A5B50`, 12px, 4px above):
  - "Please enter your full name."
  - "Please enter a valid email address."
  - "Please confirm that we may contact you about your enquiry."
- **Success state** replaces the form:
  - Monogram.
  - h3 (40px) "Thank you, {first name}".
  - "A member of our interiors team will be in touch shortly to arrange your complimentary Vision Session."
  - Outline pill "Explore the collection" → `/shop`.
  - Text link "Book a time on Calendly ↗".
- **Network:** the prototype sends **nothing** (no requests captured); it is a front-end demo. Per CLAUDE.md this becomes Shopify's `{% form 'contact' %}`.
- **Mobile:** 1 column; card padding 28px 20px; the field grid becomes 1 column; submit is full width (310px).

## 11. Final call to action (`.id-final`)
- **Layout:** full-width sage `#DFEFEA` band, centred. Inner standard section box with max-width 960px. Height 447 / 471.
- **Content:**
  - Eyebrow "Ready to begin?".
  - h2 "The first step is a complimentary Nursery Vision Session" (margin 12px 0 24px).
  - "A relaxed conversation about your nursery, your home, and how you would like to move forward."
  - Buttons (gap 16px, 30px above):
    - Dark pill "Book your Vision Session" → `#book`.
    - Outline pill "Shop the collection" → `/shop`.
- **Mobile:** buttons stacked, full width (350px).

---

## Interactions summary
| Where | Behaviour |
|---|---|
| Header | Same shared sticky header as the homepage (transparent over the hero, solid after scrolling). |
| Hero | Copy fades in once; no slider. |
| Hero / service / final buttons | In-page anchors `#book`, `#services`, `#included` (the page uses `scroll-padding-top: header + 16px`). |
| Gallery | Hover zoom 1.035; click opens a lightbox modal with prev/next and Escape to close. |
| FAQ | Single-open accordion, "+" / "−", 0.3s height animation. |
| Form | Client-side validation, radio pills, success state; no network call. |
| Sections | Fade-and-rise on scroll (`reveal-ready`, 0.8s), as on the homepage. |
| Buttons | Global pill hover states (dark → beige with dark border; outline → dark fill). |

## Images the page needs (none are in the Shopify files yet, except the monogram)
`id-project-w2.jpg` (hero + gallery), `id-what-this-is.jpg`, `id-included.jpg`, `id-project-little-venice.jpg`, `id-project-grosvenor.jpg` (portrait), `id-project-dulwich.jpg`, `id-project-hampstead.jpg`, `id-project-chelsea.jpg`, `id-gulf-home.jpg`, `chelsea-boutique-storefront.jpg`, `monogram.png` (already uploaded).

## Notes for Step 2 (not acted on yet)
- **Current live template:** `templates/page.interior-design-v2.json` stacks these sections:
  - `bcs-hero`
  - `bcs-trust-bar` (3 blocks)
  - `bcs-split-feature`
  - `bcs-design-cards` (3 blocks)
  - `bcs-ways-to-work` (4 blocks)
  - `bcs-project-slider` (1 block)
  - `bcs-partnerships` (2 blocks)
  - `bcs-collage-cta` (8 blocks)
  - `bcs-contact-strip` (disabled)

  Several of these look like candidates for prototype blocks 1, 3, 4, 7 and 8. They're to be read before reuse.
- **File name clash:** `templates/page.interior-design.liquid` already exists, and Shopify cannot have both `page.interior-design.liquid` and `page.interior-design.json`. The task file asks for `page.interior-design.json`, so we need to decide whether to work in `page.interior-design-v2.json` (which you named as the current template) or retire the `.liquid` one.
- **Copy questions:** two possible conflicts to confirm against the live site before building:
  - Section 4's eyebrow and h2 are both "Our design services".
  - Phone formats differ: "+44 20 3371 7530" here vs "+44 (0)20 3371 7530" in the footer.
