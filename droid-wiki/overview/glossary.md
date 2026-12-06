# Glossary

Terms used in the cakesite code and this wiki, with the file where each one is defined.

## Menu and pricing

See [Menu management](../features/menu-management.md) and [Catalog](../primitives/catalog.md).

| Term | Meaning | Defined in |
| --- | --- | --- |
| Menu item | One bake on the menu, written as a Markdown file. The file name is its id and URL slug (`src/content/menu/chocolate-fudge-cake.md` becomes `/menu/chocolate-fudge-cake/`). | `src/content/menu/`, schema in `src/content.config.ts` |
| Menu collection | Astro's content collection named `menu`. It loads every `.md` file in `src/content/menu/` except files starting with `_`. | `src/content.config.ts` |
| Template | A commented example menu item. Its name starts with `_`, so it is never shown on the site. | `src/content/menu/_template.md` |
| Variant | A size or pack option of a menu item, with its own `id`, `label` and `price` in pounds. Every item has at least one. | `src/content.config.ts` |
| Category | The menu section an item belongs to: `cakes`, `cupcakes`, `cookies`, `brownies-and-bars`, `breads` or `pastries`. | `src/lib/menu-options.ts` |
| Allergens | The 14 allergens UK food law requires businesses to declare. | `src/lib/menu-options.ts` |
| Animal-derived allergens | `crustaceans`, `eggs`, `fish`, `milk` and `molluscs`. A plant-based item can't list them in `allergens`, only in `mayContain`. | `src/lib/menu-options.ts` |
| May contain | Cross-contamination warnings for a shared kitchen. | `mayContain` field in `src/content.config.ts` |
| Dietary labels | `gluten-free`, `nut-free`, `soya-free`, `refined-sugar-free`. | `src/lib/menu-options.ts` |
| Featured | An item shown in "Customer favourites" on the home page. | `featured` field, used in `src/pages/index.astro` |
| Catalog | The built price list at `/catalog.json`. The basket page reads it, and the API Lambda bundles a copy and prices orders from it. | `src/pages/catalog.json.ts`, types in `src/lib/catalog.ts` |
| Pence | All amounts after the menu files are whole pence (`toPence(28.00)` is `2800`). | `src/lib/catalog.ts` |

## Delivery

See [Delivery rules](../primitives/delivery-rules.md).

| Term | Meaning | Defined in |
| --- | --- | --- |
| Delivery rules | The delivery settings: zones, weekdays, lead time, booking window, blackout dates, minimum order and limits. | `src/data/delivery.json`, type `DeliveryRules` in `src/lib/order-rules.ts` |
| Zone | A delivery area with a name, fee and list of postcode districts. Current zones are placeholders. | `src/data/delivery.json` |
| Postcode district | The part of a UK postcode before the space, for example `BS1` in `BS1 4DJ`. Zones match on this. | `findZone()` in `src/lib/order-rules.ts` |
| Normalised postcode | A postcode in capitals with one space before the last three characters (`xx11aa` becomes `XX1 1AA`), or `null` if the format is invalid. | `normalisePostcode()` in `src/lib/order-rules.ts` |
| Lead time | Days of notice an order needs. The basket uses the larger of `minLeadDays` and the longest `leadTimeDays` of any item in it. | `basketLeadTime()` and `deliveryWindow()` in `src/lib/order-rules.ts` |
| Delivery window | The earliest and latest dates a customer can choose, based on lead time and `maxAdvanceDays`, counted from today's UK date. | `deliveryWindow()` in `src/lib/order-rules.ts` |
| Blackout date | A date with no deliveries, such as 25 December. | `blackoutDates` in `src/data/delivery.json` |
| UK today | Today's date in Europe/London, whatever timezone the code runs in. | `ukToday()` in `src/lib/order-rules.ts` |

## Basket and checkout

See [Basket and checkout](../features/basket-and-checkout.md) and [Order summary](../features/order-summary.md).

| Term | Meaning | Defined in |
| --- | --- | --- |
| Basket | The customer's chosen items, stored in the browser's `localStorage` under `cakesite:basket:v1`. | `src/scripts/basket.ts` |
| Basket line | One entry in the basket: item id, variant id and quantity. | `BasketLine` in `src/scripts/basket.ts` |
| `basket:change` | A DOM event fired whenever the basket is written, so the header count updates. | `src/scripts/basket.ts`, listener in `src/layouts/Base.astro` |
| Valid order | The result of `validateOrder()` when the basket, postcode, date and notes all pass: priced lines, subtotal, zone, postcode, date and notes. | `ValidOrder` in `src/lib/order-rules.ts` |
| Checkout Session | Stripe's object for one hosted payment page. Its id (`cs_test_...` or `cs_live_...`) is also the order id. | `lambda/session.ts` |
| Session metadata | `delivery_date`, `delivery_postcode`, `delivery_zone` and `customer_notes`, stored on the Checkout Session and copied to its PaymentIntent. | `buildSessionParams()` in `lambda/session.ts` |
| Order summary | The privacy-safe view of a completed order shown on the success page: items, totals, delivery date and postcode district. | `lambda/order-summary.ts` |

## Orders and alerts

See [Order recording](../features/order-recording.md), [Order record](../primitives/order-record.md) and [How to monitor](../how-to-monitor.md).

| Term | Meaning | Defined in |
| --- | --- | --- |
| Webhook | The `POST /api/stripe/webhook` endpoint that Stripe calls after payment events. | `lambda/webhook-handler.ts` |
| Order record | The DynamoDB item for one paid order, keyed by the Checkout Session id. | `OrderRecord` in `lambda/order-record.ts` |
| Order status | `paid`, `awaiting_payment` (a delayed method like a bank debit) or `payment_failed`. | `OrderStatus` in `lambda/order-record.ts` |
| Address check | The comparison between the postcode the customer checked on the site and the one on their Stripe delivery address: `match`, `same_zone` or `mismatch`. | `checkAddress()` in `lambda/order-record.ts` |
| `[CHECK ADDRESS]` | A prefix added to the PaymentIntent description in Stripe when the address check is `mismatch`. | `flagAndAlert()` in `lambda/webhook.ts` |
| `processedAt` | A field set on an order record after the Stripe flag and any alert have been sent. If it's missing, a retried event resumes the work. | `lambda/order-record.ts`, `lambda/webhook.ts` |
| Order store | The interface the webhook uses to save orders. DynamoDB in AWS, in-memory locally. | `OrderStore` in `lambda/webhook.ts` |
| Alerts | Emails sent through the `cakesite-alerts` SNS topic, or printed to the terminal locally. | `lambda/sns-alerts.ts`, `lambda/dev-adapters.ts` |

## Infrastructure and deployment

See [Infrastructure](../systems/infrastructure.md), [Deployment](../deployment.md) and [Security](../security.md).

| Term | Meaning | Defined in |
| --- | --- | --- |
| Main stack | The Terraform in `infra/` that the pipeline applies on every deploy. | `infra/*.tf` |
| Bootstrap stack | The Terraform in `infra/bootstrap/` for things the pipeline depends on: the state bucket, GitHub roles and the permissions boundary. Applied from a laptop only. | `infra/bootstrap/*.tf` |
| Workload boundary | The `cakesite-workload-boundary` IAM permissions boundary. Every role the pipeline creates must carry it. | `infra/bootstrap/boundary.tf` |
| Deploy role | The IAM role GitHub Actions assumes on pushes to `main`. | `infra/bootstrap/github.tf` |
| Plan role | The read-only IAM role GitHub Actions assumes for pull request plans. | `infra/bootstrap/github.tf` |
| OIDC subject | The identity string GitHub puts in its OIDC token. This repo uses the immutable `owner@id/repo@id` form. | `github_sub_prefix` in `infra/bootstrap/variables.tf` |
| Stripe mode | `test` or `live`. The Lambdas refuse a Stripe key that doesn't match. | `stripe_mode` in `infra/variables.tf`, `lambda/stripe-key.ts` |
| SSM parameter | An AWS Systems Manager Parameter Store value. The Stripe secrets are SecureString parameters under `/cakesite/`. | `infra/variables.tf` |
| Index rewrite | The CloudFront Function that maps `/menu/` to `/menu/index.html`. | `infra/functions/index-rewrite.js` |
| Smoke test | The final CI step that checks the live site and API respond as expected. | `.github/workflows/ci.yml` |

## Storefront UI

See [Storefront](../systems/storefront.md).

| Term | Meaning | Defined in |
| --- | --- | --- |
| Announcement bar | The strip above the header with delivery days and a link to the delivery page. | `src/layouts/Base.astro` |
| Trust strip | The row of three selling points under the home page hero. | `src/components/TrustStrip.astro` |
| Product card | The image, name, summary and price tile used on the home and menu pages. | `src/components/ProductCard.astro` |
| Variant tiles | The radio buttons for sizes on a product page. | `src/pages/menu/[id].astro` |
