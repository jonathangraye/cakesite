# Basket and checkout

Active contributors: jonathangraye

A customer adds items to a basket stored in their browser, checks their postcode and delivery date on the basket page, and is sent to Stripe Checkout to enter their address and pay. The browser and the API Lambda run the same `validateOrder()` function, but only the Lambda's result counts: it prices the order from the catalog bundled at build time and builds the Stripe Checkout Session.

## Purpose

This feature turns a basket of item ids into a paid Stripe Checkout Session without the site ever handling card details or trusting a price from the browser. The basket page gives instant feedback on postcode, date and minimum order, and the Lambda repeats every check before money is involved.

## Directory layout

```text
src/
├── layouts/Base.astro          # Header basket count
├── pages/
│   ├── menu/[id].astro         # Add-to-basket form and inline script
│   ├── basket.astro            # Basket and delivery form markup
│   └── order/
│       ├── success.astro       # Clears the basket, shows the summary
│       └── cancelled.astro     # "Payment cancelled" page
├── scripts/
│   ├── basket.ts               # localStorage basket and basket:change event
│   └── basket-page.ts          # Basket page logic and checkout request
├── lib/order-rules.ts          # validateOrder() and postcode/date helpers
└── data/delivery.json          # Zones, fees, days, limits
lambda/
├── api.ts                      # Routes POST /api/checkout and GET /api/order
├── checkout.ts                 # Checkout handler
├── session.ts                  # buildSessionParams() for Stripe
├── stripe-client.ts            # Cached Stripe client
└── http.ts                     # json() and errorSummary()
```

## Key abstractions

| Name | File path | Description |
| --- | --- | --- |
| `BasketLine` | `src/scripts/basket.ts` | `{ id, variant, qty }`, one entry in the stored basket. |
| `addToBasket()` | `src/scripts/basket.ts` | Adds a line or increases an existing one, capped at the maximum quantity. |
| `basket:change` | `src/scripts/basket.ts` | DOM event dispatched on `document` after every write. |
| `stripeCheckoutUrl()` | `src/scripts/basket-page.ts` | Returns the URL only if it is `https:` on `checkout.stripe.com`. |
| `validateOrder()` | `src/lib/order-rules.ts` | Checks basket, postcode, date, notes and minimum order, and returns a `ValidOrder` or a list of errors. |
| `ValidOrder` | `src/lib/order-rules.ts` | Priced lines, subtotal, zone, normalised postcode, date and trimmed notes. |
| `checkout()` | `lambda/checkout.ts` | Handler for `POST /api/checkout`. |
| `buildSessionParams()` | `lambda/session.ts` | Turns a `ValidOrder` into Stripe `SessionCreateParams`. |

## How it works

```mermaid
sequenceDiagram
    participant C as Customer
    participant P as Product page
    participant LS as localStorage
    participant B as Basket page
    participant CF as CloudFront and S3
    participant L as API Lambda
    participant S as Stripe
    C->>P: Choose variant and quantity, Add to basket
    P->>LS: addToBasket() writes cakesite:basket:v1
    P-->>P: basket:change updates header count
    C->>B: Open /basket/
    B->>CF: GET /catalog.json (no-cache)
    CF-->>B: Catalog in pence
    B->>LS: Drop unavailable lines
    C->>B: Enter postcode and date
    B-->>C: Zone, fee and date messages
    C->>B: Continue to payment
    B->>B: validateOrder() locally
    B->>L: POST /api/checkout {items, postcode, deliveryDate, notes}
    L->>L: validateOrder() against bundled catalog
    L->>S: checkout.sessions.create(buildSessionParams())
    S-->>L: Session with url
    L-->>B: 200 {url}
    B->>S: Redirect if host is checkout.stripe.com
    S-->>C: Address, phone and payment
    S->>C: Redirect to /order/success/ or /order/cancelled/
```

### Adding to the basket

The add-to-basket form only exists when the item is `available` (see [Menu management](menu-management.md)). Its inline `<script>` in `src/pages/menu/[id].astro` finds each `[data-add-form]` and wires up:

- The stepper buttons (`[data-step]` of `-1` and `1`), which keep the quantity between 1 and `data-max-qty`. That attribute is `maxQuantityPerLine` from `src/data/delivery.json`, currently 20.
- The submit handler, which reads the checked variant and quantity, ignores a quantity below 1, and calls `addToBasket(itemId, variant, qty, max)`. It then writes "Added to your basket." and a "View basket" link into the `role="status"` element.

`src/scripts/basket.ts` stores the basket as a JSON array of `BasketLine` under the `localStorage` key `cakesite:basket:v1`. `addToBasket()` merges a repeat of the same item and variant into one line and caps it at the maximum, so adding 15 and then 10 gives 20. `readBasket()` ignores anything that isn't a valid line (string `id` and `variant`, positive integer `qty`) and returns `[]` if the stored value can't be parsed. Every write goes through `writeBasket()`, which dispatches `basket:change` on `document`.

The header in `src/layouts/Base.astro` shows the total quantity from `basketCount()` in `[data-basket-count]`, hidden when it is 0. It updates on load, on `basket:change` and on the window `storage` event, so a basket changed in another tab is reflected too.

### The basket page

`src/pages/basket.astro` is static markup: a loading message, an empty state, a notice, the basket lines and the delivery form with postcode, preferred date, optional notes (`maxlength` from `maxNotesLength`, currently 450) and totals. The form has `novalidate`, so the browser's own validation doesn't interfere and all messages come from the script. `src/scripts/basket-page.ts` does the rest.

1. **Load the catalog.** It fetches `/catalog.json` with `cache: 'no-cache'`, so the browser revalidates and gets current availability and prices after a deploy. If the fetch fails, the loading message becomes "We couldn't load the menu. Please refresh the page." and nothing else runs.
2. **Drop stale lines.** `resolve()` keeps only lines whose item exists in the catalog, whose variant exists, and whose item is `available`. If any were dropped, it writes the cleaned basket back and shows "Some items were removed from your basket because they are no longer available."
3. **Render lines.** Each line shows the item name (linking to its page), the variant label and unit price, a quantity input clamped to 1 to `maxQuantityPerLine`, the line total and a Remove button. Changing the quantity or removing a line writes the basket and re-renders. Elements are built with `textContent`, never `innerHTML`.
4. **Postcode.** On `change`, `normalisePostcode()` formats the input (`xx11aa` becomes `XX1 1AA`) and writes it back into the field, then `findZone()` looks up the district. The message is one of "Enter a valid UK postcode.", "Sorry, we don't deliver to XX9 1AA yet." or "We deliver to XX1 1AA (Zone A (placeholder))." The delivery line in the totals shows the zone's fee, or "Enter your postcode" until a zone is found.
5. **Date.** On each render, the date input's `min` and `max` come from `deliveryWindow(basketLeadTime(...), rules)`. The earliest date is today in the UK plus the larger of `minLeadDays` and the longest item lead time, and the latest is today plus `maxAdvanceDays`. On `change`, `checkDeliveryDate()` explains any problem: the earliest possible date, the 60-day limit, a weekday with no deliveries, or a blackout date such as 25 December.
6. **Submit.** The handler builds `{ items: readBasket(), postcode, deliveryDate, notes }` and runs `validateOrder()` with the fetched catalog and `src/data/delivery.json`. If it fails, the errors are listed in the `role="alert"` list and nothing is sent. Otherwise it disables the button ("Taking you to payment…") and posts the same payload to `/api/checkout`.
7. **Redirect or show errors.** If the response is OK and `stripeCheckoutUrl(body.url)` accepts the URL, the page calls `window.location.assign(url)`. Otherwise it shows the response's `errors`, or "Something went wrong. Please try again." if there are none. A network failure shows "We couldn't reach the payment service. Check your connection and try again." In both cases the button is re-enabled.

`stripeCheckoutUrl()` exists so that whatever the API returns, the page only ever navigates to `https://checkout.stripe.com`. The rules `validateOrder()` applies, including the 30-line limit, duplicate lines and the £15 minimum order, are described in [Delivery rules](../primitives/delivery-rules.md).

### The API Lambda

CloudFront sends `/api/*` to API Gateway, which invokes the `cakesite-checkout` Lambda. `lambda/api.ts` switches on `event.routeKey`: `POST /api/checkout` goes to `checkout()`, `GET /api/order` goes to the [order summary](order-summary.md), and anything else gets `400 { errors: ['Unknown route.'] }`. The API never uses 403 or 404, because CloudFront replaces those with the site's 404 page.

`checkout()` in `lambda/checkout.ts`:

1. Decodes the body (base64 if `isBase64Encoded`) and returns 413 "Order is too large." if it is over 20,000 bytes.
2. Parses JSON, returning 400 "Invalid request." on failure.
3. Runs `validateOrder()` against the catalog read from `catalog.json` beside the bundle (cached in a module variable with `??=`) and the same `src/data/delivery.json`. Any errors return 422 with the error list, which the basket page shows as-is.
4. Reads `SITE_URL` from the environment. Terraform sets it to `https://${var.domain_name}` in `infra/api.tf`, and `scripts/dev-api.mjs` defaults it to `http://localhost:4321`. If it is missing, the handler logs `checkout_failed: SITE_URL is not set` and returns 500.
5. Gets the Stripe client from `lambda/stripe-client.ts`, creates the session with `buildSessionParams(result.order, siteUrl)`, and returns `200 { url }`. If Stripe fails or returns no URL, it logs `checkout_failed:` with `errorSummary(err)` only, never the order, and returns 500 "We couldn't start payment. Please try again in a moment."

Because the request body only carries ids, quantities, postcode, date and notes, a tampered browser can't change prices: every amount comes from the bundled catalog and the zone in `src/data/delivery.json`. Status codes and bodies are listed in [API](../api.md).

### The Stripe Checkout Session

`buildSessionParams()` in `lambda/session.ts` produces the session parameters from a `ValidOrder`:

| Parameter | Value |
| --- | --- |
| `mode`, `currency` | `payment`, `gbp`. |
| `line_items` | One per order line, with `quantity` and inline `price_data`: `unit_amount` in pence from the catalog, `product_data.name` as `"<name> (<variant label>)"` and `product_data.metadata` of `item_id` and `variant_id`. No Stripe Products or Prices need to exist in advance. |
| `shipping_address_collection` | `allowed_countries: ['GB']`. |
| `shipping_options` | One `fixed_amount` rate named `Local delivery: <zone name>` for the zone's `feePence`. |
| `phone_number_collection` | Enabled, so the baker can contact the customer about delivery. |
| `custom_text.shipping_address` | "Please use an address in XX1 1AA, the postcode you checked. Preferred delivery date: Friday, 6 November 2026." |
| `metadata` | `delivery_date`, `delivery_postcode`, `delivery_zone` and, when notes are not empty, `customer_notes`. |
| `payment_intent_data` | `description` of `Delivery <date> to <postcode>`, and the same `metadata`, so the details appear on the payment in the Stripe dashboard. |
| `success_url` | `${siteUrl}/order/success/?session_id={CHECKOUT_SESSION_ID}`. Stripe fills in the session id. |
| `cancel_url` | `${siteUrl}/order/cancelled/`. |

### Why the address is checked after payment

Stripe Checkout can limit the shipping address to a country but not to a list of postcodes. The site can't stop a customer who checked `XX1 1AA` from typing a different address on Stripe's page. The custom text above reminds them to use the postcode they checked, and the session metadata keeps a record of it.

After payment, the webhook compares `delivery_postcode` with the postcode on the Stripe shipping address using `checkAddress()` in `lambda/order-record.ts`. A `mismatch` (a different zone, outside the delivery area, or no usable postcode) flags the payment with `[CHECK ADDRESS]` and emails the baker. See [Order recording](order-recording.md) and [Order record](../primitives/order-record.md).

### After Stripe

If the customer pays, Stripe redirects to `/order/success/?session_id=...`. The script in `src/pages/order/success.astro` calls `clearBasket()` straight away, which writes an empty basket and fires `basket:change` so the header count disappears, then loads the summary described in [Order summary](order-summary.md).

If the customer leaves Stripe's page with the back link, Stripe sends them to `src/pages/order/cancelled.astro`, which says "No payment was taken. Your basket has been saved." and links back to `/basket/`. Nothing clears the basket on this path, so they can try again.

## Integration points

- **Catalog.** The basket page and the Lambda both price from `/catalog.json`, built from the menu files. See [Catalog](../primitives/catalog.md) and [Menu management](menu-management.md).
- **Delivery rules.** `src/data/delivery.json` is imported by `src/scripts/basket-page.ts`, `src/pages/basket.astro`, `src/pages/menu/[id].astro` and `lambda/checkout.ts`. See [Delivery rules](../primitives/delivery-rules.md).
- **Stripe.** The secret key is loaded from SSM by `lambda/stripe-key.ts` through `lambda/stripe-client.ts`. See [API Lambda](../systems/api-lambda.md) and [Configuration](../reference/configuration.md).
- **Webhook.** The session metadata set here is what the webhook reads to build the order record. See [Order recording](order-recording.md).
- **Storefront.** Layout, styles and page structure are covered in [Storefront](../systems/storefront.md). Trust boundaries are in [Security](../security.md).

## Entry points for modification

To change an order rule, edit `validateOrder()` or its helpers in `src/lib/order-rules.ts`, so the browser and the Lambda change together, and add a test in `tests/order-rules.test.ts`. To change what Stripe collects or shows, edit `buildSessionParams()` in `lambda/session.ts` and its tests in `tests/session.test.ts`. Basket page behaviour lives in `src/scripts/basket-page.ts`, and the stored basket format in `src/scripts/basket.ts`; changing `BasketLine` means bumping the `v1` in the key.

## Key source files

| File | Purpose |
| --- | --- |
| `src/pages/menu/[id].astro` | Add-to-basket form, quantity stepper and inline script. |
| `src/scripts/basket.ts` | Reads and writes the basket in `localStorage`, fires `basket:change`. |
| `src/layouts/Base.astro` | Header basket count, updated on `basket:change` and `storage`. |
| `src/pages/basket.astro` | Basket page markup and delivery form. |
| `src/scripts/basket-page.ts` | Catalog fetch, line rendering, postcode and date checks, local validation, checkout request, Stripe URL allow-list. |
| `src/lib/order-rules.ts` | `validateOrder()`, `normalisePostcode()`, `findZone()`, `deliveryWindow()`, `checkDeliveryDate()`, `basketLeadTime()`. |
| `src/data/delivery.json` | Zones, fees, delivery days, lead time, limits. |
| `lambda/api.ts` | Routes API Gateway requests by `routeKey`. |
| `lambda/checkout.ts` | Body cap, validation against the bundled catalog, Stripe session creation. |
| `lambda/session.ts` | `buildSessionParams()` for the Stripe Checkout Session. |
| `lambda/http.ts` | `json()` response helper and `errorSummary()`. |
| `src/pages/order/success.astro` | Clears the basket and shows the order summary. |
| `src/pages/order/cancelled.astro` | Tells the customer no payment was taken. |
