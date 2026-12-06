# Systems

Active contributors: jonathangraye

cakesite is made of four systems: a static Astro storefront, two Lambda functions behind an API Gateway HTTP API, and the Terraform that creates and hosts them. This section has one page per system.

| System | What it is | Page |
| --- | --- | --- |
| Storefront | The Astro site in `src/`: pages, layout, components, styles and the browser scripts for the basket and success page. | [Storefront](storefront.md) |
| API Lambda | `cakesite-checkout` (`lambda/api.ts`): `POST /api/checkout` creates a Stripe Checkout Session and `GET /api/order` returns the success-page summary. | [API Lambda](api-lambda.md) |
| Webhook Lambda | `cakesite-webhook` (`lambda/webhook-handler.ts`): `POST /api/stripe/webhook` verifies Stripe events, stores paid orders in DynamoDB and sends alerts through SNS. | [Webhook Lambda](webhook-lambda.md) |
| Infrastructure | Terraform in `infra/` (S3, CloudFront, DNS, API Gateway, Lambdas, DynamoDB, SNS) and `infra/bootstrap/` (state bucket, GitHub OIDC roles, permissions boundary). | [Infrastructure](infrastructure.md) |

## How they relate

```mermaid
graph LR
    Browser[Customer's browser]
    subgraph Infra["Infrastructure (infra/)"]
        CF[CloudFront]
        S3[(S3 site bucket)]
        APIGW[API Gateway HTTP API]
        API[API Lambda<br/>cakesite-checkout]
        WH[Webhook Lambda<br/>cakesite-webhook]
    end
    Store[Storefront build<br/>dist/]
    Stripe[Stripe]

    Store -->|uploaded to| S3
    Browser -->|pages, catalog.json| CF
    CF -->|static files| S3
    Browser -->|"/api/checkout, /api/order"| CF
    CF -->|"/api/*"| APIGW
    APIGW -->|checkout and order routes| API
    APIGW -->|webhook route| WH
    API -->|create and read sessions| Stripe
    Stripe -->|signed events via CloudFront| WH
```

The storefront is built into `dist/` and uploaded to the S3 bucket. The browser loads pages from CloudFront and calls the API Lambda through the same domain on `/api/*`. Stripe calls the webhook Lambda after payment, also through CloudFront. The infrastructure stacks create every AWS resource in the diagram. See [Architecture](../overview/architecture.md) for the full picture, including SSM, DynamoDB and SNS.

## Shared logic

Code that both the browser and the Lambdas run lives in `src/lib/` (order rules, catalog types and money helpers, menu options) with delivery settings in `src/data/delivery.json`. It is documented under [Primitives](../primitives/index.md) rather than under any one system.
