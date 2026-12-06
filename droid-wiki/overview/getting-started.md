# Getting started

This page covers what you need installed, how to run the site and the checkout API on your machine, and how changes reach the live site.

## Prerequisites

| Tool | Version | Needed for |
| --- | --- | --- |
| Node.js | 24 or later (`engines` in `package.json`) | Everything |
| npm | Comes with Node | Installing dependencies, running scripts |
| Stripe test key | `sk_test_` or restricted `rk_test_` | Testing checkout locally (optional) |
| Stripe CLI | Any recent version | Testing webhooks locally (optional) |
| Terraform | 1.10 or later (CI pins 1.17.1 in `.github/workflows/ci.yml`) | Deploying from your machine (optional) |
| AWS CLI | v2 | Deploying from your machine, storing Stripe secrets (optional) |

You don't need AWS or Stripe access to work on the storefront. The site builds and runs without either.

## Install and run the site

```sh
npm install
npm run dev      # site on http://localhost:4321 with live reload
```

Other everyday commands, all defined in `package.json`:

| Command | What it does |
| --- | --- |
| `npm test` | Runs the Vitest unit tests in `tests/` |
| `npm run check` | Type-checks `.astro` and TypeScript files with `astro check` |
| `npm run build` | Builds the site into `dist/`, then bundles both Lambdas into `lambda/dist/` |
| `npm run preview` | Serves the built `dist/` folder, the same files production serves |

`npm run build` also validates every menu file. If a file in `src/content/menu/` breaks a rule in `src/content.config.ts`, the build stops and names the file and field. See [Menu management](../features/menu-management.md).

## Test checkout locally

The dev server can't take payments on its own because checkout runs in a Lambda. `npm run dev:api` runs both Lambda handlers as a small local server.

1. Copy `.env.example` to `.env` and set `STRIPE_SECRET_KEY` to a Stripe **test** key. Leave `STRIPE_MODE=test`.
2. In a second terminal, run:

   ```sh
   npm run dev:api  # local API on http://localhost:8787
   ```

   This builds the site and the Lambda bundles, then starts `scripts/dev-api.mjs`. The dev site forwards `/api` requests to port 8787 (the proxy is set in `astro.config.mjs`).
3. Add items to the basket at `http://localhost:4321`, use a postcode in a zone from `src/data/delivery.json` (for example `XX1 1AA`), and pay with Stripe's test card `4242 4242 4242 4242`, any future expiry and any CVC.

`dev:api` uses the catalog it built when it started, so restart it after changing menu items or prices.

## Test webhooks locally

1. Run `stripe listen --forward-to localhost:8787/api/stripe/webhook`.
2. Put the `whsec_` secret it prints into `.env` as `STRIPE_WEBHOOK_SECRET`.
3. Restart `npm run dev:api`.

Locally the webhook keeps orders in memory and prints alerts to the terminal (`lambda/dev-adapters.ts`), so nothing touches AWS. See [Webhook Lambda](../systems/webhook-lambda.md).

## Deploy

Every push to `main` deploys automatically through GitHub Actions. The workflow type-checks, tests and builds first, and deploys only if all of those pass. See [Deployment](../deployment.md).

To deploy from your own machine instead:

```sh
export AWS_PROFILE=default
terraform -chdir=infra init   # first time only
npm run deploy                # build, terraform apply, upload to S3, invalidate CloudFront
```

`npm run deploy` runs `scripts/deploy.sh`. It asks you to confirm the Terraform plan unless you pass `-- -auto-approve`.

## First-time setup for a new AWS account or Stripe account

These steps are already done for the live site. Repeat them only when setting up from scratch:

1. Apply the bootstrap stack (`infra/bootstrap/`) from your machine. It creates the Terraform state bucket, the GitHub deploy and plan roles, and the permissions boundary. See [Infrastructure](../systems/infrastructure.md).
2. Store the Stripe secret key in SSM as `/cakesite/stripe_secret_key` (SecureString). `README.md` has a command that reads the key without echoing it.
3. Create a Stripe webhook endpoint for `https://cake.graye.co.uk/api/stripe/webhook` with the events `checkout.session.completed`, `checkout.session.async_payment_succeeded` and `checkout.session.async_payment_failed`. Store its signing secret as `/cakesite/stripe_webhook_secret`.
4. Set the GitHub repo variables `AWS_DEPLOY_ROLE_ARN` and `AWS_PLAN_ROLE_ARN`, and the repo secret `ALERT_EMAIL`.
5. Confirm the SNS subscription from the email AWS sends, or no alerts will arrive.

[Configuration](../reference/configuration.md) lists every setting and where it lives.

## Next steps

- [Architecture](architecture.md) for how the parts fit together.
- [Development workflow](../how-to-contribute/development-workflow.md) for the edit, test and push cycle.
- [Debugging](../how-to-contribute/debugging.md) when something doesn't work.
