# Dependencies

cakesite has 5 runtime and 10 development npm dependencies, two Terraform providers, four GitHub Actions and a few external services. This page lists each one with its version and where the code uses it; versions are from `npm ls --depth=0`, `package.json` and the Terraform lock files.

## npm runtime dependencies

| Package | Range in `package.json` | Installed | Used for | Where |
| --- | --- | --- | --- | --- |
| `astro` | `^7.4.4` | 7.4.4 | Static site framework, content collections, image pipeline, `astro check` | `astro.config.mjs`, `src/content.config.ts` (`astro:content`, `astro/loaders`, `astro/zod`), `src/pages/**`, `src/components/ProductCard.astro` (`astro:assets`) |
| `sharp` | `^0.35.5` | 0.35.5 | Image resizing behind Astro's `<Image>` component | Not imported directly. Astro lists it as an optional dependency and its default image service is `astro/assets/services/sharp`. |
| `stripe` | `^23.1.0` | 23.1.0 | Stripe API client and types | `lambda/stripe-client.ts` (client), type imports in `lambda/session.ts`, `lambda/order-record.ts`, `lambda/order-summary.ts`, `lambda/webhook.ts`, `lambda/webhook-handler.ts`, tests |
| `@fontsource-variable/fraunces` | `^5.3.0` | 5.3.0 | Self-hosted Fraunces variable font (headings) | `src/layouts/Base.astro` imports `full.css` and `full-italic.css` |
| `@fontsource-variable/dm-sans` | `^5.3.0` | 5.3.0 | Self-hosted DM Sans variable font (body text) | `src/layouts/Base.astro` imports `index.css` |

`stripe` is the only npm package that ends up inside the Lambda bundles. `scripts/build-lambda.mjs` bundles it with esbuild and adds a `createRequire` banner because the bundled CommonJS code calls `require()` for Node built-ins. The font packages are bundled into the site's CSS, so the site makes no requests to a font CDN.

## npm development dependencies

| Package | Range | Installed | Used for | Where |
| --- | --- | --- | --- | --- |
| `@astrojs/check` | `^0.9.12` | 0.9.12 | Type checking `.astro` and `.ts` files | `npm run check` (`astro check`), CI check job |
| `typescript` | `^6.0.3` | 6.0.3 | Compiler used by `astro check` | `tsconfig.json` extends `astro/tsconfigs/strict` |
| `esbuild` | `^0.28.2` | 0.28.2 | Bundling both Lambdas (ESM, `node24`) | `scripts/build-lambda.mjs` |
| `vitest` | `^5.0.5` | 5.0.5 | Unit tests | `npm test`, every file in `tests/` |
| `@types/aws-lambda` | `^8.10.164` | 8.10.164 | `APIGatewayProxyEventV2` and result types | `lambda/api.ts`, `lambda/checkout.ts`, `lambda/order-api.ts`, `lambda/http.ts`, `lambda/webhook-handler.ts`, `tests/webhook-handler.test.ts` |
| `@types/node` | `^24.19.2` | 24.19.2 | Node 24 types (`Buffer`, `node:fs`, `process.env`) | Lambda code and scripts |
| `@aws-sdk/client-dynamodb` | `^3.1161.0` | 3.1161.0 | `DynamoDBClient`, `ConditionalCheckFailedException` | `lambda/dynamo-store.ts` |
| `@aws-sdk/lib-dynamodb` | `^3.1161.0` | 3.1161.0 | Document client and `Get`/`Put`/`UpdateCommand` | `lambda/dynamo-store.ts` |
| `@aws-sdk/client-sns` | `^3.1161.0` | 3.1161.0 | `PublishCommand` for alerts | `lambda/sns-alerts.ts` |
| `@aws-sdk/client-ssm` | `^3.1161.0` | 3.1161.0 | `GetParameterCommand` for Stripe secrets | `lambda/stripe-key.ts` (dynamic `import()`) |

The `@aws-sdk/*` packages are dev dependencies because the `nodejs24.x` Lambda runtime already ships the AWS SDK v3. esbuild marks them `external: ['@aws-sdk/*']`, so the bundles import whatever version the runtime provides, which may differ from the version installed locally for type checking and tests. `lambda/stripe-key.ts` and `lambda/webhook-handler.ts` load them with dynamic `import()`, so the local dev server only needs them when it actually reads SSM or uses DynamoDB and SNS.

Zod is not a direct dependency; the menu schema uses the copy Astro re-exports as `astro/zod` (zod 4.6.7 installed under Astro).

## Package counts

| Measure | Count | Source |
| --- | --- | --- |
| Direct dependencies | 15 (5 runtime, 10 dev) | `package.json` |
| Installed packages | 320 | `npm ls --all --parseable`, excluding the root |
| Entries in `package-lock.json` | 414 (122 dev, 102 optional) | `lockfileVersion` 3; includes platform-specific optional packages, such as other `sharp` binaries, that are not installed on a given machine |

`package.json` sets `engines.node` to `>=24`, and CI uses Node 24. The project is `"type": "module"` and `"private": true`.

## Terraform

| Item | Requirement | Locked or pinned | Where |
| --- | --- | --- | --- |
| Terraform CLI | `>= 1.10.0` (both stacks) | CI pins `1.17.1` (`TF_VERSION`) | `infra/versions.tf`, `infra/bootstrap/main.tf`, `.github/workflows/ci.yml` |
| `hashicorp/aws` provider | `~> 6.0` | 6.71.0 | `infra/.terraform.lock.hcl`, `infra/bootstrap/.terraform.lock.hcl` |
| `hashicorp/archive` provider | `~> 2.7` | 2.8.1 | `infra/.terraform.lock.hcl` (main stack only; zips the Lambda bundles) |

The 1.10 minimum matters because both backends use `use_lockfile = true`, S3-native state locking. The main stack configures a second `aws` provider aliased `us_east_1` for the CloudFront certificate. See [Infrastructure](../systems/infrastructure.md).

## GitHub Actions

| Action | Tag | Used in jobs |
| --- | --- | --- |
| `actions/checkout` | `v7` | check, plan, deploy |
| `actions/setup-node` | `v7` (with `cache: npm`) | check, plan, deploy |
| `hashicorp/setup-terraform` | `v4` | check, plan, deploy (`terraform_wrapper: false` in plan and deploy) |
| `aws-actions/configure-aws-credentials` | `v6` | plan, deploy |

All four are pinned by major-version tag, not by commit SHA, in `.github/workflows/ci.yml`. The runner is `ubuntu-latest`. The deploy job also uses the AWS CLI and `curl` preinstalled on the runner (`scripts/deploy.sh` and the smoke test).

## External services

| Service | Used for | Where configured or called |
| --- | --- | --- |
| Stripe API | Checkout Sessions (create, retrieve, list line items), PaymentIntent updates, webhook signature checks | `lambda/stripe-client.ts`, `lambda/checkout.ts`, `lambda/webhook-handler.ts`, `lambda/webhook.ts` |
| Stripe Checkout | Hosted payment page on `checkout.stripe.com` | `lambda/session.ts`, `src/scripts/basket-page.ts` |
| AWS S3 | Site bucket, Terraform state bucket | `infra/site.tf`, `infra/bootstrap/state.tf` |
| AWS CloudFront and CloudFront Functions | CDN, `/api/*` routing, index rewrite | `infra/site.tf`, `infra/functions/index-rewrite.js` |
| AWS Certificate Manager | TLS certificate in us-east-1 | `infra/dns.tf` |
| AWS Route 53 | DNS records in the existing `graye.co.uk` zone | `infra/dns.tf` |
| AWS API Gateway (HTTP API) | Routes to both Lambdas | `infra/api.tf`, `infra/orders.tf` |
| AWS Lambda | `cakesite-checkout`, `cakesite-webhook` | `infra/api.tf`, `infra/orders.tf` |
| AWS DynamoDB | `cakesite-orders` table | `infra/orders.tf`, `lambda/dynamo-store.ts` |
| AWS SNS | `cakesite-alerts` email topic | `infra/orders.tf`, `lambda/sns-alerts.ts` |
| AWS CloudWatch | Log groups and the `cakesite-api-errors` alarm | `infra/api.tf`, `infra/orders.tf` |
| AWS SSM Parameter Store | Stripe secret key and webhook secret | `lambda/stripe-key.ts` |
| AWS IAM and STS | Lambda roles, workload boundary, deploy and plan roles | `infra/api.tf`, `infra/orders.tf`, `infra/bootstrap/` |
| GitHub Actions OIDC | Short-lived AWS credentials for CI (`token.actions.githubusercontent.com`) | `infra/bootstrap/github.tf` reads the existing provider with a data source |

### Stripe API version

The code creates the client with `new Stripe(key)` and no `apiVersion`, so requests use the version the SDK is built for. In the installed `stripe` 23.1.0 that is `2026-10-28.endive` (`ApiVersion` in `node_modules/stripe/esm/apiVersion.js`). Upgrading the `stripe` package can therefore change the API version the Lambdas call.

## Update policy

`.github/dependabot.yml` checks three ecosystems weekly:

| Ecosystem | Directories | Grouping |
| --- | --- | --- |
| `npm` | `/` | Minor and patch updates grouped as `minor-and-patch`; major updates open separately |
| `github-actions` | `/` | None |
| `terraform` | `/infra`, `/infra/bootstrap` | None |

Dependabot pull requests run the check job but skip the Terraform plan, because the `plan` job excludes `dependabot[bot]` (it can't get AWS credentials). See [Tooling](../how-to-contribute/tooling.md) and [Deployment](../deployment.md).
