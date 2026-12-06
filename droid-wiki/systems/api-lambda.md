# API Lambda

Active contributors: jonathangraye

The `cakesite-checkout` Lambda function answers the two public API routes the storefront calls: `POST /api/checkout`, which starts a Stripe Checkout Session, and `GET /api/order`, which returns a privacy-safe summary for the success page. This page covers the function as a unit of code: how it routes, how it talks to Stripe, how it is bundled and how Terraform deploys it.

## Purpose

The API Lambda is the only server code that runs while a customer is shopping. It re-checks every order against the catalog bundled at build time, so the browser never decides a price, and it reads completed sessions back from Stripe without exposing customer contact details. It does not store anything: orders are recorded by the [Webhook Lambda](webhook-lambda.md).

## Directory layout

```
lambda/
  api.ts              entry point, routes on event.routeKey
  checkout.ts         POST /api/checkout
  session.ts          builds Stripe Checkout Session parameters
  order-api.ts        GET /api/order
  order-summary.ts    SESSION_ID_RE and summariseSession()
  stripe-client.ts    cached Stripe client, retrieveSessionWithItems()
  stripe-key.ts       loads the Stripe key from env or SSM, checks the mode
  http.ts             json() and errorSummary()
  dist/api/           build output: index.mjs + catalog.json (git-ignored)
scripts/
  build-lambda.mjs    esbuild bundling for both Lambdas
  dev-api.mjs         local HTTP server on port 8787
infra/
  api.tf              role, log group, function, HTTP API, routes, stage
```

## Key abstractions

| Name | File | Description |
| --- | --- | --- |
| `handler` | `lambda/api.ts` | Switches on `event.routeKey`. Anything other than the two routes gets `400 {"errors":["Unknown route."]}`. |
| `checkout()` | `lambda/checkout.ts` | Decodes the body (base64 if needed), caps it at 20,000 bytes, runs `validateOrder()` and creates the Stripe session. |
| `getCatalog()` | `lambda/checkout.ts` | Reads `catalog.json` from next to the bundle once per container. |
| `buildSessionParams()` | `lambda/session.ts` | Turns a `ValidOrder` into `Stripe.Checkout.SessionCreateParams`: GBP `price_data` lines, GB-only shipping address, one fixed shipping rate for the zone, phone collection, delivery metadata and the success and cancel URLs. |
| `orderSummary()` | `lambda/order-api.ts` | Validates `session_id`, fetches the session and line items, and returns the summary or a 422. |
| `SESSION_ID_RE`, `summariseSession()` | `lambda/order-summary.ts` | `^cs_(test\|live)_[A-Za-z0-9]{10,250}$`, and the mapping from a complete session (at most 30 days old) to `OrderSummary`. |
| `getStripe()` | `lambda/stripe-client.ts` | Creates one Stripe client per container from `loadStripeKey()`. |
| `retrieveSessionWithItems()` | `lambda/stripe-client.ts` | Fetches the session and `listLineItems(limit: 100)` in parallel, because expanding `line_items` returns only the first 10. |
| `loadStripeKey()`, `stripeMode()` | `lambda/stripe-key.ts` | Uses `STRIPE_SECRET_KEY` if set, otherwise reads `STRIPE_SECRET_PARAM` from SSM. Trims the value and refuses a key that does not match `STRIPE_MODE`. |
| `json()`, `errorSummary()` | `lambda/http.ts` | JSON response with `Cache-Control: no-store`; a log line with only the error type, code and message. |

## How it works

### Module graph

```mermaid
graph TD
    API["lambda/api.ts<br/>handler"] -->|"POST /api/checkout"| CO["lambda/checkout.ts"]
    API -->|"GET /api/order"| OA["lambda/order-api.ts"]
    API -->|unknown route| HTTP["lambda/http.ts"]
    CO -->|validateOrder| RULES["src/lib/order-rules.ts"]
    CO -->|rules| DJ["src/data/delivery.json"]
    CO -->|reads at runtime| CAT["catalog.json"]
    CO -->|session params| SES["lambda/session.ts"]
    CO -->|getStripe| SC["lambda/stripe-client.ts"]
    OA -->|summariseSession| OS["lambda/order-summary.ts"]
    OA -->|retrieveSessionWithItems| SC
    OS -->|normalisePostcode| RULES
    SC -->|loadStripeKey| SK["lambda/stripe-key.ts"]
    SK -->|"GetParameter (dynamic import)"| SSM["@aws-sdk/client-ssm"]
```

`lambda/api.ts` holds no logic of its own. Each route module returns its response through `json()` in `lambda/http.ts`. The helper exists partly because of CloudFront: the distribution in `infra/site.tf` replaces 403 and 404 responses with `/404.html`, so the API answers with 400 or 422 instead.

### Request handling in brief

For `POST /api/checkout`, `checkout()` returns 413 for an oversized body, 400 for invalid JSON, 422 with the `validateOrder()` errors, 500 if `SITE_URL` is unset or Stripe fails, and 200 `{ url }` on success. For `GET /api/order`, `orderSummary()` returns 400 for a malformed id, 422 when the session is missing, incomplete or older than 30 days (including Stripe's `resource_missing` error), 500 on other failures, and 200 with the summary. The business rules behind these steps are on [Basket and checkout](../features/basket-and-checkout.md) and [Order summary](../features/order-summary.md). The exact contracts are on the [API](../api.md) page.

Errors are logged as `checkout_failed:` or `order_summary_failed:` followed by `errorSummary(err)`. The order body is never logged, because it contains the customer's postcode and notes.

### Warm-start caching

Three values are computed on first use and kept in module scope with `??=`, so later invocations in the same container skip the work:

- `catalog` in `lambda/checkout.ts`, parsed from `catalog.json` with `readFileSync(new URL('./catalog.json', import.meta.url))`.
- `client` in `lambda/stripe-client.ts`, the Stripe client. Building it calls `loadStripeKey()`, which is where the SSM read happens.
- `webhookSecret` in `lambda/stripe-client.ts`. Only the webhook Lambda uses it.

A consequence is that a rotated Stripe key in SSM is only picked up by new containers. Deploying the function, or waiting for idle containers to be recycled, refreshes it.

`loadStripeKey()` imports `@aws-sdk/client-ssm` dynamically and only when `STRIPE_SECRET_KEY` is empty. In Lambda the SDK comes from the Node.js runtime; locally it comes from `devDependencies`.

### Bundling

`npm run build` runs `astro build` and then `scripts/build-lambda.mjs`. The script:

1. Exits with an error if `dist/catalog.json` does not exist yet.
2. Deletes `lambda/dist/` and bundles `lambda/api.ts` to `lambda/dist/api/index.mjs` (and `lambda/webhook-handler.ts` to `lambda/dist/webhook/index.mjs`) with esbuild: `bundle: true`, `platform: 'node'`, `target: 'node24'`, `format: 'esm'`.
3. Marks `@aws-sdk/*` as external, since the runtime provides it.
4. Adds a banner that defines `require` with `createRequire(import.meta.url)`. Stripe is bundled as CommonJS and calls `require()` for Node built-ins, which an ESM bundle does not have otherwise.
5. Copies `dist/catalog.json` to `lambda/dist/api/catalog.json`.

Shared code under `src/lib/` and `src/data/delivery.json` is compiled into the bundle, so the browser and the Lambda run the same `validateOrder()`.

### Deployment (`infra/api.tf`)

| Resource | Settings |
| --- | --- |
| `aws_iam_role.checkout` (`cakesite-checkout`) | Trusts `lambda.amazonaws.com`. `permissions_boundary` is `cakesite-workload-boundary`, built from the account id in `local.workload_boundary_arn`. |
| `aws_iam_role_policy.checkout` | `logs:CreateLogStream` and `logs:PutLogEvents` on its log group; `ssm:GetParameter` on the `stripe_secret_param_name` parameter only. |
| `aws_cloudwatch_log_group.checkout` | `/aws/lambda/cakesite-checkout`, 14-day retention. The function's `logging_config` points at it with `log_format = "Text"`. |
| `data.archive_file.checkout` | Zips `lambda/dist/api` to `infra/.build/checkout.zip`. `source_code_hash` makes Terraform redeploy when the zip changes. |
| `aws_lambda_function.checkout` | `nodejs24.x`, `arm64`, handler `index.handler`, 256 MB, 10 s timeout. Environment: `SITE_URL = https://${var.domain_name}`, `STRIPE_MODE`, `STRIPE_SECRET_PARAM`. |
| `aws_apigatewayv2_api.checkout` | HTTP API named `cakesite-checkout`. The webhook route in `infra/orders.tf` shares it. |
| `aws_apigatewayv2_integration.checkout` | `AWS_PROXY`, payload format 2.0. |
| `aws_apigatewayv2_route.checkout`, `.order` | `POST /api/checkout` and `GET /api/order`, both to the integration above. |
| `aws_apigatewayv2_stage.default` | `$default`, `auto_deploy = true`, throttling burst 20 and rate 10 requests per second for every route. |
| `aws_lambda_permission.api_gateway` | Lets API Gateway invoke the function from `${execution_arn}/*/*`. |

CloudFront forwards `/api/*` to this API without caching. See [Infrastructure](infrastructure.md) for the distribution and [Deployment](../deployment.md) for how CI applies it.

### Running locally

`npm run dev:api` runs `astro build`, `scripts/build-lambda.mjs` and then `node --env-file-if-exists=.env scripts/dev-api.mjs`. The dev server:

- Sets `SITE_URL` to `http://localhost:4321` unless it is already set.
- Imports the built bundles from `lambda/dist/api/index.mjs` and `lambda/dist/webhook/index.mjs`, so it runs the same code that ships.
- Listens on port 8787 and maps `POST /api/checkout`, `GET /api/order` and `POST /api/stripe/webhook` to the right handler. Other routes get 400.
- Builds a minimal API Gateway v2 event (`routeKey`, `rawPath`, `queryStringParameters`, lower-cased `headers`, `body`, `isBase64Encoded: false`).

With `STRIPE_SECRET_KEY` in `.env`, `loadStripeKey()` never touches SSM. Run `npm run dev` in another terminal; `astro.config.mjs` proxies `/api` to port 8787. Because the server serves the built bundle, code changes need another `npm run dev:api`. See [Getting started](../overview/getting-started.md).

## Integration points

- **Storefront.** `src/scripts/basket-page.ts` posts to `/api/checkout` and `src/scripts/order-summary.ts` calls `/api/order`. See [Storefront](storefront.md).
- **Shared rules and catalog.** `validateOrder()`, `normalisePostcode()` and `formatDeliveryDate()` from `src/lib/order-rules.ts`, the `Catalog` type from `src/lib/catalog.ts`, and the build-time `catalog.json`. See [Catalog](../primitives/catalog.md) and [Delivery rules](../primitives/delivery-rules.md).
- **Stripe.** `checkout.sessions.create`, `checkout.sessions.retrieve` and `checkout.sessions.listLineItems`. The session metadata written here (`delivery_date`, `delivery_postcode`, `delivery_zone`, `customer_notes`) is what the webhook reads later.
- **SSM Parameter Store.** The Stripe secret key, at `/cakesite/stripe_secret_key` by default. See [Configuration](../reference/configuration.md) and [Security](../security.md).
- **Monitoring.** 5xx responses count towards the `cakesite-api-errors` alarm. See [How to monitor](../how-to-monitor.md).

## Entry points for modification

To add a route, add a `case` to the switch in `lambda/api.ts`, a route module that returns `json()`, and an `aws_apigatewayv2_route` in `infra/api.tf`; also add it to the `routes` map in `scripts/dev-api.mjs`. To change what Stripe shows or collects, edit `buildSessionParams()` in `lambda/session.ts` and its tests in `tests/session.test.ts`. Never return 403 or 404 from a new route.

## Key source files

| File | Purpose |
| --- | --- |
| `lambda/api.ts` | Lambda entry point and router |
| `lambda/checkout.ts` | Body limits, validation against the bundled catalog, session creation |
| `lambda/session.ts` | Stripe Checkout Session parameters |
| `lambda/order-api.ts` | `GET /api/order` handler |
| `lambda/order-summary.ts` | Session id pattern, 30-day window, `OrderSummary` shape |
| `lambda/stripe-client.ts` | Cached Stripe client and line item fetching |
| `lambda/stripe-key.ts` | Stripe key and webhook secret loading, mode checks |
| `lambda/http.ts` | JSON responses and log-safe error text |
| `scripts/build-lambda.mjs` | esbuild bundling and catalog copy |
| `scripts/dev-api.mjs` | Local server for both Lambdas |
| `infra/api.tf` | IAM, logs, function, HTTP API, routes and stage |
