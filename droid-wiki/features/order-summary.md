# Order summary

Active contributors: jonathangraye

When Stripe sends a customer back to the success page, the page clears their basket and asks `GET /api/order` for a short summary of what they bought. The summary has items, totals, the delivery date and the postcode district, and nothing that identifies the customer, because anyone holding the success page URL can request it.

## Purpose

The success page is static HTML, so it can't know what was ordered on its own. The API Lambda looks up the Checkout Session in Stripe by the id in the URL and returns a cut-down view of it, so the customer can see their order straight after paying. If that lookup fails for any reason, the page still shows its generic thank-you message.

## Directory layout

```
src/
  pages/order/success.astro    success page markup; clears the basket, calls showOrderSummary()
  scripts/order-summary.ts     fetches /api/order and fills in the page
lambda/
  session.ts                   sets success_url with {CHECKOUT_SESSION_ID}
  api.ts                       routes GET /api/order to orderSummary()
  order-api.ts                 orderSummary(): validation, Stripe lookup, status codes
  order-summary.ts             SESSION_ID_RE, SUMMARY_MAX_AGE_DAYS, summariseSession()
  stripe-client.ts             retrieveSessionWithItems()
tests/
  order-summary.test.ts
```

## Key abstractions

| Name | File | Description |
| --- | --- | --- |
| `showOrderSummary()` | `src/scripts/order-summary.ts` | Reads `session_id` from the page URL, calls the API and fills the hidden summary section. |
| `orderSummary()` | `lambda/order-api.ts` | Handler for `GET /api/order`. |
| `SESSION_ID_RE` | `lambda/order-summary.ts` | `/^cs_(test\|live)_[A-Za-z0-9]{10,250}$/`, the only accepted id format. |
| `SUMMARY_MAX_AGE_DAYS` | `lambda/order-summary.ts` | 30: how long after checkout the summary stays available. |
| `OrderSummary` | `lambda/order-summary.ts` | The response shape (duplicated as a local interface in `src/scripts/order-summary.ts`). |
| `summariseSession()` | `lambda/order-summary.ts` | Turns a complete session into an `OrderSummary`, or `null`. |

## How it works

```mermaid
sequenceDiagram
    participant C as Customer browser
    participant S as Stripe
    participant P as success.astro
    participant A as GET /api/order (order-api.ts)
    C->>S: pays on Stripe Checkout
    S-->>C: redirect /order/success/?session_id=cs_...
    C->>P: load static page
    P->>P: clearBasket()
    P->>A: fetch /api/order?session_id=cs_...
    A->>A: check SESSION_ID_RE
    A->>S: retrieve session + list line items
    A->>A: summariseSession()
    A-->>P: 200 summary, or 400 / 422 / 500
    P->>P: fill and unhide summary on 200
```

### The redirect

`buildSessionParams()` in `lambda/session.ts` sets `success_url` to `${siteUrl}/order/success/?session_id={CHECKOUT_SESSION_ID}`. Stripe replaces the placeholder with the real session id when it redirects the customer after payment. How the session is created is covered in [Basket and checkout](basket-and-checkout.md).

### The page

`src/pages/order/success.astro` always renders "Thank you for your order", a line saying a receipt is on its way by email, the shop's contact email from `src/site.ts` and a link back to the menu. It also contains a `data-summary` section that starts `hidden`. Its script calls `clearBasket()` from `src/scripts/basket.ts` and then `showOrderSummary()`.

`showOrderSummary()` in `src/scripts/order-summary.ts` returns early, leaving the summary hidden, if the section or the `session_id` parameter is missing, if `fetch` throws, or if the response isn't 2xx. On success it fills in:

- A delivery line: `Delivery to <district> on <date>.` for a paid order, or `..., once your payment clears.` when `paymentStatus` is `processing`. Without a district it drops the `to ...` part, and without a date it says `your chosen date`. Dates are formatted with `formatDeliveryDate()` from `src/lib/order-rules.ts`.
- One list entry per item as `<quantity> × <name>` and its line total.
- Subtotal, delivery fee and total, formatted with `formatGBP()` from `src/lib/catalog.ts`.

Values are written with `textContent`, so item names from Stripe are never parsed as HTML. The section is unhidden only after everything is filled in.

### The API

`lambda/api.ts` routes `GET /api/order` to `orderSummary()` in `lambda/order-api.ts`:

1. Read `session_id` from the query string and test it against `SESSION_ID_RE`. This rejects anything that isn't a Checkout Session id (a `pi_` id, a short id, or one containing `/` or `.`) before any call to Stripe.
2. Call `retrieveSessionWithItems(stripe, id)` from `lambda/stripe-client.ts`, which retrieves the session and up to 100 line items in parallel. Products aren't expanded here because the summary doesn't need the item and variant ids.
3. Pass the session to `summariseSession()`.

| Status | Body | When |
| --- | --- | --- |
| 200 | `OrderSummary` | The session is complete and no more than 30 days old. |
| 400 | `{ errors: ['Invalid order reference.'] }` | `session_id` is missing or fails `SESSION_ID_RE`. |
| 422 | `{ errors: ["We couldn't find that order."] }` | `summariseSession()` returned `null`, or Stripe threw an error with code `resource_missing`. |
| 500 | `{ errors: ["We couldn't load your order details."] }` | Any other error. Logged as `order_summary_failed:` with `errorSummary()`. |

Every response goes through `json()` in `lambda/http.ts`, which sets `Cache-Control: no-store`. A missing order is a 422 rather than a 404 because CloudFront replaces 403 and 404 responses with the site's 404 page. The CI smoke test in `.github/workflows/ci.yml` expects `/api/order?session_id=x` to return 400. The full contract is in [API](../api.md).

### What the summary contains

`summariseSession()` returns `null` unless `session.status` is `complete`, and also returns `null` when the session was created more than `SUMMARY_MAX_AGE_DAYS` (30) days ago, measured from `session.created`. Otherwise it returns:

| Field | Source |
| --- | --- |
| `paymentStatus` | `processing` when `payment_status` is `unpaid` (a delayed method), otherwise `paid`. |
| `items` | Each line item's `description` (default `Item`), `quantity` and `amount_total`. |
| `subtotalPence`, `deliveryPence`, `totalPence` | `amount_subtotal`, `shipping_cost.amount_total`, `amount_total`, each defaulting to 0. |
| `deliveryDate` | The `delivery_date` metadata, or `null`. |
| `postcodeDistrict` | The `delivery_postcode` metadata, normalised with `normalisePostcode()`, cut to the part before the space (`XX1 1AA` becomes `XX1`), or `null`. |

The `paymentStatus` here is read straight from Stripe, not from the order record in DynamoDB. The API Lambda has no access to the orders table; recording is a separate flow described in [Order recording](order-recording.md).

### Why it holds nothing personal

The only thing needed to fetch a summary is the session id in the success page URL. That URL can end up in browser history, on a shared computer or in a pasted link, and the endpoint has no login. So `OrderSummary` deliberately leaves out the customer's name, email, phone number, delivery address, the full postcode, the notes and the PaymentIntent id. The 30-day limit shortens how long a leaked link is useful, and `SESSION_ID_RE` stops the endpoint being used to look up other kinds of Stripe object. More on this in [Security](../security.md).

## Tests

`tests/order-summary.test.ts` checks that `summariseSession()` returns exactly the summary fields for the `fakeSession()` fixture in `tests/fixtures.ts`, and that the JSON contains none of the customer's name, email, phone, street, the inward part of the postcode (`1AA`), the notes or the PaymentIntent id. It also checks that unpaid sessions show as `processing`, that `open` and `expired` sessions and a session 31 days old return `null`, and that `SESSION_ID_RE` accepts `cs_test_` and `cs_live_` ids while rejecting a `pi_` id, a short id and a path-like id. `orderSummary()` itself and the browser script have no tests. See [Testing](../how-to-contribute/testing.md).

## Integration points

- **Basket and checkout** creates the session and its `success_url`, and owns `clearBasket()`. See [Basket and checkout](basket-and-checkout.md).
- **API Lambda** hosts the endpoint alongside `POST /api/checkout`. See [API Lambda](../systems/api-lambda.md).
- **Stripe** is the only data source; the endpoint doesn't touch DynamoDB.

## Entry points for modification

To show another field, add it to `OrderSummary` and `summariseSession()` in `lambda/order-summary.ts`, mirror it in the local interface in `src/scripts/order-summary.ts`, add an element with a `data-` attribute in `src/pages/order/success.astro`, and update the privacy assertions in `tests/order-summary.test.ts`. Before adding anything, ask whether it would be safe for a stranger holding the link to see. The time limit is the `SUMMARY_MAX_AGE_DAYS` constant.

## Key source files

| File | Purpose |
| --- | --- |
| `src/pages/order/success.astro` | Success page markup and script that clears the basket and loads the summary. |
| `src/scripts/order-summary.ts` | Browser code that calls `/api/order` and fills the page. |
| `lambda/order-api.ts` | `GET /api/order` handler and status codes. |
| `lambda/order-summary.ts` | Id format, 30-day limit and the privacy-safe summary. |
| `lambda/stripe-client.ts` | Session and line item retrieval. |
| `lambda/session.ts` | Sets the `success_url` the customer returns to. |
| `tests/order-summary.test.ts` | Summary contents, privacy, expiry and id format tests. |
