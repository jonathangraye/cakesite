# Catalog

Active contributors: jonathangraye

The catalog is the price list built from the menu files at `astro build` time and published at `/catalog.json`. The basket page reads it to show prices, and the API Lambda prices every order from its own bundled copy, never from anything the browser sends.

## Purpose

Menu items are Markdown files with prices in pounds. The catalog turns them into one JSON document with integer pence, keyed by item id, that both the browser and the server can load without Astro. Because the Lambda reads a copy made during the same build, the prices a customer pays always match the menu that was deployed.

## Key abstractions

| Name | File | Description |
| --- | --- | --- |
| `CatalogVariant` | `src/lib/catalog.ts` | One size or pack option: `id`, `label`, `pricePence`. |
| `CatalogItem` | `src/lib/catalog.ts` | One menu item: `id`, `name`, `category`, `url`, `available`, `leadTimeDays`, `variants`. |
| `Catalog` | `src/lib/catalog.ts` | The whole document: `generatedAt` (ISO timestamp) and `items`, a record keyed by item id. |
| `toPence(pounds)` | `src/lib/catalog.ts` | `Math.round(pounds * 100)`, so `28.00` becomes `2800` and floating-point noise is rounded away. |
| `formatGBP(pence)` | `src/lib/catalog.ts` | Formats pence for display with a shared `Intl.NumberFormat('en-GB', { style: 'currency', currency: 'GBP' })`, so `1500` becomes `£15.00`. |
| `GET` | `src/pages/catalog.json.ts` | The Astro endpoint that builds the catalog from the `menu` collection. |
| `getCatalog()` | `lambda/checkout.ts` | Reads the bundled `catalog.json` once and caches it for the life of the Lambda instance. |

## Fields

| Field | Type | Source |
| --- | --- | --- |
| `generatedAt` | string | `new Date().toISOString()` when the endpoint runs during the build. Nothing reads it; it records when the file was built. |
| `items` | `Record<string, CatalogItem>` | One entry per menu file, keyed by the collection entry id (the file name without `.md`). |
| `items[id].id` | string | Same as the key. |
| `items[id].name` | string | `name` in the menu file. |
| `items[id].category` | string | `category` in the menu file. |
| `items[id].url` | string | `/menu/<id>/`, the product page. |
| `items[id].available` | boolean | `available` in the menu file (schema default `true`). |
| `items[id].leadTimeDays` | number | `leadTimeDays` in the menu file (schema default `2`, range 0 to 30). |
| `items[id].variants[]` | `CatalogVariant[]` | Each variant's `id` and `label`, and `pricePence` from `toPence(price)`. |

The menu schema and its defaults are in `src/content.config.ts`. See [Menu management](../features/menu-management.md) for how the files are written.

## How it works

### Building `/catalog.json`

`src/pages/catalog.json.ts` exports a `GET` handler. In a static build Astro calls it once and writes the result to `dist/catalog.json`. It loads every entry with `getCollection('menu')`, which already excludes files starting with `_` (such as `src/content/menu/_template.md`), and maps each one to a `CatalogItem`.

Unavailable items stay in the catalog with `available: false`. They are not filtered out, so the basket page and `validateOrder()` can tell "this item was withdrawn" apart from "this id never existed", and both give the customer a clear message.

With the current menu files, the catalog looks like this (the order of keys is not significant):

```json
{
  "generatedAt": "2026-11-01T19:10:00.000Z",
  "items": {
    "chocolate-fudge-cake": {
      "id": "chocolate-fudge-cake",
      "name": "Chocolate Fudge Cake",
      "category": "cakes",
      "url": "/menu/chocolate-fudge-cake/",
      "available": true,
      "leadTimeDays": 3,
      "variants": [
        { "id": "6-inch", "label": "6 inch (serves 8)", "pricePence": 2800 },
        { "id": "8-inch", "label": "8 inch (serves 14)", "pricePence": 3800 }
      ]
    },
    "lemon-drizzle-loaf": {
      "id": "lemon-drizzle-loaf",
      "name": "Lemon Drizzle Loaf",
      "category": "cakes",
      "url": "/menu/lemon-drizzle-loaf/",
      "available": true,
      "leadTimeDays": 2,
      "variants": [
        { "id": "whole-loaf", "label": "Whole loaf (serves 8)", "pricePence": 1400 }
      ]
    },
    "salted-caramel-cookies": {
      "id": "salted-caramel-cookies",
      "name": "Salted Caramel Cookies",
      "category": "cookies",
      "url": "/menu/salted-caramel-cookies/",
      "available": true,
      "leadTimeDays": 2,
      "variants": [
        { "id": "box-of-6", "label": "Box of 6", "pricePence": 1200 },
        { "id": "box-of-12", "label": "Box of 12", "pricePence": 2200 }
      ]
    }
  }
}
```

The `generatedAt` value above is illustrative. None of the current menu files set `available`, so all three default to `true`.

### Getting it to the Lambda

```mermaid
graph TD
  Menu["src/content/menu/*.md"] -->|"getCollection('menu')"| Endpoint["src/pages/catalog.json.ts"]
  Endpoint -->|astro build writes| Dist["dist/catalog.json"]
  Dist -->|s3 sync in deploy| Site["https://cake.graye.co.uk/catalog.json"]
  Dist -->|copyFileSync in build-lambda.mjs| Bundle["lambda/dist/api/catalog.json"]
  Bundle -->|zipped by Terraform| Lambda["cakesite-checkout Lambda"]
  Site -->|"fetch, cache: no-cache"| Basket["src/scripts/basket-page.ts"]
  Lambda -->|"getCatalog()"| Validate["validateOrder()"]
  Basket -->|local check| Validate
```

`scripts/build-lambda.mjs` runs after `astro build`. It exits with an error if `dist/catalog.json` is missing, bundles the Lambdas, then copies `dist/catalog.json` to `lambda/dist/api/catalog.json` so it sits next to the API Lambda bundle, `lambda/dist/api/index.mjs`. Terraform zips that folder.

At runtime `getCatalog()` in `lambda/checkout.ts` reads the file with `readFileSync(new URL('./catalog.json', import.meta.url))`, parses it, and keeps it in a module-level variable (`catalog ??= ...`). Later requests to the same warm instance reuse it.

### Consumers

| Consumer | What it does with the catalog |
| --- | --- |
| `src/scripts/basket-page.ts` | Fetches `/catalog.json` with `{ cache: 'no-cache' }` so a stale browser copy is revalidated. If the fetch fails it shows "We couldn't load the menu. Please refresh the page." `resolve()` matches each stored basket line to an item (checked with `Object.hasOwn`) and variant, and drops lines whose item is missing, unavailable or has lost that variant, telling the customer some items were removed. Line totals, the subtotal and the date picker limits come from the catalog. |
| `lambda/checkout.ts` | Passes the bundled catalog to `validateOrder()`, which prices each line from `pricePence`. Any price in the request body is ignored. |
| `src/lib/order-rules.ts` | `basketLeadTime()` reads `leadTimeDays` for each item id. `parseLine()` inside `validateOrder()` looks items up with `Object.hasOwn(catalog.items, id)`, so ids such as `__proto__` or `constructor` can't reach inherited properties of the object. |
| `src/pages/menu/[id].astro`, `src/components/ProductCard.astro` | Use `toPence()` and `formatGBP()` directly on the menu collection to show prices and "From" labels. They don't read `catalog.json`, but share the same conversion. |
| `src/pages/index.astro`, `src/pages/delivery.astro`, `src/scripts/order-summary.ts` | Use `formatGBP()` for the minimum order, zone fees and order totals. |

## Why the Lambda's copy is authoritative

The browser's copy only drives what the customer sees. The checkout request carries item ids, variant ids and quantities, and `lambda/checkout.ts` looks up the price itself, so a customer who edits the page or the request can't change what they pay. See [Security](../security.md).

This has two consequences:

- **The catalog only changes on deploy.** Editing a menu file changes nothing live until the pipeline rebuilds the site and the Lambda. Both copies come from the same build, so the public `/catalog.json` and the Lambda agree after each deploy.
- **Restart `npm run dev:api` after menu edits.** `npm run dev` serves `/catalog.json` from the live menu files, but `npm run dev:api` builds once (`astro build && node scripts/build-lambda.mjs`) and serves that bundle. Until you restart it, the local API prices orders from the old catalog and may reject items or variants the basket page shows. See [Getting started](../overview/getting-started.md).

## Integration points

- **Menu files** (`src/content/menu/*.md`, schema in `src/content.config.ts`) are the only input. The schema guarantees at least one variant, unique variant ids and prices with at most two decimal places, so `toPence()` is exact.
- **Delivery rules** use the catalog for lead times. See [Delivery rules](delivery-rules.md).
- **Stripe** receives the catalog's names, labels and `pricePence` as `price_data` line items built in `lambda/session.ts`. See [Basket and checkout](../features/basket-and-checkout.md).
- **CI** checks that `/catalog.json` returns 200 in the smoke test in `.github/workflows/ci.yml`.

## Entry points for modification

To add a field to the catalog, add it to `CatalogItem` or `CatalogVariant` in `src/lib/catalog.ts` and map it in `src/pages/catalog.json.ts`; TypeScript will point at any test fixture that needs updating (`tests/order-rules.test.ts` builds a catalog by hand). To change how prices are rounded or shown, edit `toPence()` or `formatGBP()`, which every page, script and Lambda shares. Remember that anything added here is public, because `/catalog.json` is served to everyone.

## Key source files

| File | Purpose |
| --- | --- |
| `src/lib/catalog.ts` | `Catalog` types, `toPence()`, `formatGBP()` |
| `src/pages/catalog.json.ts` | Builds `/catalog.json` from the menu collection |
| `src/content.config.ts` | Menu schema the catalog fields come from |
| `scripts/build-lambda.mjs` | Copies `dist/catalog.json` into the API Lambda bundle |
| `lambda/checkout.ts` | Loads the bundled catalog and validates orders against it |
| `src/scripts/basket-page.ts` | Fetches the public catalog and renders the basket |
| `src/lib/order-rules.ts` | `basketLeadTime()` and `validateOrder()`, which read the catalog |
