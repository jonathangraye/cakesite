# Storefront

Active contributors: jonathangraye

The storefront is the Astro site in `src/`. It is rendered to static HTML at build time and served from S3 through CloudFront, with three small browser scripts for the basket, checkout form and order summary.

## Purpose

The storefront shows the menu, product pages and delivery information, keeps the customer's basket in the browser, and hands the order to the [API Lambda](api-lambda.md) for payment. Everything it can work out in advance (prices, allergen lists, delivery copy) is computed during `astro build`, so the browser only runs code for things that depend on the customer.

## Directory layout

```
astro.config.mjs          site URL and the dev proxy for /api
tsconfig.json             extends astro/tsconfigs/strict
public/favicon.svg
src/
  site.ts                 site name, tagline, contact email
  layouts/Base.astro      shared page shell
  components/
    ProductCard.astro
    Icon.astro
    TrustStrip.astro
    DietaryBadges.astro
  pages/
    index.astro
    menu/index.astro
    menu/[id].astro
    basket.astro
    delivery.astro
    order/success.astro
    order/cancelled.astro
    404.astro
    catalog.json.ts
  scripts/
    basket.ts             localStorage basket store
    basket-page.ts        basket page and checkout form
    order-summary.ts      success page summary
  styles/global.css       the only stylesheet
```

Menu content (`src/content/menu/`, `src/content.config.ts`, `src/assets/menu/`) is covered in [Menu management](../features/menu-management.md).

## Key abstractions

| Name | File | Description |
| --- | --- | --- |
| `Base` layout | `src/layouts/Base.astro` | Page shell: head, announcement bar, header, footer and the basket count script. |
| `ProductCard` | `src/components/ProductCard.astro` | Linked card with photo, name, summary, price and dietary labels. |
| `Icon` | `src/components/Icon.astro` | Inline SVG icons from paths adapted from Lucide. |
| `TrustStrip` | `src/components/TrustStrip.astro` | Three reasons to order, shown on the home page. |
| `DietaryBadges` | `src/components/DietaryBadges.astro` | Pill list of dietary labels on product pages. |
| `site` | `src/site.ts` | `name`, `tagline` and `email` constants. |
| `BasketLine` | `src/scripts/basket.ts` | `{ id, variant, qty }`, one row of the stored basket. |
| Basket store | `src/scripts/basket.ts` | `readBasket`, `writeBasket`, `addToBasket`, `basketCount`, `clearBasket`. |
| `showOrderSummary()` | `src/scripts/order-summary.ts` | Fetches and renders the success-page summary. |

## How it works

### Build-time and browser code

Each `.astro` file has a frontmatter block (between `---` lines) that runs only during `astro build`. Pages use it to read the `menu` content collection with `getCollection()`, import `src/data/delivery.json`, and call helpers from `src/lib/` such as `formatGBP()`, `toPence()`, `deliveryDaysRange()` and `deliveryDaysSentence()`. The output is plain HTML with no runtime dependency on those values.

Browser code lives in `<script>` tags. Astro bundles each one with Vite into hashed files under `dist/_astro/`, which the deploy script uploads with a one-year immutable cache header (see [Deployment](../deployment.md)). The scripts import modules from `src/scripts/` and, in the case of `src/scripts/basket-page.ts`, from `src/lib/` and `src/data/delivery.json`. That is how the browser and the API Lambda end up running the same `validateOrder()`.

### Routes

| URL | File | What it shows | Browser scripts |
| --- | --- | --- | --- |
| `/` | `src/pages/index.astro` | Hero with the first featured item's photo, `TrustStrip`, up to three "Customer favourites" cards, "How ordering works" steps with delivery days and minimum order. | Basket count only |
| `/menu/` | `src/pages/menu/index.astro` | Every menu item grouped by category in `CATEGORIES` order, with section pills when there is more than one group. | Basket count only |
| `/menu/{id}/` | `src/pages/menu/[id].astro` | One page per menu item from `getStaticPaths()`: breadcrumb, photo, price, `DietaryBadges`, variant radio tiles, quantity stepper, add-to-basket form, facts list, Markdown body, allergens and ingredients accordions. | Inline add-to-basket script using `addToBasket()` |
| `/basket/` | `src/pages/basket.astro` | Basket lines and the checkout form (postcode, preferred date, notes, totals, errors). | `src/scripts/basket-page.ts` |
| `/delivery/` | `src/pages/delivery.astro` | Info cards (days, notice, booking window, minimum order), zones and fees table, closed dates. | Basket count only |
| `/order/success/` | `src/pages/order/success.astro` | Thank-you message and a hidden order summary filled in from the API. | `clearBasket()` and `showOrderSummary()` |
| `/order/cancelled/` | `src/pages/order/cancelled.astro` | "Payment cancelled", with a link back to the basket. | Basket count only |
| `/404.html` | `src/pages/404.astro` | "Page not found". CloudFront serves it for 403 and 404 responses. | Basket count only |
| `/catalog.json` | `src/pages/catalog.json.ts` | Static JSON endpoint: every item's id, name, category, URL, availability, lead time and variants in pence. | Not a page |

Every page includes the basket count script from `src/layouts/Base.astro`. URLs end in a slash because Astro writes `menu/index.html` and similar, and the CloudFront function `infra/functions/index-rewrite.js` adds `index.html` to directory-style requests.

Some details that are easy to miss:

- The home page only uses items with `available: true`, sorted by `sortOrder` then name. It shows featured items if any exist, otherwise the first three available items.
- The menu page includes unavailable items. `ProductCard` marks them with an "Unavailable" flag and "Currently unavailable" in place of the price.
- A product page with several variants shows "From" and the lowest price. Its notice line uses the larger of the item's `leadTimeDays` and `rules.minLeadDays`.

How menu files become these pages and `catalog.json` is in [Menu management](../features/menu-management.md) and [Catalog](../primitives/catalog.md).

### The layout

`src/layouts/Base.astro` takes two optional props, `title` and `description`. The page title becomes `{title} | cakesite`, or just the site name when `title` is missing, and `description` defaults to `site.tagline`.

- **Head.** `lang="en-GB"`, charset, viewport, title, meta description, `theme-color` `#fbf6ef` and the SVG favicon from `public/favicon.svg`.
- **Fonts.** The layout imports `@fontsource-variable/fraunces/full.css`, `@fontsource-variable/fraunces/full-italic.css` and `@fontsource-variable/dm-sans/index.css`. Astro bundles the font files with the site, so no request goes to a third-party font host. The "full" Fraunces files include the `SOFT` axis that `src/styles/global.css` sets on headings.
- **Announcement bar.** A `.announce` paragraph reads "Baked to order and delivered locally, {days}." with a "Check your postcode" link to `/delivery/`. The days come from `deliveryDaysRange(rules)`.
- **Header.** `.site-header` is sticky with a translucent cream background and blur. It holds the brand link and a `Main` nav with Menu, Delivery and a pill-shaped basket link. The basket link contains the `bag` icon, a "Basket" label and a `[data-basket-count]` badge that starts `hidden`.
- **Current page.** A link gets `aria-current="page"` when `Astro.url.pathname` starts with its `href`, which also covers product pages under `/menu/`.
- **Main.** `<main id="main" class="wrap">` wraps the page's slot.
- **Footer.** A cocoa-coloured footer with the brand and tagline, "Shop" and "Help" link lists, a mailto link to `site.email`, a plant-based and allergy note, and a copyright year computed at build time.

### Components

| Component | Props | Notes |
| --- | --- | --- |
| `src/components/ProductCard.astro` | `item: CollectionEntry<'menu'>` | Renders an `<article class="card">` linking to `/menu/{id}/`. The image is 640 px wide. Dietary labels are joined with " · ". |
| `src/components/Icon.astro` | `name` (one of `arrow`, `bag`, `calendar`, `check`, `clock`, `cross`, `leaf`, `minus`, `plus`, `search`, `truck`), `size` (default 20), `class` | 24 by 24 viewBox, `stroke="currentColor"`, so icons take the text colour. Always `aria-hidden="true"` and `focusable="false"`. |
| `src/components/TrustStrip.astro` | none | A full-width `.trust` section labelled "Why order from us" with three items: baked to order, 100% plant-based, local delivery (with delivery days). |
| `src/components/DietaryBadges.astro` | `dietary: Dietary[]` | Always shows a "Plant-based" badge, then one badge per label from `DIETARY_LABELS`. |

### Design system

All styling is in `src/styles/global.css`, imported once by `src/layouts/Base.astro`. There are no component-scoped `<style>` blocks.

Custom properties on `:root`:

| Property | Value | Used for |
| --- | --- | --- |
| `--cream` | `#fbf6ef` | Page background |
| `--oat` | `#f3eadf` | Bands, hero gradient, image placeholders |
| `--paper` | `#ffffff` | Cards, forms, tables |
| `--cocoa` | `#4a2f27` | Body text, footer background |
| `--cocoa-soft` | `#7a5a4f` | Secondary text |
| `--sage` | `#5f7d5a` | Buttons, focus outline, basket count |
| `--sage-dark` | `#48623f` | Links, eyebrows, button hover |
| `--sage-tint` | `#e7eee3` | Announcement bar, icon circles, plant-based badge |
| `--line` | `#e8ddd0` | Borders and dividers |
| `--error` | `#a23b2a` | Checkout error list |
| `--font-body` | `'DM Sans Variable'` with system fallbacks | Body text |
| `--font-display` | `'Fraunces Variable'` with Georgia fallbacks | Headings, brand, basket line names, hero tag |
| `--radius`, `--radius-sm` | `16px`, `10px` | Cards and inputs |
| `--shadow` | Two soft cocoa-tinted shadows | Hero image, checkout form, order summary |

The root font size is `106.25%` (17 px at the browser default).

Layout classes:

- `.wrap` centres content at a maximum width of 1160 px with 1.25rem side padding. `main.wrap` adds bottom padding and a minimum height.
- `.bleed` uses `margin-inline: calc(50% - 50vw)` so a section inside `main` spans the full viewport. `body { overflow-x: clip; }` stops that from causing a horizontal scrollbar. `.band` adds the oat background, and a band that is the last child of `main` pulls up to meet the footer.
- `.section` adds vertical padding, `.section-head` centres an eyebrow and heading, and `.section-foot` centres a closing link.
- `.grid` is `repeat(auto-fill, minmax(250px, 1fr))`. `.grid-feature` switches to `auto-fit`, so two or three featured cards stretch to fill the row instead of leaving empty columns.
- Page-specific blocks: `.hero`, `.steps`, `.page-head`, `.pills`, `.card`, `.product`, `.variant`, `.stepper`, `.accordion`, `.basket`, `.basket-line`, `.checkout-form`, `.totals`, `.info-cards`, `.zones`, `.status-page`, `.order-summary`.

Breakpoints are `min-width` queries for wider layouts (720 px for footer, trust strip and steps; 880 px for hero and product; 920 px for the two-column basket) and `max-width` queries for small screens (560 px for the header, 520 px for basket lines). On wide screens the product photo and the checkout form are `position: sticky`.

Global rules worth knowing:

- `[hidden] { display: none !important; }` so the `hidden` attribute always wins. Scripts rely on it to show and hide elements.
- `:focus-visible` draws a 3 px sage outline. Variant tiles show the same outline with `:has(input:focus-visible)`, and a selected tile gets a sage border with `:has(input:checked)`.
- `prefers-reduced-motion: reduce` turns off all transitions.

### Browser scripts

```mermaid
graph TD
    LS[("localStorage<br/>cakesite:basket:v1")]
    Store["src/scripts/basket.ts"]
    Count["Base.astro count script"]
    Add["menu/[id].astro add script"]
    Page["src/scripts/basket-page.ts"]
    Summary["src/scripts/order-summary.ts"]
    Cat["/catalog.json"]
    API["/api/checkout and /api/order"]

    Add -->|addToBasket| Store
    Page -->|readBasket, writeBasket| Store
    Summary -->|"GET /api/order"| API
    Store -->|read and write JSON| LS
    Store -->|"dispatch basket:change"| Count
    LS -->|"storage event (other tabs)"| Count
    Page -->|fetch| Cat
    Page -->|"POST /api/checkout"| API
```

`src/scripts/basket.ts` is the only code that touches storage. It stores an array of `BasketLine` objects under `cakesite:basket:v1`, drops anything that is not a valid line when reading, and returns an empty basket if the JSON is broken. Every write dispatches a `basket:change` event on `document`. `addToBasket()` merges a repeat of the same item and variant into one line and caps the quantity at the `maxQty` it is given.

The count script in `src/layouts/Base.astro` updates every `[data-basket-count]` element on load, on `basket:change` (same tab) and on the window `storage` event (another tab changed the basket). The badge is hidden when the count is zero.

The product page script wires the stepper buttons (`[data-step]`, clamped between 1 and `data-max-qty`) and the `[data-add-form]` submit, which calls `addToBasket()` and writes "Added to your basket." plus a "View basket" link into the `role="status"` element.

`src/scripts/basket-page.ts` fetches `/catalog.json` with `cache: 'no-cache'`, removes lines whose item or variant no longer exists or is unavailable (and says so), renders the lines and totals, sets the date picker's `min` and `max` from the delivery window, checks postcode and date on `change`, runs `validateOrder()` before posting to `/api/checkout`, and only follows the returned URL if it is on `https://checkout.stripe.com`. The full flow is in [Basket and checkout](../features/basket-and-checkout.md).

`src/pages/order/success.astro` calls `clearBasket()` and then `showOrderSummary()` from `src/scripts/order-summary.ts`, which reads `session_id` from the query string, calls `GET /api/order` and fills in the hidden `[data-summary]` section. If anything fails, it returns quietly and the page keeps its generic thank-you text. See [Order summary](../features/order-summary.md).

All of these scripts build DOM with `createElement` and `textContent`, never `innerHTML`.

### Images

Pages and `ProductCard` use the `Image` component from `astro:assets`. Menu files reference photos in `src/assets/menu/` through the schema's `image()` helper, and the build resizes them with sharp to the requested width: 960 px for the home hero, 1000 px on product pages and 640 px on cards. The hero and product images use `loading="eager"` because they are above the fold, and cards use the default lazy loading. Alt text comes from each item's required `imageAlt`.

### Accessibility

- A "Skip to content" link targets `<main id="main">`.
- Navigation uses `aria-current="page"`, the menu section pills sit in a `nav` labelled "Menu sections", and the product breadcrumb is a `nav` labelled "Breadcrumb".
- Each menu group is a `section` with `aria-labelledby` pointing at its heading.
- Icons are hidden from assistive technology. Icon-only stepper buttons have `aria-label`s, and each basket quantity input is labelled with the item and variant name.
- On screens up to 560 px wide, `.basket-label` is visually hidden with a clip rather than removed, so "Basket" is still announced.
- The checkout form uses real `<label>` elements, `aria-live="polite"` for field messages and `role="alert"` for the error list.
- The zones table uses `scope="col"` headers.

### Local development proxy

`astro.config.mjs` sets `site` to `https://cake.graye.co.uk` and adds a Vite dev server proxy from `/api` to `http://localhost:8787`. With `npm run dev` and `npm run dev:api` running together, the storefront on port 4321 calls the local Lambda server in `scripts/dev-api.mjs` using the same relative URLs it uses in production. See [Getting started](../overview/getting-started.md).

## Integration points

- **Menu content:** pages read the `menu` collection defined in `src/content.config.ts`. See [Menu management](../features/menu-management.md).
- **Shared logic:** `src/lib/catalog.ts`, `src/lib/order-rules.ts`, `src/lib/menu-options.ts` and `src/data/delivery.json`. See [Catalog](../primitives/catalog.md) and [Delivery rules](../primitives/delivery-rules.md).
- **API Lambda:** `POST /api/checkout` from the basket page and `GET /api/order` from the success page. See [API Lambda](api-lambda.md) and [API](../api.md).
- **Stripe:** the browser leaves for Stripe Checkout and comes back to `/order/success/?session_id=...` or `/order/cancelled/`. Those URLs are set in `lambda/session.ts`.
- **Hosting:** `dist/` is synced to S3 and served by CloudFront, which also serves `/404.html` for missing pages. See [Infrastructure](infrastructure.md) and [Deployment](../deployment.md).

## Entry points for modification

To add a page, create a file in `src/pages/` that wraps its content in `Base` and uses existing classes from `src/styles/global.css`. Add a nav link in the `nav` array in `src/layouts/Base.astro` if it needs one. For new browser behaviour, put the logic in a module under `src/scripts/`, find elements with `data-*` attributes and change the basket only through `src/scripts/basket.ts` so the header count stays in sync. Coding rules for this are in [Patterns and conventions](../how-to-contribute/patterns-and-conventions.md), and dependency versions are in [Dependencies](../reference/dependencies.md).

## Key source files

| File | Purpose |
| --- | --- |
| `src/layouts/Base.astro` | Page shell, fonts, header, footer, basket count script |
| `src/styles/global.css` | All styles and design tokens |
| `src/pages/index.astro` | Home page |
| `src/pages/menu/index.astro` | Menu grouped by category |
| `src/pages/menu/[id].astro` | Product pages and add-to-basket script |
| `src/pages/basket.astro` | Basket and checkout form markup |
| `src/pages/delivery.astro` | Delivery days, zones, fees and closed dates |
| `src/pages/order/success.astro` | Thank-you page and order summary |
| `src/pages/order/cancelled.astro` | Cancelled payment page |
| `src/pages/404.astro` | Not-found page |
| `src/pages/catalog.json.ts` | Builds `/catalog.json` |
| `src/components/ProductCard.astro` | Menu item card |
| `src/components/Icon.astro` | SVG icon set |
| `src/components/TrustStrip.astro` | Home page trust strip |
| `src/components/DietaryBadges.astro` | Dietary badges |
| `src/scripts/basket.ts` | Basket storage and `basket:change` event |
| `src/scripts/basket-page.ts` | Basket rendering, checks and checkout request |
| `src/scripts/order-summary.ts` | Success page summary |
| `src/site.ts` | Site name, tagline and email |
| `astro.config.mjs` | Site URL and `/api` dev proxy |
| `public/favicon.svg` | Favicon |
