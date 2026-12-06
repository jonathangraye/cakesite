# cakesite overview

cakesite is a website for ordering plant-based cakes and bakes for local delivery in the UK. Customers browse the menu, fill a basket, check that their postcode is in a delivery zone, pick a preferred delivery date and pay through Stripe Checkout. The baker gets each paid order in a DynamoDB table and an email alert when something needs attention.

The site is live at [cake.graye.co.uk](https://cake.graye.co.uk). It is not trading yet: Stripe runs in test mode, the delivery zones are placeholders (`XX1` to `XX4`) and the menu photos are flat placeholder images.

## What the project does

| Who | What they do | Where it happens |
| --- | --- | --- |
| Customer | Browses the menu and product pages | Static pages built by Astro from `src/pages/` |
| Customer | Adds items to a basket | `src/scripts/basket.ts` (stored in the browser's `localStorage`) |
| Customer | Checks postcode and delivery date, then pays | `src/scripts/basket-page.ts`, then `POST /api/checkout` in `lambda/checkout.ts`, then Stripe Checkout |
| Customer | Sees an order summary after paying | `src/pages/order/success.astro` calling `GET /api/order` in `lambda/order-api.ts` |
| Baker | Adds or edits menu items | One Markdown file per item in `src/content/menu/` |
| Baker | Changes delivery zones, fees and days | `src/data/delivery.json` |
| Baker | Sees paid orders and alerts | DynamoDB table `cakesite-orders`, SNS topic `cakesite-alerts`, written by `lambda/webhook.ts` |

## Tech stack

- **Site:** [Astro](https://astro.build) 7 static site generator, TypeScript, one global stylesheet (`src/styles/global.css`), self-hosted Fraunces and DM Sans fonts.
- **Payments:** Stripe Checkout (hosted payment page), Stripe webhooks, `stripe` Node SDK.
- **Backend:** two Node.js 24 AWS Lambda functions behind an API Gateway HTTP API.
- **Storage and alerts:** DynamoDB for orders, SNS email for alerts, SSM Parameter Store for Stripe secrets.
- **Hosting:** S3 and CloudFront, with an ACM certificate and Route 53 DNS.
- **Infrastructure as code:** Terraform in `infra/` and `infra/bootstrap/`.
- **CI/CD:** GitHub Actions (`.github/workflows/ci.yml`). Every push to `main` deploys.
- **Tests:** Vitest unit tests in `tests/`.

## How the pieces connect

The site is plain HTML, CSS and a little JavaScript, built ahead of time and served from S3. Only three URLs run code on a server, all under `/api/`:

| Route | Lambda | Purpose |
| --- | --- | --- |
| `POST /api/checkout` | `cakesite-checkout` | Validates the basket and creates a Stripe Checkout Session |
| `GET /api/order` | `cakesite-checkout` | Returns a privacy-safe summary of a completed order |
| `POST /api/stripe/webhook` | `cakesite-webhook` | Receives Stripe events and records paid orders |

See [Architecture](architecture.md) for diagrams of the request and build flows.

## Quick links

- [Getting started](getting-started.md): install, run locally, test, deploy.
- [Architecture](architecture.md): components and data flows.
- [Glossary](glossary.md): terms like zone, lead time and address check.
- [Menu management](../features/menu-management.md): how menu files become pages and prices.
- [Basket and checkout](../features/basket-and-checkout.md): the path from basket to Stripe.
- [Order recording](../features/order-recording.md): what happens after a customer pays.
- [Deployment](../deployment.md): the CI pipeline and the deploy script.
- [Security](../security.md): trust boundaries, IAM and secrets.
- [Patterns and conventions](../how-to-contribute/patterns-and-conventions.md): how code in this repo is written.

## Project status

The README's "Going live checklist" in `README.md` lists what remains before taking real orders:

- Real delivery zones and fees in `src/data/delivery.json`.
- A real business name and email in `src/site.ts`.
- Real photos for every menu item in `src/assets/menu/`.
- A live Stripe key in SSM and `stripe_mode = "live"` in Terraform.
- A live-mode webhook endpoint and its signing secret.
- Stripe receipt and notification emails.
- Privacy policy and terms pages.

[Cleanup opportunities](../cleanup-opportunities.md) tracks these placeholders in more detail.
