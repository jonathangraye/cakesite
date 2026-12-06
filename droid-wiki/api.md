# API

The site has three HTTP routes, all under `/api/` on `https://cake.graye.co.uk`: one starts a Stripe Checkout payment, one returns a short order summary for the success page, and one receives Stripe webhooks. This page is the contract reference for those routes: request shapes, status codes, response bodies, headers and limits.

For how the code behind the routes is organised, see [API Lambda](systems/api-lambda.md) and [Webhook Lambda](systems/webhook-lambda.md). For the business rules, see [Basket and checkout](features/basket-and-checkout.md), [Order summary](features/order-summary.md) and [Order recording](features/order-recording.md).

## Request path

```mermaid
graph LR
    B["Browser or Stripe"] -->|HTTPS| CF["CloudFront cake.graye.co.uk"]
    CF -->|"/api/*, no cache"| GW["API Gateway HTTP API cakesite-checkout"]
    GW -->|"POST /api/checkout"| API["cakesite-checkout Lambda"]
    GW -->|"GET /api/order"| API
    GW -->|"POST /api/stripe/webhook"| WH["cakesite-webhook Lambda"]
    GW -->|"any other route"| NF["API Gateway 404"]
    NF -->|"404 replaced"| P404["/404.html"]
```

The `/api/*` cache behaviour in `infra/site.tf` sends every method to the API Gateway origin over HTTPS only, uses `Managed-CachingDisabled`, and forwards all viewer headers except `Host` (`Managed-AllViewerExceptHostHeader`). The HTTP API in `infra/api.tf` and `infra/orders.tf` defines exactly three routes, with Lambda proxy integrations using payload format 2.0.

## Common behaviour

| Topic | Behaviour | Source |
| --- | --- | --- |
| Response headers | Every Lambda response has `Content-Type: application/json` and `Cache-Control: no-store`. | `json()` in `lambda/http.ts` |
| Error body (API Lambda) | `{ "errors": string[] }`, with messages in British English meant to be shown to the customer. | `lambda/checkout.ts`, `lambda/order-api.ts` |
| Error body (webhook) | `{ "error": string }`, a single string. | `lambda/webhook-handler.ts` |
| CORS | None configured. The storefront calls `/api/...` on its own origin, so the browser never makes a cross-origin request. No `Access-Control-*` headers are returned, and the HTTP API has no `cors_configuration`. | `infra/api.tf`, `src/scripts/basket-page.ts` |
| Authentication | None. The checkout and order routes are public; the webhook is authenticated by the Stripe signature. | |
| Throttling | The `$default` stage sets `throttling_burst_limit = 20` and `throttling_rate_limit = 10` (requests per second) in `default_route_settings`. No route has its own override, so all three routes get these limits. AWS documents default route settings as limits applied per route rather than one pool for the whole API, but the repo does not say which was intended. There is no WAF and no per-client limit, so one busy client can use up the allowance for everyone. | `infra/api.tf` |
| 403 and 404 | The Lambdas never return them. | `lambda/http.ts` |

### Why the API never returns 403 or 404

The CloudFront distribution has `custom_error_response` blocks that turn any 403 or 404 into a 404 with the body of `/404.html` (`infra/site.tf`). These rules apply to every origin, including the API. A JSON 404 from the Lambda would reach the browser as the site's HTML 404 page, and the client code would not be able to read the error. So missing or invalid things are reported as 400 or 422, and the comment at the top of `lambda/http.ts` records the rule.

### Unknown routes

`lambda/api.ts` returns `400 {"errors":["Unknown route."]}` for any `routeKey` other than its two routes. In production that branch is rarely reachable, because API Gateway only sends the three defined routes to a Lambda. Inference, not tested in the repo: for anything else under `/api/*` (for example `GET /api/checkout` or `POST /api/foo`), an HTTP API with no matching route and no `$default` route answers `404 {"message":"Not Found"}` itself, and CloudFront then replaces that with the site's 404 page. The `400 Unknown route` response is what you see from the local server in `scripts/dev-api.mjs`, which also answers 400 for unknown paths.

### Responses from API Gateway itself

Inference from standard API Gateway behaviour, not from repo code: when throttled, the HTTP API answers `429 {"message":"Too Many Requests"}`, and when a Lambda crashes or times out (10 s for the API Lambda, 15 s for the webhook) it answers `500 {"message":"Internal Server Error"}`. CloudFront only rewrites 403 and 404, so these reach the client unchanged. The storefront shows a generic error for any non-2xx response without an `errors` array.

## POST /api/checkout

Validates a basket and creates a Stripe Checkout Session. Handled by `checkout()` in `lambda/checkout.ts`.

### Request

Body is JSON. The `Content-Type` header is not checked, but the storefront sends `application/json`. If API Gateway delivers the body base64-encoded, the handler decodes it first.

| Field | Type | Rules (from `validateOrder()` in `src/lib/order-rules.ts`) |
| --- | --- | --- |
| `items` | array of `{ id, variant, qty }` | 1 to 30 lines. `id` is a menu item id (the file name in `src/content/menu/`), `variant` a variant id, both strings. `qty` is an integer from 1 to `maxQuantityPerLine` (20 in `src/data/delivery.json`). The item must exist and be available, and the same `id` and `variant` may appear only once. |
| `postcode` | string | Must normalise to a valid UK postcode whose district is in a delivery zone. |
| `deliveryDate` | string `YYYY-MM-DD` | Checked by `checkDeliveryDate()` against the lead time, delivery weekdays, blackout dates and booking window. |
| `notes` | string, optional | Trimmed; at most `maxNotesLength` (450) characters. `null` or missing is allowed. |

The subtotal must also reach `minOrderPence` (1500, so £15.00). Prices are never read from the request; the Lambda prices each line from the `catalog.json` bundled at build time. See [Catalog](primitives/catalog.md) and [Delivery rules](primitives/delivery-rules.md).

### Responses

Checks run in this order:

| Status | Body | When |
| --- | --- | --- |
| 413 | `{"errors":["Order is too large."]}` | The decoded body is over 20,000 bytes (`MAX_BODY_BYTES`). |
| 400 | `{"errors":["Invalid request."]}` | The body is not valid JSON. |
| 422 | `{"errors":[...]}` | `validateOrder()` failed. All problems are listed, for example `"Your basket is empty."`, `"Enter a valid UK postcode."` or `"Sorry, we don't deliver to XX9 1AA yet."`. A body that is JSON but not an object gives `["Invalid order."]`. |
| 500 | `{"errors":["We couldn't start payment. Please try again later."]}` | `SITE_URL` is not set on the function. Logged as `checkout_failed: SITE_URL is not set`. |
| 500 | `{"errors":["We couldn't start payment. Please try again in a moment."]}` | Loading the Stripe key failed, Stripe returned an error, or the session had no URL. Logged as `checkout_failed:` plus `errorSummary()`. |
| 200 | `{"url":"https://checkout.stripe.com/..."}` | Session created. |

The browser only follows the returned `url` if it is `https:` on the host `checkout.stripe.com` (`stripeCheckoutUrl()` in `src/scripts/basket-page.ts`). Any 500 also counts towards the `cakesite-api-errors` alarm (see [How to monitor](how-to-monitor.md)).

### Example

Use real item and variant ids from `src/content/menu/` and a postcode in a zone. The zones in `src/data/delivery.json` are placeholders (`XX1` to `XX4`), so this example uses one of those.

```sh
curl -sS -X POST https://cake.graye.co.uk/api/checkout \
  -H 'Content-Type: application/json' \
  -d '{
    "items": [{ "id": "lemon-drizzle-loaf", "variant": "whole-loaf", "qty": 2 }],
    "postcode": "XX1 1AA",
    "deliveryDate": "YYYY-MM-DD",
    "notes": "Please ring the bell"
  }'
```

Replace `YYYY-MM-DD` with a delivery day at least two days ahead. A successful call creates a real (test mode) Checkout Session in Stripe each time.

## GET /api/order

Returns a summary of a completed Checkout Session for the success page. Handled by `orderSummary()` in `lambda/order-api.ts`.

### Request

| Parameter | Rules |
| --- | --- |
| `session_id` (query string) | Must match `SESSION_ID_RE` in `lambda/order-summary.ts`: `^cs_(test\|live)_[A-Za-z0-9]{10,250}$`. |

### Responses

| Status | Body | When |
| --- | --- | --- |
| 400 | `{"errors":["Invalid order reference."]}` | `session_id` is missing or does not match the pattern. Stripe is not called. |
| 422 | `{"errors":["We couldn't find that order."]}` | Stripe has no such session (`resource_missing`), the session's `status` is not `complete`, or it was created more than 30 days ago (`SUMMARY_MAX_AGE_DAYS`). |
| 500 | `{"errors":["We couldn't load your order details."]}` | Any other failure. Logged as `order_summary_failed:` plus `errorSummary()`. |
| 200 | `OrderSummary` | See below. |

The 200 body has this shape (from the `OrderSummary` interface in `lambda/order-summary.ts`):

```json
{
  "paymentStatus": "paid",
  "items": [{ "name": "Lemon Drizzle Loaf", "quantity": 2, "totalPence": 2800 }],
  "subtotalPence": 2800,
  "deliveryPence": 400,
  "totalPence": 3200,
  "deliveryDate": "2026-11-10",
  "postcodeDistrict": "XX1"
}
```

The values above are illustrative. `paymentStatus` is `"processing"` when Stripe reports the session as `unpaid` (a delayed payment method), otherwise `"paid"`. `deliveryDate` and `postcodeDistrict` can be `null`. The item `name` is the Stripe line item description. The summary never includes the customer's name, email, phone, address, full postcode or notes; [Security](security.md) explains why.

### Example

```sh
curl -sS 'https://cake.graye.co.uk/api/order?session_id=cs_test_REPLACE_WITH_SESSION_ID'
```

## POST /api/stripe/webhook

Receives events from Stripe. Handled by the function built by `createWebhookHandler()` in `lambda/webhook-handler.ts`. Only Stripe should call this route; register it in the Stripe dashboard using the `webhook_url` Terraform output (`infra/outputs.tf`).

### Request

| Part | Rules |
| --- | --- |
| `stripe-signature` header | Required. Verified with `stripe.webhooks.constructEventAsync()` and the `whsec_` signing secret from SSM. |
| Body | The raw event JSON as Stripe sent it, at most 1,000,000 bytes. A base64-encoded body is decoded to bytes and verified as-is. |

The events the README tells you to enable are `checkout.session.completed`, `checkout.session.async_payment_succeeded` and `checkout.session.async_payment_failed`. Other event types are accepted and ignored.

### Responses

Checks run in this order:

| Status | Body | When |
| --- | --- | --- |
| 400 | `{"error":"Missing Stripe signature."}` | No `stripe-signature` header. |
| 413 | `{"error":"Payload too large."}` | Body over 1,000,000 bytes. |
| 400 | `{"error":"Invalid signature."}` | Verification failed (wrong secret, altered body, or an old timestamp). Logged as `webhook_bad_signature`. |
| 200 | `{"received":true,"ignored":"wrong mode"}` | The event's `livemode` does not match `STRIPE_MODE`. Logged as `webhook_wrong_mode`. A 200 tells Stripe to stop retrying. |
| 500 | `{"error":"Processing failed."}` | Processing threw (for example DynamoDB or SNS failed, or an async payment event arrived before its order existed). Logged as `webhook_failed`. Stripe retries, and every step is safe to repeat. |
| 200 | `{"received":true}` | Processed, or a duplicate or ignored event type. Logged as `webhook_ok` with the result. |

## CI smoke test expectations

After each deploy, the `Smoke test` step in `.github/workflows/ci.yml` checks the live site:

| Request | Expected status | What it proves |
| --- | --- | --- |
| `GET /`, `/menu/`, `/basket/`, `/catalog.json` | 200 | Static pages and the catalog are served. |
| `GET /api/order?session_id=x` | 400 | The order route reaches the Lambda, which rejects the id before calling Stripe. A missing route would give CloudFront's 404 page. |
| `POST /api/stripe/webhook` with no headers or body | 400 | The webhook route reaches its Lambda and rejects the missing signature. |

The smoke test does not call `POST /api/checkout`, because a valid request would create a Stripe session. See [Deployment](deployment.md).

## Key source files

| File | Purpose |
| --- | --- |
| `lambda/api.ts` | Routes `POST /api/checkout` and `GET /api/order`; 400 for anything else |
| `lambda/checkout.ts` | Checkout body limit, JSON parsing, validation, session creation |
| `src/lib/order-rules.ts` | `validateOrder()` and the error messages |
| `lambda/order-api.ts`, `lambda/order-summary.ts` | Order summary route, id pattern, 30-day window, response shape |
| `lambda/webhook-handler.ts` | Webhook signature, size and mode checks, status codes |
| `lambda/http.ts` | `json()` response helper and the no-403/404 rule |
| `infra/api.tf`, `infra/orders.tf` | HTTP API, routes, stage throttling |
| `infra/site.tf` | `/api/*` CloudFront behaviour and error page rules |
| `.github/workflows/ci.yml` | Smoke test |
