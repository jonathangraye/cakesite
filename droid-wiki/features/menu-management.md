# Menu management

Active contributors: jonathangraye

The baker manages the menu by editing one Markdown file per bake in `src/content/menu/`. At build time Astro checks every file against a Zod schema, then generates the menu pages, the home page favourites and the `/catalog.json` price list that the API Lambda prices orders from. A mistake in a menu file stops the build, so a bad price or a missing allergen list never reaches the live site.

## Purpose

Menu files are the only place a bake's name, photo, sizes, prices, allergens and lead time are written down. Everything else (pages, the basket, Stripe line items) is derived from them. The format is meant to be edited by hand by someone who isn't a developer, which is why `src/content/menu/_template.md` documents every field in comments.

## Directory layout

```text
src/
├── content.config.ts          # The "menu" collection and its Zod schema
├── content/menu/
│   ├── _template.md           # Commented example, never published
│   ├── chocolate-fudge-cake.md
│   ├── lemon-drizzle-loaf.md
│   └── salted-caramel-cookies.md
├── assets/menu/               # Photos referenced by the menu files
├── lib/
│   ├── menu-options.ts        # Allergens, dietary labels, categories and their labels
│   └── catalog.ts             # Catalog types, toPence(), formatGBP()
├── components/ProductCard.astro
└── pages/
    ├── index.astro            # Home page "Customer favourites"
    ├── menu/index.astro       # Full menu, grouped by category
    ├── menu/[id].astro        # One page per menu item
    └── catalog.json.ts        # Builds /catalog.json
scripts/build-lambda.mjs       # Copies dist/catalog.json into the API Lambda bundle
```

## Key abstractions

| Name | File path | Description |
| --- | --- | --- |
| `menu` collection | `src/content.config.ts` | Astro content collection loaded with `glob({ pattern: ['**/*.md', '!**/_*.md'] })` from `src/content/menu`. |
| Menu schema | `src/content.config.ts` | `z.strictObject` that defines and validates every front matter field. |
| `slug` | `src/content.config.ts` | Regex for variant ids: lowercase letters, numbers and single hyphens. |
| `price` | `src/content.config.ts` | Positive number in pounds with at most two decimal places. |
| `ALLERGENS`, `ANIMAL_DERIVED`, `DIETARY`, `CATEGORIES` | `src/lib/menu-options.ts` | `as const` lists the schema builds its enums from. |
| `ALLERGEN_LABELS`, `DIETARY_LABELS`, `CATEGORY_LABELS` | `src/lib/menu-options.ts` | Display names for the pages. |
| `Catalog` | `src/lib/catalog.ts` | The shape of `/catalog.json`: `generatedAt` and `items` keyed by menu item id. |
| `toPence()` | `src/lib/catalog.ts` | Converts pounds to whole pence with `Math.round(pounds * 100)`. |

## How it works

```mermaid
graph TD
    Md["src/content/menu/*.md"] -->|"loaded by glob, _*.md skipped"| Schema["Zod schema in src/content.config.ts"]
    Img["src/assets/menu/*.png"] -->|"image() resolves path"| Schema
    Opts["src/lib/menu-options.ts"] -->|"enums"| Schema
    Schema -->|"invalid data"| Fail["astro build fails"]
    Schema -->|"getCollection('menu')"| Pages["menu/index.astro, menu/[id].astro, index.astro"]
    Schema -->|"getCollection('menu')"| CatTs["src/pages/catalog.json.ts"]
    CatTs -->|"writes"| CatJson["dist/catalog.json"]
    CatJson -->|"fetched by basket page"| Browser["Browser"]
    CatJson -->|"copied by scripts/build-lambda.mjs"| Lambda["lambda/dist/api/catalog.json"]
```

### Adding, editing and hiding items

To add a bake, copy `src/content/menu/_template.md` to a new file in the same folder. The file name (without `.md`) becomes the item id and its URL, so `src/content/menu/chocolate-fudge-cake.md` is published at `/menu/chocolate-fudge-cake/`. Files whose names start with `_` are excluded by the loader pattern, which is how the template stays off the site.

The body of the file below the front matter is ordinary Markdown. It is rendered on the product page with `render(item)` in `src/pages/menu/[id].astro`.

To hide an item without deleting it, set `available: false`. The item keeps its page and its card on the full menu, but:

- The product page shows "Currently unavailable" instead of a price and replaces the add-to-basket form with a notice (`src/pages/menu/[id].astro`).
- `src/components/ProductCard.astro` adds an "Unavailable" flag to the card.
- The home page leaves it out, because `src/pages/index.astro` loads the collection with the filter `(i) => i.data.available`.
- `/catalog.json` still lists it with `available: false`, so the basket page drops it from any basket and `validateOrder()` in `src/lib/order-rules.ts` rejects it. See [Basket and checkout](basket-and-checkout.md).

Deleting a file removes the item from the next build entirely. Any basket that still holds it loses that line the next time the basket page loads.

### Schema rules

The schema in `src/content.config.ts` uses `z.strictObject`, both for the item and for each variant. Any field that isn't listed below is rejected, so a typo such as `leadtimeDays` fails the build instead of being silently ignored.

| Field | Rule | Default |
| --- | --- | --- |
| `name` | String, 2 to 60 characters. | Required |
| `summary` | String, 10 to 160 characters. Used on cards and as the page description. | Required |
| `category` | One of `CATEGORIES`: `cakes`, `cupcakes`, `cookies`, `brownies-and-bars`, `breads`, `pastries`. | Required |
| `image` | Astro `image()` helper: a relative path to an image file, which must exist. | Required |
| `imageAlt` | String, at least 5 characters. | Required |
| `variants` | Array of `{ id, label, price }`, at least one ("Add at least one variant with a price."), with unique ids ("Each variant needs a unique id."). | Required |
| `variants[].id` | Matches `^[a-z0-9]+(?:-[a-z0-9]+)*$`, for example `8-inch`. | Required |
| `variants[].label` | String, 1 to 40 characters. | Required |
| `variants[].price` | Positive number in pounds with at most two decimal places. `24.505` fails with "Prices can have at most 2 decimal places, for example 24.50." | Required |
| `allergens` | Array of `ALLERGENS` (the 14 UK allergens). Must not include any of `ANIMAL_DERIVED` (`crustaceans`, `eggs`, `fish`, `milk`, `molluscs`). Use `[]` for none. | Required |
| `mayContain` | Array of `ALLERGENS`. Animal-derived allergens are allowed here, for shared-kitchen warnings. | `[]` |
| `dietary` | Array of `DIETARY`: `gluten-free`, `nut-free`, `soya-free`, `refined-sugar-free`. | `[]` |
| `ingredients` | String, at least 5 characters. The template asks for allergens in capitals. | Required |
| `leadTimeDays` | Integer from 0 to 30. Days of notice the item needs. | `2` |
| `available` | Boolean. `false` hides the add-to-basket form and blocks checkout. | `true` |
| `featured` | Boolean. `true` puts the item in "Customer favourites" on the home page. | `false` |
| `sortOrder` | Integer. Lower numbers appear first within a category. | `100` |

The price check is `Math.abs(p * 100 - Math.round(p * 100)) < 1e-6`, which tolerates floating-point noise in values like `24.50` while rejecting a third decimal place. The animal-derived check has its own message telling the editor to use `mayContain` instead, because every item on the site is plant-based.

An item's `leadTimeDays` can be lower than `minLeadDays` in `src/data/delivery.json` (currently 2), but the larger of the two always wins. The product page shows `Math.max(d.leadTimeDays, rules.minLeadDays)` in its "Order at least N days before" line, and `deliveryWindow()` in `src/lib/order-rules.ts` applies the same maximum when the basket picks dates. See [Delivery rules](../primitives/delivery-rules.md).

### Images

Photos live in `src/assets/menu/` and are referenced from front matter with a relative path such as `../../assets/menu/chocolate-fudge-cake.png`. The template suggests landscape 4:3, for example 1600x1200. Because the field uses Astro's `image()` schema helper, the pages render it with the `<Image>` component from `astro:assets`, which resizes and optimises it with sharp at build time:

- `src/pages/menu/[id].astro` renders it at `width={1000}` with `loading="eager"`.
- `src/components/ProductCard.astro` renders it at `width={640}`.
- `src/pages/index.astro` renders the hero item at `width={960}` with `loading="eager"`.

`src/assets/menu/example.png` exists only so that `src/content/menu/_template.md` points at a real file.

### Page generation

**Full menu.** `src/pages/menu/index.astro` loads every item (available or not) and sorts by `sortOrder`, then by `name` with `localeCompare`. It then walks `CATEGORIES` in order, so sections always appear as cakes, cupcakes, cookies, brownies and bars, breads, pastries. Empty categories are dropped. When more than one section has items, a row of pill links to each section's anchor (`#cakes` and so on) appears under the heading. Each item is a `ProductCard`, which shows "From £x" when there is more than one variant.

**Product pages.** `getStaticPaths()` in `src/pages/menu/[id].astro` returns one path per collection entry, using `item.id` as the `id` parameter. The page shows the breadcrumb, image, price, summary, dietary badges, variant radio tiles (the first is checked), a quantity stepper capped at `maxQuantityPerLine` from `src/data/delivery.json`, delivery facts, the Markdown body, and accordions for allergens and ingredients. Allergens are listed with `ALLERGEN_LABELS`. If `allergens` is empty the page says "Contains none of the 14 major allergens."

**Home page.** `src/pages/index.astro` loads only available items, sorts them the same way, and keeps those with `featured: true`. It shows the first three. If no available item is featured, it falls back to the first three available items. The first item shown also becomes the hero image, labelled "Customer favourite".

### The catalog

`src/pages/catalog.json.ts` is a static `GET` endpoint, so `astro build` writes its output to `dist/catalog.json`. It turns every collection entry into a `CatalogItem` with `id`, `name`, `category`, `url` (`/menu/<id>/`), `available`, `leadTimeDays` and `variants`, where each variant's price is converted with `toPence()`. From this point on every amount is whole pence.

`scripts/build-lambda.mjs` refuses to run if `dist/catalog.json` is missing, then copies it to `lambda/dist/api/catalog.json` next to the bundled API Lambda. `lambda/checkout.ts` reads that file once per warm Lambda and prices orders from it. This means a menu or price change takes effect for checkout only after a full build and deploy, and that the browser can't change a price. See [Catalog](../primitives/catalog.md).

### When the build fails

`npm run build` runs `astro build` first. Astro validates each menu file against the schema while loading the collection, and any failure stops the build with the file and field named, as the template's header comment promises. Common causes are a missing required field, an unknown field rejected by `strictObject`, a category or allergen that isn't in `src/lib/menu-options.ts`, a price with three decimal places, `milk` or `eggs` in `allergens`, or an image path that doesn't resolve. The CI check job in `.github/workflows/ci.yml` runs the same build on pull requests and pushes to `main`, and the deploy job needs it to pass, so a broken menu file can't be deployed. See [Deployment](../deployment.md).

## Integration points

- **Basket page.** `src/scripts/basket-page.ts` fetches `/catalog.json` to price lines, drop unavailable items and work out the lead time. See [Basket and checkout](basket-and-checkout.md).
- **API Lambda.** `lambda/checkout.ts` validates and prices every order against the bundled copy of the catalog. See [API Lambda](../systems/api-lambda.md).
- **Stripe.** Item names and variant labels from the catalog become Stripe line item names, such as "Chocolate Fudge Cake (6 inch (serves 8))", in `lambda/session.ts`.
- **Delivery rules.** `minLeadDays` and `maxQuantityPerLine` in `src/data/delivery.json` affect what the product page shows. See [Delivery rules](../primitives/delivery-rules.md).

## Entry points for modification

To change a bake, edit its file in `src/content/menu/` and run `npm run build` to check it. To add a field, add it to the schema in `src/content.config.ts`, document it in `src/content/menu/_template.md`, and, if checkout needs it, add it to `CatalogItem` in `src/lib/catalog.ts` and to `src/pages/catalog.json.ts`. To add a category, allergen or dietary label, extend the list and its label map in `src/lib/menu-options.ts`; the schema and pages pick it up from there.

## Key source files

| File | Purpose |
| --- | --- |
| `src/content.config.ts` | Defines the `menu` collection, its loader pattern and the Zod schema. |
| `src/content/menu/_template.md` | Commented example of every field, for copying. |
| `src/lib/menu-options.ts` | Allergen, animal-derived, dietary and category lists with display labels. |
| `src/lib/catalog.ts` | `Catalog` types, `toPence()` and `formatGBP()`. |
| `src/pages/menu/index.astro` | Full menu grouped by category and sorted by `sortOrder` then name. |
| `src/pages/menu/[id].astro` | One product page per item, with the add-to-basket form. |
| `src/pages/index.astro` | Home page hero and featured items. |
| `src/components/ProductCard.astro` | Card with image, summary, price label and dietary labels. |
| `src/pages/catalog.json.ts` | Builds `/catalog.json` from the collection, in pence. |
| `scripts/build-lambda.mjs` | Copies `dist/catalog.json` into `lambda/dist/api/`. |
