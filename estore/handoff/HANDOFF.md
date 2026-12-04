# Genuine Store — developer handoff (WooCommerce)

**Site:** cauleyferrari.com (WordPress 6.8 + Elementor Pro, theme `aan`). WooCommerce is not installed yet.
**What:** an online store for Ferrari Genuine parts, accessories, apparel and collectibles, built **inside** the Cauley site.
**Status:** approved by the client for build, Dec 2026.
**Approved reference (source of truth):** https://aan-git.github.io/FERRARI_PROJECTS/estore/v3/
(repo `AAN-git/FERRARI_PROJECTS`, folder `estore/v3/`; this package is `estore/handoff/`).

The reference is a static HTML build of the store pages inside a 1:1 copy of Cauley's header
and footer. Build the same pages as WooCommerce templates and match them at 1440 and 390.
Where this document and the reference disagree, the reference wins. Tell us when that happens.

Only **v3** is approved. The other folders in `estore/` (`index.html` at the root, `v2/`,
`standalone/`) are earlier rounds. Do not build from them.

---

## 0. Scope

**In scope:**
- install and configure WooCommerce (Stripe, FedEx/UPS live rates, US addresses only, incl. Alaska and Hawaii);
- the store templates in §2, skinned as in the reference;
- one store stylesheet and one store script, enqueued **only on WooCommerce pages** (`is_woocommerce() || is_cart() || is_checkout() || is_account_page()`, plus the mini-cart, which appears site-wide in the store bar);
- two menu changes in WP admin (§5).

**Do not touch:**
- the header and footer markup or CSS. The store bar (§2.1) sits **under** the existing header; it is not part of it;
- any other page or template;
- global theme CSS. Scope everything under a store wrapper class (e.g. `.gs-store`) or WooCommerce's body classes.

**Copy rules:**
- All wording is in `COPY.md`, generated from the approved pages. Paste it exactly.
- Product names, categories, descriptions and prices are **placeholders** from a sample catalogue of 25 products. Cauley supplies the real ones. Never publish a placeholder price.
- Lines that say "TBC" (consent text, returns policy, part numbers, promotion copy) are waiting for Cauley. Keep the slot; do not invent the text.

---

## 1. What is in this folder

```
HANDOFF.md      this document
COPY.md         every word on every template, in page order, with heading levels,
                links/buttons/fields marked; page titles + meta; the sample catalogue
screens/        reference renders, static state (reduced motion), 1440 / 768 / 390:
                01-home · 02-shop · 03-product-part · 04-product-lifestyle ·
                05-bag-drawer (1440, 390) · 06-bag · 07-checkout-delivery ·
                08-checkout-payment · 09-order-confirmed
```

The approved build itself is one level up, in `estore/`. Use it as the reference for markup,
CSS values and behaviour:

| Path | What |
|---|---|
| `v3/*.html` | the approved pages (generated — read them, do not edit them) |
| `assets/css/tokens.css` | Ferrari Momentum tokens: colours, spacing, motion, container |
| `assets/css/store.css` | base, type, buttons, ring link, store bar, home hero, home sections, product tile |
| `assets/css/store-pages.css` | mega menus, listing, product page, request slide-in, fields |
| `assets/css/store-feat.css` | home "2 Featured" banner slider |
| `assets/css/store-checkout.css` | bag drawer, bag, checkout, confirmation |
| `assets/css/cauley-site.css` | **mockup only** — the copy of Cauley's header/footer. Do not port |
| `assets/js/store.js` · `store-pages.js` · `store-feat.js` · `store-checkout.js` | hero carousel, mega menus, listing filters, product page, slide-in, Featured slider, bag/checkout (mock logic) |
| `assets/fonts/` | Ferrari Sans WOFF2 (the site already loads Ferrari Sans; reuse the theme's) |
| `assets/img/` | the store images (§4) |
| `data/catalog.json` | the 25 sample products (placeholders) |

The JS in the mockup fakes the cart in `sessionStorage`. In WordPress, WooCommerce owns cart,
stock and totals. Port the **behaviour and look**, not the mock logic.

---

## 2. Templates

| Reference page | WooCommerce | Notes |
|---|---|---|
| `index.html` — store home | Shop page set as a custom store front (page template or `archive-product.php` with a front block) | §2.2 |
| `shop.html` — all products | `archive-product.php` | the department and sub-category pages use the same template (`product_cat` archives) |
| `product-*.html` | `single-product.php` / `content-single-product.php` | part and lifestyle items share one template |
| bag drawer `#bagd` (every page) | mini-cart (`cart/mini-cart.php`) + cart fragments | opens from the bag icon and after "Add to bag" |
| `bag.html` | `cart/cart.php` | |
| `checkout.html` | `checkout/form-checkout.php` | Delivery and Payment on **one** page |
| `order-confirmed.html` | `checkout/thankyou.php` | |
| request slide-in `#request` (every page) | the theme's existing `.popup-fr` slide-in + a form | §2.6 |

### 2.1 Store bar (every store page)

White bar, 64px high, `position: sticky; top: 0`, directly under Cauley's header (which is
`position: absolute`; the store pages need a `#181818` ground under it, as in the reference).
- Left: "GENUINE STORE / Cauley Ferrari" → store home.
- Middle: New in · Parts · Accessories · Apparel · Collectibles · Sale. Parts / Accessories /
  Apparel / Collectibles open a **mega menu** on hover/focus (≥961px): column 1 "By category"
  with counts, column 2 "Highlights" (New in, On sale), right half a lifestyle photo with a
  "Shop …" caption. Switching between items is instant; only the first open fades (200ms).
- Right: search, account, bag with a red count badge (mini-cart).
- Edges follow the header's logo line, not the page container: padding `0 32px 0 64px`,
  left 40px at ≤1400, `0 8px 0 48px` at ≤1024.
- ≤960px: no mega menus. The departments become a horizontally scrollable second row.

### 2.2 Store home — sections top to bottom

| # | Section | Ground | Content |
|---|---|---|---|
| 0 | Hero carousel | `#181818` | 2 slides, split: copy left, photo right (≥961); photo on top, copy below (≤960). Slide 1 = store intro (H1), slide 2 = **promotion slot** Cauley manages (image, title, text, one button). Pause button, dots, counter. Autoplay every 7s; it stops on hover/focus and with reduced motion; visible pause button. Type never sits on the photo |
| 1 | Four departments | white | marker `1 —— The store`, H2, 4 equal columns: image card, H3, text, sub-category links with counts, ring link |
| 2 | Our selection (Featured) | white | marker `2 —— Featured`, H2, banner slider: one 8:3 banner per slide at content width, label + short title bottom-left, manual arrows, no autoplay; ≤960 4:3 crops at 86% width so the next one peeks. Each banner links to a product or category — **editable by Cauley** (image, label, title, link) |
| 3 | New in the store | `#181818` | marker `3 —— New in`, H2, horizontal rail of product tiles (products flagged "new") |
| 4 | Parts desk | white | marker `4 —— Parts desk`, H2 "Looking for a part that is not listed?", text, "Request a part" (opens §2.6 with "Find a part"), phone, then 4 facts: Genuine · Shipping · Sold out · Payment |

### 2.3 Listing (`archive-product`)

DWS pre-listing pattern:
- breadcrumbs → H1 + result count → filter chips (departments, then sub-categories, with counts) →
  sticky toolbar (Refine button with active-filter badge, active filters summary, Sort select) →
  grid.
- Grid: 2 columns, 3 at ≥961, 4 at ≥1281; gap 48 × 24 (32 × 16 at ≤600).
- A dark **service card** (Parts desk · "Request a part") takes the 8th grid cell (end of row 2 at 4 columns). It shows on All products and Parts only, and hides when filters leave no results.
- Refine panel: left slide-in, 480px, sticky "Clear all" + "Show N results".
- Empty state: "No products match these filters" + "Clear all filters".
- **No model filter.** Cauley will not tag products by model (decision, Nov 2026).
- Sort and filters can be WooCommerce's own query args; keep the look.

### 2.4 Product page

- ≥961: image 7fr / info 5fr, gap 64, info column sticky (top 96px).
- Info: breadcrumb → H1 (28px caps) → short line (e.g. "For 296 GTB" — this is free text from
  the product's short description, **not** a model attribute) → price (+ crossed-out regular price on sale) →
  stock status (green dot "In stock" / grey "Sold out") → qty − / + and **Add to bag** (red) →
  "Request information" (outline).
- **Sold out:** the item stays visible; the main button becomes **"Enquire or backorder"** and opens
  §2.6 with "Backorder" preselected. Do not hide sold-out products.
- Facts list: Department · Category · Part number (parts only) · Shipping · Payment.
- Accordions: Description · Shipping & returns.
- "You may also like": 4 tiles from the same department (3 at 961–1280).
- ≤960: sticky bottom bar — red main button + square phone button.

### 2.5 Bag drawer, bag, checkout, confirmation

The pattern is Ferrari Store's own flow (store.ferrari.com): drawer → stepper
**1 Bag · 2 Delivery · 3 Payment · 4 Confirmation** → grey "Order summary" panel on the right.
- **Drawer:** right panel 480px; "Added to your bag: …" line after an add; lines (96px photo,
  category, name, price, qty, Remove); subtotal; **Checkout** (red) + **View bag**; empty state.
- **Bag (`cart.php`):** lines with 140px photos, price right; summary: Subtotal, Shipping and Sales tax
  "Next step", Total, Checkout, "Secure checkout · Stripe · US incl. AK/HI", help line.
- **Checkout (`form-checkout.php`):** Contact (email, phone) → US shipping address (50 states + DC) →
  shipping method from **live FedEx/UPS rates** → "Continue to payment" collapses Delivery into a recap
  with **Edit** → Payment: **Stripe Payment Element** styled to the reference (underlined fields),
  "Billing same as shipping" checkbox (else billing fields), terms consent → **Place order**.
  ≤960: the summary collapses to one line above the form.
- **Confirmation (`thankyou.php`):** name, email, ship-to, method, card last 4; "What happens next"
  (email · prepared at Cauley, the parts desk confirms fit · shipped with tracking); order lines.
- Fields are the underlined `.fld` pattern with a floating label (`store-pages.css`). Errors: red text
  under the field, `aria-invalid`, summary line above the button.

### 2.6 Request slide-in (every store page)

Cauley's own `.popup-fr` slide-in (right, 50vw, max 855px, close button 64px outside the panel).
Request type chips: **Information · Backorder · Find a part**; First name, Last name, Email, Phone,
Message, consent checkbox (text TBC) → Send → "Request sent" state. Opened by: Request information
(product), Enquire or backorder (sold out, preselects Backorder, carries the product name), Request a
part (home + listing service card, preselects Find a part). Send it to the same place the site's
other lead forms go (Matt to confirm the endpoint).

---

## 3. Copy

Everything is in **`COPY.md`**, template by template, in page order, including the page titles and
meta descriptions. `UPPERCASE` on screen is CSS `text-transform`; type the words as written in COPY.md.

---

## 4. Images

| Where | Files (`estore/assets/img/`) | Notes |
|---|---|---|
| Product photos | `products/*.jpg` — 1400×1795, flat `#EDEDEF` ground | **Placeholders** from store.ferrari.com, for the mockup. Real products get Cauley's photos. `products/SOURCES.md` lists every source |
| Hero slides | `hero-store-{800,1440,2400}.jpg`, `hero-yearend-{…}.jpg` | slide 2 is the promotion slot; Cauley replaces it |
| Departments | `products/dept-parts-suspension.jpg`, `acc-duffle-qcycle-nylon.jpg`, `app-jacket-quilted-down.jpg`, `col-model-enzo-1-18.jpg` | image per `product_cat` (term thumbnail) |
| Featured banners | `featured-v3/*` (desktop 8:3), `featured-v2/*` + `featured-v3/pillow-bag-m-*` (≤960, 4:3) | editable slides; the reference markup shows the `<picture>` sources |
| Mega menu photos | `mega/mega-{parts,accessories,apparel,collectibles}.jpg` | one per department |
| Header/footer SVGs | `cauley-*.svg` | mockup copies of the theme's own; use the theme's |

**Product photo rule.** Cauley will shoot products in-house; quality will vary. Every product image sits
on one ground: the tile and the gallery are `#EDEDEF` at **1400:1795**, `object-fit: contain`. Cauley's
photos must be cut out (or shot) on that ground, or the tile has to normalise them. Items without a photo show
the grey "Parts photo supplied by Cauley" placeholder. Never use generated images of products for sale.

Lazy-load everything below the first screen. The hero's first slide image loads eagerly with
`fetchpriority="high"`.

---

## 5. Links and menus

**Menu changes (WP admin › Menus, no code):**
1. Main menu: **GENUINE STORE** replaces **NEWS & EVENTS** as the 8th item (9 items collide with the
   logo at 1440). Dropdown: Parts · Accessories · Apparel · Collectibles · Sale → their store categories.
   News & Events moves under About Us (it stays in the footer).
2. Footer: add a **Genuine Store** column (same items).

**In the store:**

| Label | Target |
|---|---|
| Store bar name, every Cauley logo on store pages | store home (the reference links them all to the store home; on the live site the header/footer logos keep linking to the site home — **do not change the theme**) |
| Departments, sub-categories, "Shop …", "View all …" | `product_cat` archives |
| New in | listing filtered to new products |
| Sale | listing filtered to items on sale |
| Featured banners, hero buttons | set per slide by Cauley |
| Phone | `tel:+12485389600` — (248) 538-9600 |
| Request information / Enquire or backorder / Request a part | §2.6 slide-in |

---

## 6. Build it from the theme's own components

| Reference | Use on the live site |
|---|---|
| Red button `.btn--primary` | theme `fr-primary-btn` (`fr-btn--md`) |
| Outline button `.btn--tertiary` (white ground) | `fr-tiertiary-btn` light variant |
| Outline white button `.btn--light` (dark ground) | `fr-tiertiary-btn` dark variant, with `fr-btn__icon` chevron |
| Ring link "Shop …" `.link` + `.ring` | `fr-rollover-btn fr-btn--sm` + `fr-btn__progress-ring` |
| Section marker `.chapter` (`1 —— NAME`) | the home page's `.section_title` (a label, not a heading: `<p>`) |
| Request slide-in | the theme's `.popup-fr` |
| Header / footer | unchanged theme chrome |

Everything else is new to the site and goes in the store stylesheet: store bar + mega menus,
hero carousel, department cards, Featured slider, product tile, listing chips/toolbar/Refine panel,
product page, drawer, bag, checkout, confirmation. Values in §7; the full rules are in the reference CSS.

---

## 7. Layout and type specs

**Breakpoints:** 1601 · 1281 · 961 · 768 · 601 (min-width). ≤960 is the touch/mobile layout.

**Container (Momentum `f-container--l`):** max content width 1008px, 1216 at ≥1281, 1376 at ≥1601;
side padding 24px, 32 at ≥601, 48 at ≥961. The store bar alone follows the header's edges (§2.1).

**Spacing:** 4 · 8 · 16 · 24 · 32 · 48 · 64 · 96 · 128 px. Sections: 64px top/bottom, 96 at ≥961.
Section head (marker + H2) → content: 48px, 64 at ≥961.

**Colours (Momentum):**

| Use | Value |
|---|---|
| Text / dark ground | `#181818` |
| Body secondary / muted / labels | `#303030` / `#666` / `#8f8f8f` |
| Lines | `#d2d2d2` |
| Light panel (order summary, drawer note) | `#f7f7f7` |
| Product photo ground | `#EDEDEF` |
| Red button | `linear-gradient(180deg,#a00c01 0%,#da291c 64%)`; hover `#b01e0a`; active `#9d2211` |
| Marker, badges, focus | Rosso Corsa `#da291c` (`#f13a2c` on dark) |
| In stock | `#00873e` |

**Type (Ferrari Sans 400 and 500; 300 Light only for the mega-menu links):**

| Role | Mobile → ≥961 | Weight | Case |
|---|---|---|---|
| Hero H1 / display | 28 → 48px, lh 1.25 (40px / 1.1 at 961–1280) | 500 | caps |
| Section H2 | 24 → 36px, lh 1.1 | 500 | caps |
| H3 | 22 → 28px, lh 1.2 | 500 | caps |
| Product H1 | 24 → 28px | 500 | caps |
| Price | 20px (PDP), 14–16px (tiles, bag) | 500 | — |
| Pretitle | 16px | 500 | — |
| Body | **14px** / 1.6 | 400 | — |
| Marker, buttons, links, labels | 12px, ls .6px–.05em | 400 | caps |

**Buttons:** square (radius 0), 12px caps, padding 24 × 32, min-width 200 (250 at ≥601).

Body text is never below 14px. Touch targets at least 44px.

---

## 8. Motion — Ferrari Momentum: Fade and Slide only

No entrance animations on scroll. Do not use Elementor's Entrance Animations.

| Element | Motion | Duration / easing |
|---|---|---|
| Hero slides | crossfade | 600ms `cubic-bezier(0,0,.38,1)` |
| Mega menu | first open fades; switching is instant | 200ms |
| Store bar active item | 2px underline scales in | 400ms |
| Drawer, Refine panel, request slide-in | panel slides in from its side, backdrop fades | 400–500ms |
| Image hover (departments, Featured, mega) | slow zoom | 3s |
| Product tile hover | photo scales slightly | 600ms |
| Ring link hover | red stroke runs round the ring | 400ms |

With `prefers-reduced-motion: reduce`: every transition is off, the hero does not autoplay,
nothing is hidden.

---

## 9. Accessibility (WCAG 2.2 AA)

- One H1 per page. Markers are not headings.
- Hero carousel: `aria-roledescription="carousel"`, pause button, dots as buttons with labels.
- Mega menus open on focus as well as hover; Escape closes; the trigger stays a real link.
- Drawer, Refine and request slide-in: focus moves into the panel, is trapped while open, returns to the
  trigger on close; Escape closes.
- Form fields have real `<label>`s; errors are announced (`aria-invalid` + `aria-describedby`).
- Visible focus: 2px `#da291c` outline, offset 4px.
- Alt texts as in the reference; decorative images `alt=""`.
- Contrast: body `#181818`/`#303030` on white; muted labels `#666` (5.7:1) — `#8f8f8f` only for 12px+ labels on white where the reference uses it.

---

## 10. Acceptance checklist

Compare with the reference at **1920, 1440, 1024, 768, 390**. Use `screens/` for the static state.

- [ ] Copy matches `COPY.md`; no placeholder price goes live.
- [ ] Store bar sticky under the header, mega menus work by mouse and keyboard, mobile second row scrolls.
- [ ] Home section order and grounds: hero dark / white / white / dark / white.
- [ ] Listing: chips, sticky toolbar, Refine, sort, empty state; **no model filter** anywhere.
- [ ] Product page: sold-out item stays visible with "Enquire or backorder"; mobile sticky bar.
- [ ] Full order with Stripe test mode: add → drawer → bag → checkout → live FedEx/UPS rate → pay → thank-you.
      Alaska and Hawaii addresses get rates.
- [ ] Request slide-in sends for all three types and shows the "Request sent" state.
- [ ] No horizontal scroll at any width (measure `scrollWidth`).
- [ ] Reduced motion: nothing moves, nothing hidden.
- [ ] No console errors; images lazy-load below the fold.
- [ ] Header, footer and every non-store page unchanged (apart from the two menu edits in §5).

---

## 11. Open items (Cauley / AAN)

1. **Ferrari approval.** Kirsten to confirm with Ferrari: the name "Genuine Store", selling apparel and
   collectibles next to Genuine parts.
2. **Image rights.** The product, Featured and mega photos are Ferrari Store's own, used as placeholders.
   Confirm before launch, including the Leclerc / Hamilton Team Replica banner (driver image rights).
3. **Products.** Real catalogue (25–50 items at launch): names, descriptions, part numbers, prices, stock,
   photos. 8 parts have no photo yet.
4. **Legal copy.** Form consent text, returns policy, terms — TBC by Cauley.
5. **Payments and shipping.** Stripe account and FedEx/UPS accounts with live rates (Cauley).
6. **Request form endpoint.** Where the slide-in requests go (Matt).

Questions: reply on the ticket. Anything not covered here, follow the reference build.
