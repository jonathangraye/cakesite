# Configuration

This page lists every setting in cakesite, where it is set, its current value and what reads it. Most behaviour is controlled by `src/data/delivery.json`, the menu files and a handful of Terraform variables; secrets live in AWS SSM Parameter Store and never appear in the repo.

## Where settings live

| Area | File or place | Changed by | Takes effect |
| --- | --- | --- | --- |
| Delivery rules | `src/data/delivery.json` | Editing the file | Next build and deploy (pages, basket and both Lambdas) |
| Site constants | `src/site.ts` | Editing the file | Next build and deploy |
| Menu items | `src/content/menu/*.md` | Editing the files | Next build and deploy |
| Local API | `.env` (copied from `.env.example`) | Developer | Restart `npm run dev:api` |
| Lambda environment | `infra/api.tf`, `infra/orders.tf` | Terraform | `terraform apply` |
| Terraform variables | `infra/variables.tf`, `infra/bootstrap/variables.tf`, optional `infra/terraform.tfvars` | Terraform | `terraform apply` |
| CI | `.github/workflows/ci.yml`, GitHub repo variables and secrets | Repo settings | Next workflow run |
| Secrets | SSM parameters under `/cakesite/` | AWS CLI, by hand | Next Lambda cold start (values are cached per instance) |
| Stripe | Stripe dashboard | By hand | Immediately |

## Delivery rules (`src/data/delivery.json`)

The meaning of each field and how the checks use it are in [Delivery rules](../primitives/delivery-rules.md). The file is imported as JSON and typed as `DeliveryRules`; there is no runtime validation.

| Name | Current value | Used by | Notes |
| --- | --- | --- | --- |
| `minLeadDays` | `2` | `deliveryWindow()` in `src/lib/order-rules.ts`, product and home pages | Floor for every order; items can ask for more with `leadTimeDays`. |
| `maxAdvanceDays` | `60` | `deliveryWindow()`, `checkDeliveryDate()` | Booking window from UK today. |
| `deliveryWeekdays` | `[2, 3, 4, 5, 6]` | `checkDeliveryDate()`, `deliveryDaysSentence()`, `deliveryDaysRange()` | ISO weekdays, so Tuesday to Saturday. |
| `blackoutDates` | `["2026-12-25", "2026-12-26"]` | `checkDeliveryDate()`, `src/pages/delivery.astro` | `YYYY-MM-DD`. |
| `minOrderPence` | `1500` | `validateOrder()`, home, basket and delivery pages | Subtotal before delivery. |
| `maxQuantityPerLine` | `20` | `validateOrder()`, quantity stepper in `src/pages/menu/[id].astro` | |
| `maxNotesLength` | `450` | `validateOrder()`, basket page | Measured after trimming. |
| `zones[]` | `zone-a` (fee `400`, `XX1`, `XX2`), `zone-b` (fee `700`, `XX3`, `XX4`) | `findZone()`, `lambda/session.ts` (shipping rate), `lambda/order-record.ts` (address check) | Placeholders. Replacing them is on the going-live checklist in `README.md`. |

## Site constants (`src/site.ts`)

| Name | Current value | Used by | Notes |
| --- | --- | --- | --- |
| `site.name` | `cakesite` | `src/layouts/Base.astro` (page title suffix, header and footer brand, copyright) | |
| `site.tagline` | `Plant-based cakes and bakes, baked to order and delivered locally.` | `src/layouts/Base.astro` (default meta description, footer), `src/pages/index.astro` (hero) | |
| `site.email` | `orders@example.com` | `src/layouts/Base.astro` (footer), `src/pages/order/success.astro` | Placeholder; the comment in the file says to replace it before launch. |

## Menu item front matter

Full rules, examples and the failure messages are in [Menu management](../features/menu-management.md). The schema is `src/content.config.ts`, and `z.strictObject` rejects any field not listed here.

| Field | Required | Default |
| --- | --- | --- |
| `name`, `summary`, `category`, `image`, `imageAlt`, `variants`, `allergens`, `ingredients` | Yes | none |
| `mayContain` | No | `[]` |
| `dietary` | No | `[]` |
| `leadTimeDays` | No | `2` (integer, 0 to 30) |
| `available` | No | `true` |
| `featured` | No | `false` |
| `sortOrder` | No | `100` |

Files whose names start with `_` (such as `src/content/menu/_template.md`) are not loaded.

## Local API (`.env`)

`npm run dev:api` starts Node with `--env-file-if-exists=.env`, so the file is optional. `.env.example` documents it, and `.gitignore` excludes `.env` and `.env.*` apart from the example.

| Name | Default | Used by | Notes |
| --- | --- | --- | --- |
| `STRIPE_SECRET_KEY` | empty | `loadStripeKey()` in `lambda/stripe-key.ts` | A test key (`sk_test_` or `rk_test_`). Without it, the code falls back to `STRIPE_SECRET_PARAM` and fails with "Set STRIPE_SECRET_KEY (local) or STRIPE_SECRET_PARAM (AWS)". |
| `STRIPE_MODE` | `test` (in `.env.example`, and in code when unset) | `stripeMode()` in `lambda/stripe-key.ts` | Must be `test` or `live`. The key prefix must match the mode. |
| `STRIPE_WEBHOOK_SECRET` | empty | `loadWebhookSecret()` in `lambda/stripe-key.ts` | Printed by `stripe listen`. Must start with `whsec_`. Without it, every local webhook call gets `400 Invalid signature.`, because the handler treats any verification error as a bad signature. |
| `SITE_URL` | `http://localhost:4321` | `lambda/checkout.ts` (success and cancel URLs) | Not in `.env.example`; `scripts/dev-api.mjs` sets it with `??=` if it is missing. |

`scripts/dev-api.mjs` listens on port `8787` (hard-coded). With no `ORDERS_TABLE` or `ALERT_TOPIC_ARN` and no `AWS_LAMBDA_FUNCTION_NAME`, the webhook uses the in-memory store and console alerts from `lambda/dev-adapters.ts`. See [Getting started](../overview/getting-started.md).

## Lambda environment variables

Set by Terraform in the `environment` block of each function.

| Variable | `cakesite-checkout` (`infra/api.tf`) | `cakesite-webhook` (`infra/orders.tf`) | Read by |
| --- | --- | --- | --- |
| `SITE_URL` | `https://${var.domain_name}` | not set | `checkout()` in `lambda/checkout.ts`. If missing, logs `checkout_failed: SITE_URL is not set` and returns 500. |
| `STRIPE_MODE` | `var.stripe_mode` | `var.stripe_mode` | `stripeMode()`. The webhook calls it at module load to decide which `livemode` to accept, so a bad value fails the cold start. |
| `STRIPE_SECRET_PARAM` | `var.stripe_secret_param_name` | `var.stripe_secret_param_name` | `loadStripeKey()`, only when `STRIPE_SECRET_KEY` is empty. |
| `STRIPE_WEBHOOK_SECRET_PARAM` | not set | `var.stripe_webhook_secret_param_name` | `loadWebhookSecret()`, only when `STRIPE_WEBHOOK_SECRET` is empty. |
| `ORDERS_TABLE` | not set | `aws_dynamodb_table.orders.name` (`cakesite-orders`) | `productionDeps()` in `lambda/webhook-handler.ts`. |
| `ALERT_TOPIC_ARN` | not set | `aws_sns_topic.alerts.arn` | `productionDeps()`. |
| `AWS_LAMBDA_FUNCTION_NAME` | set by the Lambda runtime | set by the Lambda runtime | `productionDeps()` throws "ORDERS_TABLE and ALERT_TOPIC_ARN must be set in Lambda" if it is set and either of those is missing, so a deployed webhook can't fall back to the in-memory store. |

Both loaders prefer a direct value (`STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`) over the SSM parameter name, and both `.trim()` the result. In AWS only the parameter names are set. Other function settings:

| Setting | Checkout | Webhook |
| --- | --- | --- |
| Runtime and architecture | `nodejs24.x`, `arm64` | `nodejs24.x`, `arm64` |
| Memory | 256 MB | 256 MB |
| Timeout | 10 s | 15 s |
| Handler | `index.handler` | `index.handler` |
| Log group retention | 14 days | 14 days |

The HTTP API `$default` stage throttles at burst 20 and rate 10 (`infra/api.tf`). See [Infrastructure](../systems/infrastructure.md).

## Terraform variables

### Main stack (`infra/variables.tf`)

AWS credentials come from the environment (`AWS_PROFILE` locally, OIDC in CI). Overrides go in `infra/terraform.tfvars`, which is gitignored; `infra/terraform.tfvars.example` shows the format.

| Variable | Type | Default | Validation and notes |
| --- | --- | --- | --- |
| `project` | string | `cakesite` | Name prefix for every resource. |
| `aws_region` | string | `eu-west-2` | Provider region and SSM ARNs. The backend region is set separately in `infra/backend.tf`. |
| `hosted_zone_name` | string | `graye.co.uk` | Existing Route 53 public zone. |
| `domain_name` | string | `cake.graye.co.uk` | Must be inside `hosted_zone_name`. |
| `stripe_mode` | string | `test` | Must be `test` or `live`. |
| `stripe_secret_param_name` | string | `/cakesite/stripe_secret_key` | SSM SecureString name. |
| `stripe_webhook_secret_param_name` | string | `/cakesite/stripe_webhook_secret` | SSM SecureString name. |
| `alert_email` | string, `sensitive` | `""` | Empty or matching `^[^@\s]+@[^@\s]+\.[^@\s]+$`. Empty means no email subscription. In CI it comes from the `ALERT_EMAIL` secret through `TF_VAR_alert_email`; the description in the file calls it a "repo variable", which is out of date. |

### Bootstrap stack (`infra/bootstrap/variables.tf`)

| Variable | Type | Default | Notes |
| --- | --- | --- | --- |
| `project` | string | `cakesite` | |
| `aws_region` | string | `eu-west-2` | |
| `github_repo` | string | `jonathangraye/cakesite` | Repo allowed to deploy. |
| `github_sub_prefix` | string | `repo:jonathangraye@71887682/cakesite@1441907430` | Immutable OIDC subject format, so a renamed or recreated repo can't inherit access. |
| `hosted_zone_name` | string | `graye.co.uk` | |
| `site_domains` | list(string) | `["cake.graye.co.uk"]` | Names (and subdomains) the deploy role may create records for. |
| `cloudfront_distribution_id` | string | `E1R1HKLBFXWJDX` | The only distribution the deploy role may change. |
| `cloudfront_oac_id` | string | `E1DK2LZL4HIAX0` | The only origin access control the deploy role may change. |
| `certificate_arn` | string | `arn:aws:acm:us-east-1:856359718185:certificate/dced18a1-51f4-4d46-b6f3-8439d270ebf1` | The us-east-1 ACM certificate. |

No bootstrap variable has a validation block.

## Terraform outputs

| Stack | Output | Value | Used by |
| --- | --- | --- | --- |
| Main | `site_url` | `https://${var.domain_name}` | `scripts/deploy.sh`, CI smoke test |
| Main | `site_bucket` | S3 site bucket name | `scripts/deploy.sh` |
| Main | `distribution_id` | CloudFront distribution id | `scripts/deploy.sh` (invalidation) |
| Main | `api_endpoint` | API Gateway endpoint | Reference only |
| Main | `stripe_secret_param_name` | `var.stripe_secret_param_name` | Reference only |
| Main | `webhook_url` | `https://${var.domain_name}/api/stripe/webhook` | Registering the Stripe webhook |
| Main | `orders_table` | `cakesite-orders` | Reference only |
| Main | `alert_topic_arn` | SNS topic ARN | Reference only |
| Bootstrap | `state_bucket` | State bucket name | Reference only |
| Bootstrap | `deploy_role_arn` | Deploy role ARN | Value for the `AWS_DEPLOY_ROLE_ARN` repo variable |
| Bootstrap | `plan_role_arn` | Plan role ARN | Value for the `AWS_PLAN_ROLE_ARN` repo variable |
| Bootstrap | `workload_boundary_arn` | Boundary policy ARN | The main stack rebuilds this ARN itself in `infra/api.tf` |

## State backends

| Setting | `infra/backend.tf` | `infra/bootstrap/backend.tf` |
| --- | --- | --- |
| Type | `s3` | `s3` |
| `bucket` | `cakesite-tfstate-856359718185` | `cakesite-tfstate-856359718185` |
| `key` | `cakesite/main.tfstate` | `cakesite/bootstrap.tfstate` |
| `region` | `eu-west-2` | `eu-west-2` |
| `encrypt` | `true` | `true` |
| `use_lockfile` | `true` | `true` |

The CI plan job runs with `-lock=false` because the plan role is read-only. See [Deployment](../deployment.md).

## GitHub Actions

| Name | Kind | Value | Used by |
| --- | --- | --- | --- |
| `AWS_DEPLOY_ROLE_ARN` | Repo variable (`vars.`) | Bootstrap `deploy_role_arn` | `deploy` job, `aws-actions/configure-aws-credentials` |
| `AWS_PLAN_ROLE_ARN` | Repo variable (`vars.`) | Bootstrap `plan_role_arn` | `plan` job |
| `ALERT_EMAIL` | Repo secret (`secrets.`) | Alert address | `TF_VAR_alert_email` in the `plan` and `deploy` jobs. A secret so it stays out of public logs. |
| `TF_VERSION` | Workflow `env` | `1.17.1` | `hashicorp/setup-terraform` |
| `NODE_VERSION` | Workflow `env` | `24` | `actions/setup-node` |
| `AWS_REGION` | Workflow `env` | `eu-west-2` | `configure-aws-credentials` |

Other workflow settings in `.github/workflows/ci.yml`: top-level `permissions: contents: read`; `id-token: write` only on `plan` and `deploy`; `deploy` uses concurrency group `deploy-production` with `cancel-in-progress: false`; `plan` is skipped for fork and Dependabot pull requests. No `TF_VAR_stripe_mode` is set, so CI always applies the default `test` unless `infra/variables.tf` changes.

## SSM parameters

| Name | Type | Created by | Read by | Format check |
| --- | --- | --- | --- | --- |
| `/cakesite/stripe_secret_key` | SecureString | Hand, with `aws ssm put-parameter` (see `README.md`) | Both Lambdas | `sk_` or `rk_` with `_test_` or `_live_` matching `STRIPE_MODE` |
| `/cakesite/stripe_webhook_secret` | SecureString | Hand | Webhook Lambda only | Starts with `whsec_` |

Terraform only refers to these by name, so the values never enter state. Each role's policy grants `ssm:GetParameter` on exactly the parameters it needs, and the workload boundary in `infra/bootstrap/boundary.tf` caps SSM access to `/cakesite/*`. See [Security](../security.md).

## Stripe dashboard

From the "Stripe setup" section of `README.md`:

| Setting | Value |
| --- | --- |
| API key | Restricted key with Checkout Sessions: Write, PaymentIntents: Write and Products: Read (a standard `sk_test_` key also works) |
| Webhook endpoint | `https://cake.graye.co.uk/api/stripe/webhook` (the `webhook_url` output) |
| Webhook events | `checkout.session.completed`, `checkout.session.async_payment_succeeded`, `checkout.session.async_payment_failed` |
| Customer receipts | Settings, Emails, Successful payments (not sent in test mode) |
| Seller notifications | Email notifications for successful payments in the user's notification settings |

Going live needs a live key, a live-mode webhook endpoint with its own secret, and `stripe_mode = "live"`.

## Astro and TypeScript

| File | Setting | Value | Notes |
| --- | --- | --- | --- |
| `astro.config.mjs` | `site` | `https://cake.graye.co.uk` | Astro's canonical site URL. No code in `src/` reads `Astro.site`; the Lambda uses `SITE_URL` instead. |
| `astro.config.mjs` | `vite.server.proxy` | `{ '/api': 'http://localhost:8787' }` | Dev server only; sends API calls to `npm run dev:api`. |
| `tsconfig.json` | `extends` | `astro/tsconfigs/strict` | |
| `tsconfig.json` | `include` | `.astro/types.d.ts`, `**/*` | |
| `tsconfig.json` | `exclude` | `dist`, `lambda/dist`, `infra`, `node_modules` | |
| `package.json` | `engines.node` | `>=24` | Matches the Lambda runtime and CI. |

There is no separate Vitest config file; `npm test` runs `vitest run` with defaults.
