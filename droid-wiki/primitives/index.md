# Primitives

Active contributors: jonathangraye

Primitives are the shared data shapes and rules that three or more parts of cakesite depend on. Change one and you change the storefront pages, the browser scripts, the Lambdas and the tests at the same time, so read the page for a primitive before editing it.

## Purpose

cakesite keeps its business rules in a few small modules that every runtime imports, instead of copying logic between the browser and the server. This section documents those modules: what they contain, how they behave, and who uses them. Feature and system pages link here rather than repeating the details.

## What counts as a primitive

A data shape or rule set qualifies when it is defined once and imported by at least three of these consumers:

- Astro pages and components in `src/pages/`, `src/layouts/` and `src/components/` (build time)
- Browser scripts in `src/scripts/`
- The API Lambda (`lambda/api.ts`, `lambda/checkout.ts`, `lambda/session.ts`, `lambda/order-summary.ts`)
- The webhook Lambda (`lambda/webhook-handler.ts`, `lambda/webhook.ts`, `lambda/order-record.ts`, `lambda/dynamo-store.ts`)
- Infrastructure (`infra/`) and build scripts (`scripts/`)
- Tests in `tests/`

## The primitives

| Primitive | Defined in | Used by | Page |
| --- | --- | --- | --- |
| Catalog | Types and money helpers in `src/lib/catalog.ts`; built by `src/pages/catalog.json.ts` | Astro pages and components (`src/pages/menu/[id].astro`, `src/pages/index.astro`, `src/pages/delivery.astro`, `src/components/ProductCard.astro`), browser scripts (`src/scripts/basket-page.ts`, `src/scripts/order-summary.ts`), API Lambda (`lambda/checkout.ts`), shared rules (`src/lib/order-rules.ts`), build (`scripts/build-lambda.mjs`), tests (`tests/order-rules.test.ts`) | [Catalog](catalog.md) |
| Delivery rules | Data in `src/data/delivery.json`; types and functions in `src/lib/order-rules.ts` | Astro pages and layout (`src/layouts/Base.astro`, `src/components/TrustStrip.astro`, `src/pages/index.astro`, `src/pages/basket.astro`, `src/pages/delivery.astro`, `src/pages/menu/[id].astro`), browser scripts (`src/scripts/basket-page.ts`, `src/scripts/order-summary.ts`), API Lambda (`lambda/checkout.ts`, `lambda/session.ts`, `lambda/order-summary.ts`), webhook Lambda (`lambda/webhook-handler.ts`, `lambda/webhook.ts`, `lambda/order-record.ts`), tests (`tests/order-rules.test.ts`, `tests/order-record.test.ts`, `tests/webhook.test.ts`, `tests/session.test.ts`) | [Delivery rules](delivery-rules.md) |
| Order record | `lambda/order-record.ts` | Webhook Lambda (`lambda/webhook.ts`, `lambda/dynamo-store.ts`, `lambda/dev-adapters.ts`), infrastructure (the `cakesite-orders` table and `byDeliveryDate` index in `infra/orders.tf`), tests (`tests/order-record.test.ts`, `tests/webhook.test.ts`) | [Order record](order-record.md) |

## How they fit together

```mermaid
graph LR
  Menu["src/content/menu/*.md"] -->|astro build| Catalog["Catalog (/catalog.json)"]
  Rules["Delivery rules (delivery.json)"] -->|imported by| Validate["validateOrder()"]
  Catalog -->|prices and lead times| Validate
  Validate -->|ValidOrder| Session["Stripe Checkout Session"]
  Session -->|webhook event| Record["Order record"]
  Rules -->|"zones for checkAddress()"| Record
  Record -->|PutItem| Table["cakesite-orders table"]
```

The catalog and the delivery rules feed `validateOrder()`, which runs in the browser and in the API Lambda. A valid order becomes a Stripe Checkout Session. When Stripe reports the payment, the webhook Lambda turns the session into an order record, using the delivery rules again to compare postcodes, and saves it to DynamoDB.

## Related pages

- [Menu management](../features/menu-management.md) for the menu files the catalog is built from
- [Basket and checkout](../features/basket-and-checkout.md) for the flow that uses the catalog and delivery rules
- [Order recording](../features/order-recording.md) for the webhook flow that writes order records
- [Data models](../reference/data-models.md) for compact field tables
