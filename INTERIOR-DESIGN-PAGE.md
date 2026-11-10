# Task: Interior Design page (/interior-design)

Read `CLAUDE.md` first. Every rule there applies (duplicate theme only, no `shopify theme push`, no secrets, small Git commits, `bcs-` prefix, global classes, no rem, customizer-editable).

Goal: the Shopify page at `/pages/interior-design` looks and behaves exactly like the prototype page
https://babycotshop-prototype-aleksei-kirdiaev.vercel.app/interior-design (desktop 1440 and mobile 390).

## Step 1: Inventory the prototype (no code yet)
Open the prototype in the browser, scroll the whole page and write the result to `docs/interior-design-inventory.md`:
1. Every section in order: name, purpose, layout (columns, alignment), background colour, copy, images, buttons/links and where they point.
2. For each section, MEASURE with computed styles (do not guess): section padding top/bottom, container max-width, heading font-size/weight/line-height/letter-spacing, body size/line-height/colour, gap between items, border radius, image aspect ratios.
3. Mobile (390px, e.g. an iframe or devtools): how each section stacks, font-size changes, image ratios.
4. Any interaction: sliders, accordions, hover states, form fields, sticky elements.
Stop and show me the inventory before building.

## Step 2: Reuse before you build
Already in the theme: `bcs-banner` (split image/blush panel), `bcs-statement`, `bcs-product-carousel`, `bcs-trust-badges`, `bcs-newsletter`, `bcs-image`.
Also present but not built by us, so read before touching and never delete: `design-cards`, `gallery`, `project-slider`, `split-feature`, `ways-to-work`, `cta-banner`, `collage-cta`, `contact-strip`, `partnerships`, `directions`.
- If an existing section matches a prototype block, reuse it and add only the settings it lacks.
- Only build a new `sections/bcs-*.liquid` where nothing fits.
- Use `.bcs-btn`, `.bcs-link`, `.bcs-eyebrow`, `.bcs-h1`..`.bcs-h4`, `.bcs-display`, `.bcs-container` from `assets/bcs-global.css`. Read the current file first, never overwrite it, and say what you changed.

## Step 3: Build
- One section per prototype block, each with schema settings for: text, images (+ mobile image where it differs), links, colours (default to brand variables), padding top/bottom, and a presets entry.
- Section CSS in `{% stylesheet %}` (it loads BEFORE global CSS, so use higher specificity, e.g. `.bcs-x.bcs-x > .bcs-x__inner`), JS in `{% javascript %}`, no Liquid inside either.
- Avoid global rules that target generic children (`> *`).
- Create `templates/page.interior-design.json` stacking the sections in prototype order, with the prototype's copy as default values.
- Enquiry/contact form (if the prototype has one): use Shopify's `{% form 'contact' %}`. No third-party endpoints or keys.
- Commit after each section.

## Step 4: Verify
- `shopify theme dev`, open the page assigned to this template (Admin > Online Store > Pages > create "Interior Design", template `page.interior-design`).
- Compare against the prototype side by side at 1440 and 390. Check: fonts, button look, colours, spacing, image crops, no horizontal scroll, no console errors, header cart still works.
- Report what was measured, what matches, and anything you had to guess.

## Do not
- Push or publish. Touch the live theme. Overwrite `templates/index.json`, `config/settings_data.json` or `assets/bcs-global.css` wholesale.
- Add menu data (links stay placeholder).

## Ask me when
- The prototype copy conflicts with the live site's copy.
- A block needs content (images, case studies, pricing) that isn't in the prototype.
- You'd have to change a global class.
