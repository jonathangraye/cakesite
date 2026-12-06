# Architecture

cakesite has three parts: a static Astro site, two small Lambda functions for payments and orders, and the AWS infrastructure that serves them. This page shows how they connect at build time and at request time.

## Components

```mermaid
graph LR
    subgraph Browser
        Pages[Static pages]
        Basket[Basket scripts]
    end
    subgraph AWS
        CF[CloudFront<br/>cake.graye.co.uk]
        S3[(S3 site bucket)]
        APIGW[API Gateway<br/>HTTP API]
        Checkout[cakesite-checkout<br/>Lambda]
        Webhook[cakesite-webhook<br/>Lambda]
        SSM[(SSM Parameter Store)]
        DDB[(DynamoDB<br/>cakesite-orders)]
        SNS[SNS<br/>cakesite-alerts]
    end
    Stripe[Stripe]
    Email[Baker's inbox]

    Pages -->|GET pages, catalog.json| CF
    Basket -->|/api/checkout, /api/order| CF
    CF -->|default behaviour| S3
    CF -->|/api/*| APIGW
    APIGW --> Checkout
    APIGW --> Webhook
    Checkout -->|create / read sessions| Stripe
    Stripe -->|signed events| CF
    Webhook -->|read session, flag payment| Stripe
    Checkout -->|Stripe key| SSM
    Webhook -->|Stripe key, webhook secret| SSM
    Webhook -->|store order| DDB
    Webhook -->|alerts| SNS
    SNS --> Email
```

- **CloudFront** (`infra/site.tf`) is the only public entry point. It serves files from a private S3 bucket and forwards `/api/*` to the API Gateway HTTP API without caching.
- **The API Lambda** (`lambda/api.ts`) handles `POST /api/checkout` and `GET /api/order`. See [API Lambda](../systems/api-lambda.md).
- **The webhook Lambda** (`lambda/webhook-handler.ts`) handles `POST /api/stripe/webhook`. See [Webhook Lambda](../systems/webhook-lambda.md).
- **Stripe** hosts the payment page, sends receipts and calls the webhook after payment.
- **DynamoDB** (`infra/orders.tf`) stores one item per paid Checkout Session, with a `byDeliveryDate` index for the baking list.
- **SNS** emails alerts for address mismatches, failed delayed payments and API server errors.
- **SSM Parameter Store** holds the Stripe secret key and webhook signing secret. Terraform never sees their values.

## Build pipeline

Everything the site and the API Lambda know about the menu comes from Markdown files, through one build.

```mermaid
graph TD
    MD[src/content/menu/*.md] -->|schema check| Astro[astro build]
    Rules[src/data/delivery.json] --> Astro
    Img[src/assets/menu/*.png] -->|resize with sharp| Astro
    Astro --> Dist[dist/ HTML, CSS, JS, images]
    Astro --> Cat[dist/catalog.json]
    Cat --> Bundle[scripts/build-lambda.mjs<br/>esbuild]
    LambdaSrc[lambda/*.ts + src/lib/*.ts] --> Bundle
    Bundle --> LD[lambda/dist/api + lambda/dist/webhook]
    LD -->|zip + apply| TF[Terraform infra/]
    Dist -->|aws s3 sync| S3[(S3 site bucket)]
```

1. `astro build` validates every menu file against the schema in `src/content.config.ts`. A bad file stops the build.
2. Astro renders every page, including one page per menu item from `src/pages/menu/[id].astro`, and writes `dist/catalog.json` from `src/pages/catalog.json.ts`.
3. `scripts/build-lambda.mjs` bundles both Lambdas with esbuild and copies `dist/catalog.json` into the API Lambda's folder. The Lambda prices orders from this copy.
4. `scripts/deploy.sh` runs `terraform apply` (which zips and uploads the Lambda bundles), syncs `dist/` to S3 and invalidates CloudFront.

[Menu management](../features/menu-management.md) and [Deployment](../deployment.md) cover these steps in detail.

## Request flow: placing an order

```mermaid
sequenceDiagram
    participant B as Browser
    participant L as cakesite-checkout
    participant S as Stripe
    participant W as cakesite-webhook
    participant D as DynamoDB
    B->>B: validateOrder() on basket, postcode, date
    B->>L: POST /api/checkout {items, postcode, deliveryDate, notes}
    L->>L: validateOrder() against bundled catalog
    L->>S: checkout.sessions.create()
    S-->>L: session URL
    L-->>B: {url}
    B->>S: redirect to checkout.stripe.com
    S-->>B: redirect to /order/success/?session_id=...
    S->>W: checkout.session.completed (signed)
    W->>S: retrieve session + line items
    W->>D: PutItem if not already stored
    W->>S: update PaymentIntent metadata (address_check)
    B->>L: GET /api/order?session_id=...
    L->>S: retrieve session + line items
    L-->>B: items, totals, delivery date, postcode district
```

The same `validateOrder()` function in `src/lib/order-rules.ts` runs in the browser and in the Lambda. The browser copy gives instant feedback. The Lambda copy is the one that counts, and it ignores any prices the browser might send. See [Basket and checkout](../features/basket-and-checkout.md), [Order recording](../features/order-recording.md) and [Order summary](../features/order-summary.md).

## Code layout

| Directory | Purpose | Wiki page |
| --- | --- | --- |
| `src/pages/`, `src/layouts/`, `src/components/`, `src/styles/` | Storefront pages and UI | [Storefront](../systems/storefront.md) |
| `src/scripts/` | Browser JavaScript (basket, checkout form, order summary) | [Storefront](../systems/storefront.md) |
| `src/content/menu/`, `src/content.config.ts`, `src/assets/menu/` | Menu items, schema and photos | [Menu management](../features/menu-management.md) |
| `src/lib/` | Logic shared by the browser and the Lambdas | [Delivery rules](../primitives/delivery-rules.md), [Catalog](../primitives/catalog.md) |
| `src/data/delivery.json` | Zones, fees, delivery days, limits | [Delivery rules](../primitives/delivery-rules.md) |
| `lambda/` | Both Lambda functions | [API Lambda](../systems/api-lambda.md), [Webhook Lambda](../systems/webhook-lambda.md) |
| `infra/`, `infra/bootstrap/`, `infra/functions/` | Terraform stacks and the CloudFront function | [Infrastructure](../systems/infrastructure.md) |
| `scripts/` | Lambda bundling, local API server, deploy script | [Tooling](../how-to-contribute/tooling.md) |
| `tests/` | Vitest unit tests | [Testing](../how-to-contribute/testing.md) |
| `.github/` | CI workflow and Dependabot | [Deployment](../deployment.md) |

## Language breakdown

Counted from tracked files on 2026-11-01, excluding `package-lock.json` and Terraform lock files.

```mermaid
xychart-beta horizontal
    title "Lines by file type"
    x-axis ["TypeScript", "Terraform", "Astro", "CSS", "Markdown", "YAML", "MJS/JS", "JSON", "Shell"]
    y-axis "Lines" 0 --> 2200
    bar [2062, 1267, 708, 363, 274, 159, 94, 66, 22]
```

TypeScript covers the Lambdas, shared logic, browser scripts and tests. See [By the numbers](../by-the-numbers.md) for more statistics.

## Key design choices

- **Static first.** Pages are built once and served from a CDN, so there is no web server to run or patch. Only payment and order handling run as Lambdas.
- **The build is the menu check.** Menu files are data with a strict schema. A typo in an allergen or a missing price fails CI before anything deploys.
- **One price list.** `dist/catalog.json` is built from the menu and bundled into the API Lambda. The browser never decides a price.
- **Stripe holds customer data during payment.** Stripe Checkout collects card, address and contact details. The webhook copies what the baker needs into DynamoDB.
- **Idempotent webhooks.** Stripe may deliver an event more than once, so each step in `lambda/webhook.ts` is safe to repeat.
- **Least-privilege deploys.** GitHub Actions signs in to AWS with OIDC, and every role the pipeline creates carries a permissions boundary. See [Security](../security.md).

[Design decisions](../background/design-decisions.md) explains the reasons behind these choices.
