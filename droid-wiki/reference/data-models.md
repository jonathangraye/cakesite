# Data models

This page lists the fields of every data shape that crosses a boundary in cakesite: from Markdown to the build, from the build to the browser and Lambda, between the browser and the API, between the Lambdas and Stripe, and into DynamoDB. Each section links to the page that explains how the shape is produced and used.

```mermaid
graph LR
  Md["Menu front matter"] -->|astro build| Cat["catalog.json"]
  Cat --> Browser["Browser basket page"]
  Cat --> Api["API Lambda"]
  Store["localStorage basket"] --> Browser
  Browser -->|"checkout request"| Api
  Api -->|"{ url } or { errors }"| Browser
  Api -->|"session params and metadata"| Stripe["Stripe"]
  Stripe -->|"webhook event"| Hook["Webhook Lambda"]
  Hook -->|"address_check, description"| Stripe
  Hook -->|"OrderRecord"| Ddb["DynamoDB cakesite-orders"]
  Api -->|"OrderSummary"| Browser
```

## Menu item front matter

Defined by the Zod schema in `src/content.config.ts`. Rules and examples are in [Menu management](../features/menu-management.md).

| Field | Type | Constraint | Default |
| --- | --- | --- | --- |
| `name` | string | 2 to 60 characters | required |
| `summary` | string | 10 to 160 characters | required |
| `category` | enum | `CATEGORIES` in `src/lib/menu-options.ts` | required |
| `image` | image | Relative path resolved by Astro's `image()` | required |
| `imageAlt` | string | At least 5 characters | required |
| `variants[]` | array | At least one; ids unique | required |
| `variants[].id` | string | `^[a-z0-9]+(?:-[a-z0-9]+)*$` | required |
| `variants[].label` | string | 1 to 40 characters | required |
| `variants[].price` | number | Positive pounds, at most 2 decimal places | required |
| `allergens` | enum[] | `ALLERGENS`, none of `ANIMAL_DERIVED` | required |
| `mayContain` | enum[] | `ALLERGENS` | `[]` |
| `dietary` | enum[] | `DIETARY` | `[]` |
| `ingredients` | string | At least 5 characters | required |
| `leadTimeDays` | integer | 0 to 30 | `2` |
| `available` | boolean | | `true` |
| `featured` | boolean | | `false` |
| `sortOrder` | integer | | `100` |

Both the item and each variant use `z.strictObject`, so unknown keys fail the build. The item id is the file name without `.md`.

## `catalog.json`

Types in `src/lib/catalog.ts`, built by `src/pages/catalog.json.ts`. See [Catalog](../primitives/catalog.md).

| Field | Type | Notes |
| --- | --- | --- |
| `generatedAt` | string | ISO timestamp of the build |
| `items` | `Record<string, CatalogItem>` | Keyed by item id |
| `items[id].id` | string | |
| `items[id].name` | string | |
| `items[id].category` | string | |
| `items[id].url` | string | `/menu/<id>/` |
| `items[id].available` | boolean | Unavailable items stay in the file |
| `items[id].leadTimeDays` | number | |
| `items[id].variants[]` | `CatalogVariant[]` | `id`, `label`, `pricePence` (integer pence via `toPence()`) |

Published at `/catalog.json` and copied to `lambda/dist/api/catalog.json` by `scripts/build-lambda.mjs`.

## Basket in localStorage

`src/scripts/basket.ts`, key `cakesite:basket:v1`. The value is a JSON array of `BasketLine`. See [Basket and checkout](../features/basket-and-checkout.md).

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | Menu item id |
| `variant` | string | Variant id |
| `qty` | integer | Greater than 0; `addToBasket()` caps it at `maxQuantityPerLine` |

`readBasket()` drops entries that fail `isLine()` and returns `[]` for unparsable JSON. Every write dispatches a `basket:change` event on `document`. Prices are never stored in the basket.

## Checkout request and response

`POST /api/checkout`, sent by `src/scripts/basket-page.ts` and handled by `lambda/checkout.ts`. Full contract in [API](../api.md).

Request body (JSON, at most 20,000 bytes):

| Field | Type | Notes |
| --- | --- | --- |
| `items` | `BasketLine[]` | Straight from `readBasket()`; at most 30 lines |
| `postcode` | string | As typed; normalised by `validateOrder()` |
| `deliveryDate` | string | `YYYY-MM-DD` from the date input |
| `notes` | string | May be empty; trimmed, at most `maxNotesLength` |

Any other field, including a price, is ignored. `validateOrder()` in `src/lib/order-rules.ts` turns a valid body into a `ValidOrder` (`lines`, `subtotalPence`, `zone`, `postcode`, `deliveryDate`, `notes`); see [Delivery rules](../primitives/delivery-rules.md).

| Status | Body | When |
| --- | --- | --- |
| 200 | `{ "url": string }` | Stripe Checkout Session created |
| 400 | `{ "errors": ["Invalid request."] }` | Body is not JSON |
| 400 | `{ "errors": ["Unknown route."] }` | Route not handled by `lambda/api.ts` |
| 413 | `{ "errors": ["Order is too large."] }` | Body over 20,000 bytes |
| 422 | `{ "errors": string[] }` | `validateOrder()` failed |
| 500 | `{ "errors": [string] }` | `SITE_URL` missing or Stripe call failed |

The browser only follows `url` if it is `https:` on `checkout.stripe.com` (`stripeCheckoutUrl()` in `src/scripts/basket-page.ts`). Every API response has `Content-Type: application/json` and `Cache-Control: no-store` from `json()` in `lambda/http.ts`.

## Stripe Checkout Session parameters

Built by `buildSessionParams()` in `lambda/session.ts`.

| Parameter | Value |
| --- | --- |
| `mode` | `payment` |
| `currency` | `gbp` |
| `line_items[]` | `quantity`, and `price_data` with `unit_amount` = catalog `unitPence` |
| `line_items[].price_data.product_data.name` | `<item name> (<variant label>)` |
| `line_items[].price_data.product_data.metadata` | `item_id`, `variant_id` |
| `shipping_address_collection.allowed_countries` | `['GB']` |
| `shipping_options[0].shipping_rate_data` | `fixed_amount` of the zone's `feePence`, named `Local delivery: <zone name>` |
| `phone_number_collection.enabled` | `true` |
| `custom_text.shipping_address.message` | Reminder to use an address in the checked postcode, with the preferred date |
| `metadata` | See below |
| `payment_intent_data.description` | `Delivery <formatted date> to <postcode>` |
| `payment_intent_data.metadata` | Same object as `metadata` |
| `success_url` | `${SITE_URL}/order/success/?session_id={CHECKOUT_SESSION_ID}` |
| `cancel_url` | `${SITE_URL}/order/cancelled/` |

### Session and PaymentIntent metadata

| Key | Value | Set by |
| --- | --- | --- |
| `delivery_date` | `YYYY-MM-DD` | `lambda/session.ts` |
| `delivery_postcode` | Normalised checked postcode, such as `XX1 1AA` | `lambda/session.ts` |
| `delivery_zone` | Zone id, such as `zone-a` | `lambda/session.ts` |
| `customer_notes` | Trimmed notes, only when non-empty | `lambda/session.ts` |
| `address_check` | `match`, `same_zone` or `mismatch` (PaymentIntent only) | `flagAndAlert()` in `lambda/webhook.ts` |

On `mismatch`, `flagAndAlert()` also sets the PaymentIntent `description` to `[CHECK ADDRESS] Delivery <formatted date> to <checked postcode or unknown>`. See [Order recording](../features/order-recording.md).

## Order record (DynamoDB)

`OrderRecord` in `lambda/order-record.ts`, built by `buildOrderRecord()` and stored in `cakesite-orders`. Sources and meanings of each field are in [Order record](../primitives/order-record.md).

| Field | Type |
| --- | --- |
| `orderId` | string (Checkout Session id) |
| `status` | `paid` \| `awaiting_payment` \| `payment_failed` |
| `livemode` | boolean |
| `createdAt` | ISO string |
| `updatedAt` | ISO string |
| `deliveryDate` | string, `YYYY-MM-DD` or `unknown` |
| `deliveryZone` | string \| null |
| `checkedPostcode` | string \| null |
| `shippingPostcode` | string \| null |
| `addressCheck` | `match` \| `same_zone` \| `mismatch` |
| `notes` | string \| null |
| `customerName`, `customerEmail`, `customerPhone` | string \| null |
| `shippingName` | string \| null |
| `shippingAddress` | `{ line1, line2, city, postalCode, country }` (each string \| null) \| null |
| `items[]` | `{ name, itemId, variantId, quantity, unitAmountPence, totalPence }` |
| `currency` | string, default `gbp` |
| `subtotalPence`, `deliveryPence`, `totalPence` | number |
| `paymentIntentId` | string \| null |
| `processedAt` | ISO string, optional |

Table definition from `infra/orders.tf`:

| Setting | Value |
| --- | --- |
| Name | `cakesite-orders` |
| Billing | `PAY_PER_REQUEST` |
| Partition key | `orderId` (S) |
| GSI | `byDeliveryDate`: hash `deliveryDate` (S), range `createdAt` (S), projection `ALL` |
| Protection | Point-in-time recovery, deletion protection, `prevent_destroy` |

The record holds personal data (name, email, phone, address, notes). See [Security](../security.md).

## Order summary response

`GET /api/order?session_id=...`, handled by `lambda/order-api.ts`, built by `summariseSession()` in `lambda/order-summary.ts` and read by `src/scripts/order-summary.ts`, which declares the same interface. See [Order summary](../features/order-summary.md).

| Field | Type | Notes |
| --- | --- | --- |
| `paymentStatus` | `paid` \| `processing` | `processing` when Stripe says `unpaid` |
| `items[]` | `{ name, quantity, totalPence }` | From the session's line items |
| `subtotalPence` | number | |
| `deliveryPence` | number | |
| `totalPence` | number | |
| `deliveryDate` | string \| null | From metadata |
| `postcodeDistrict` | string \| null | Outward code only, such as `XX1` |

The summary never includes the customer's name, email, phone or address.

| Status | Body | When |
| --- | --- | --- |
| 200 | `OrderSummary` | Session complete and at most 30 days old (`SUMMARY_MAX_AGE_DAYS`) |
| 400 | `{ "errors": ["Invalid order reference."] }` | `session_id` fails `SESSION_ID_RE` (`^cs_(test\|live)_[A-Za-z0-9]{10,250}$`) |
| 422 | `{ "errors": ["We couldn't find that order."] }` | Not complete, too old, or Stripe `resource_missing` |
| 500 | `{ "errors": ["We couldn't load your order details."] }` | Other Stripe errors |

## Webhook responses

`POST /api/stripe/webhook`, from `createWebhookHandler()` in `lambda/webhook-handler.ts`. These bodies use a singular `error` string, unlike the `errors` array of the public API. See [Webhook Lambda](../systems/webhook-lambda.md).

| Status | Body | When |
| --- | --- | --- |
| 400 | `{ "error": "Missing Stripe signature." }` | No `stripe-signature` header |
| 413 | `{ "error": "Payload too large." }` | Body over 1,000,000 bytes |
| 400 | `{ "error": "Invalid signature." }` | `constructEventAsync()` threw |
| 200 | `{ "received": true, "ignored": "wrong mode" }` | Event `livemode` doesn't match `STRIPE_MODE` |
| 200 | `{ "received": true }` | `processEvent()` succeeded |
| 500 | `{ "error": "Processing failed." }` | `processEvent()` threw, so Stripe retries |

`processEvent()` in `lambda/webhook.ts` returns a `WebhookResult` (`stored`, `resumed`, `duplicate`, `updated` or `ignored`) that is logged with `webhook_ok` but not returned to Stripe.
