# Debugging

A runbook for the problems cakesite is most likely to hit, built from the error strings in the code. Find the symptom or the log line in the tables, then check the fix. For alarms and alert emails, see [How to monitor](../how-to-monitor.md).

## Where to look

| Source | What it shows | How to read it |
| --- | --- | --- |
| CloudWatch log group `/aws/lambda/cakesite-checkout` | API Lambda: `checkout_failed`, `order_summary_failed` | `aws logs tail /aws/lambda/cakesite-checkout --since 1h --profile default --region eu-west-2` |
| CloudWatch log group `/aws/lambda/cakesite-webhook` | Webhook Lambda: `webhook_ok`, `webhook_bad_signature`, `webhook_wrong_mode`, `webhook_failed` | `aws logs tail /aws/lambda/cakesite-webhook --since 1h --profile default --region eu-west-2` (add `--follow` to stream) |
| Stripe dashboard, Developers, Webhooks, the endpoint's event deliveries | Each delivery's HTTP status and response body, and retries | Browser |
| GitHub Actions run logs | Check, plan, deploy and smoke test output | `gh run view --log-failed`, or the Actions tab |
| The `npm run dev:api` terminal | Both Lambda handlers' logs locally, plus `[dev] order stored` and `[dev] alert:` lines from `lambda/dev-adapters.ts` | Terminal |
| Browser devtools, Network tab | The `/api/checkout` and `/api/order` responses and their `errors` arrays | Browser |

Both log groups keep 14 days of logs (`retention_in_days = 14` in `infra/api.tf` and `infra/orders.tf`). Logs deliberately contain event names, ids and an `errorSummary()` (error type, code and message from `lambda/http.ts`), never request bodies or customer details. To see what a customer ordered, use the Stripe dashboard or the `cakesite-orders` table.

## Checkout and the basket page

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Basket page shows "We couldn't load the menu. Please refresh the page." | `fetch('/catalog.json')` in `src/scripts/basket-page.ts` failed or returned a non-200 status | Open `/catalog.json` directly. If it is missing, the build or upload didn't run; check the last deploy. Locally, make sure `npm run dev` is running. |
| Basket shows "We couldn't reach the payment service. Check your connection and try again." | The `fetch('/api/checkout')` call threw, which means a network failure rather than an error response | Check the connection and that the site is reachable. Locally, check `npm run dev` is still running. |
| Basket shows "Something went wrong. Please try again." | `/api/checkout` returned an error without an `errors` array, so not from the Lambda. Locally this usually means `npm run dev:api` isn't running and the Vite proxy in `astro.config.mjs` can't reach port 8787. | Start `npm run dev:api`. In AWS, check the response in devtools and the API Gateway route. |
| Basket shows "We couldn't start payment. Please try again in a moment." and the log has `checkout_failed: <error>` | Creating the Stripe session failed. The text after `checkout_failed:` names the reason, including Stripe key problems (see below). | Fix the reason in the log line. |
| Basket shows "We couldn't start payment. Please try again later." and the log has `checkout_failed: SITE_URL is not set` | The API Lambda has no `SITE_URL`. Terraform sets it in `infra/api.tf`; `scripts/dev-api.mjs` defaults it to `http://localhost:4321`. | Redeploy so Terraform restores the environment variable. Don't set it by hand in the console. |
| Basket shows a validation message the browser didn't (for example "is no longer available") after clicking pay | The Lambda priced the order from a different catalog than the page. Locally, `npm run dev:api` serves the catalog bundled when it started. | Restart `npm run dev:api` after any menu change. In AWS, wait for the deploy to finish. |
| Stripe Checkout shows an old price locally | Same stale catalog: `npm run dev` reads the menu live, but `dev:api` uses `lambda/dist/api/catalog.json` | Restart `npm run dev:api`. |
| Basket shows "Something went wrong. Please try again." even though `/api/checkout` returned 200 | `stripeCheckoutUrl()` in `src/scripts/basket-page.ts` only follows `https://checkout.stripe.com/...` URLs and rejected the `url` in the response | Check the `url` in the response in devtools. |
| Success page can't show the order: "We couldn't find that order." | `GET /api/order` returned 422: the session id doesn't exist, isn't complete, or is more than 30 days old (`lambda/order-summary.ts`) | Expected for old or abandoned sessions. |
| Success page: "We couldn't load your order details." and `order_summary_failed:` in the checkout log | Retrieving the session from Stripe failed | Read the error summary in the log. It is often a key problem. |
| An `/api/...` request returns the site's HTML 404 page instead of JSON | CloudFront replaces 403 and 404 responses from any origin with `/404.html` (`infra/site.tf`). API Gateway returns 404 for a route it doesn't have. | Add the route in `infra/api.tf` or `infra/orders.tf`. Lambda code must never return 403 or 404 (`lambda/http.ts`); use 400 or 422. |

## Stripe keys and secrets

These come from `lambda/stripe-key.ts`. In the API Lambda they appear after `checkout_failed:` or `order_summary_failed:`. In the webhook Lambda, the key and secret are loaded while verifying the signature, so a key or secret problem is logged as `webhook_bad_signature` with a 400. If every webhook fails that way, check the secret first.

| Error | Cause | Fix |
| --- | --- | --- |
| `The Stripe key is not a test key (STRIPE_MODE=test)` | A live key (`sk_live_`/`rk_live_`) is stored while `stripe_mode` is `test`, or a typo | Store a test key, or set `stripe_mode = "live"` deliberately. See [Security](../security.md). |
| `The Stripe key is not a live key (STRIPE_MODE=live)` | A test key with `STRIPE_MODE=live` | Store the live key in SSM. |
| `STRIPE_MODE must be "test" or "live", got "..."` | Bad `STRIPE_MODE` in `.env` | Fix `.env`. Terraform's `stripe_mode` validation prevents this in AWS. |
| `Set STRIPE_SECRET_KEY (local) or STRIPE_SECRET_PARAM (AWS)` | No key configured. Locally, `.env` is missing or empty; `dev:api` loads it with `--env-file-if-exists=.env`, so a missing file is silent. | Copy `.env.example` to `.env` and add a test key. |
| `Set STRIPE_WEBHOOK_SECRET (local) or STRIPE_WEBHOOK_SECRET_PARAM (AWS)` | No webhook secret locally | Run `stripe listen`, copy the `whsec_` value into `.env`, restart `dev:api`. |
| `SSM parameter /cakesite/stripe_secret_key is empty` (or `/cakesite/stripe_webhook_secret`) | The parameter exists with no value | Store it again with the command in `README.md`. |
| `ParameterNotFound` in the error summary | The SSM parameter was never created | Create it as a SecureString. See [Getting started](../overview/getting-started.md). |
| `The Stripe webhook secret should start with whsec_` | A Stripe API key was stored as the webhook secret | Store the endpoint's signing secret from the Stripe dashboard. |
| Stripe "connection error" with a valid-looking key | A trailing newline in the key. `lambda/stripe-key.ts` now trims keys, so this should not recur. | Re-store the key without the newline if it does. |

After changing an SSM parameter, warm Lambdas keep the old value cached (`??=` in `lambda/stripe-client.ts`). Redeploy, or wait for new instances.

## Webhooks and orders

| Log line or symptom | Cause | Fix |
| --- | --- | --- |
| `webhook_bad_signature`, Stripe shows 400 | Wrong signing secret (each Stripe endpoint and each `stripe listen` session has its own), a key or secret load error as above, or a request not from Stripe | Compare the SSM secret with the endpoint's secret. Locally, copy the secret from the current `stripe listen` output. |
| Stripe shows 400 "Missing Stripe signature." | No `stripe-signature` header. The smoke test sends this on purpose. | None for the smoke test. |
| `webhook_wrong_mode evt_...`, Stripe shows 200 with `"ignored":"wrong mode"` | A live event reached a test deployment, or the reverse (`lambda/webhook-handler.ts`) | Point the endpoint at the right deployment, or set `stripe_mode`. |
| `webhook_failed <type> <id> <error>`, Stripe shows 500 | Processing failed and Stripe will retry. The `cakesite-api-errors` alarm also fires on the 5xx. | Read the error summary. Retries are safe because every step is idempotent ([Order recording](../features/order-recording.md)). Fix the cause; Stripe retries for up to 3 days, or resend the event from the dashboard. |
| `webhook_failed ... Error ORDERS_TABLE and ALERT_TOPIC_ARN must be set in Lambda` | The webhook Lambda lost its environment variables | Redeploy; Terraform sets them in `infra/orders.tf`. |
| `webhook_failed` with `ConditionalCheckFailedException` on an async payment event | A status update arrived for an order not stored yet (`lambda/dynamo-store.ts`) | Usually resolves on retry once `checkout.session.completed` has been processed. |
| `webhook_ok ... duplicate` | Stripe delivered an event twice | Nothing to do. |
| Locally, no webhook logs at all | `stripe listen` isn't running or forwards to the wrong URL | Use `stripe listen --forward-to localhost:8787/api/stripe/webhook`. |

## Alerts

| Symptom | Cause | Fix |
| --- | --- | --- |
| No alert emails arrive | The SNS email subscription is pending confirmation. AWS sends a confirmation email when it's created, and alerts only arrive after you click the link (`infra/orders.tf`). | Find the "AWS Notification - Subscription Confirmation" email and confirm, or check the subscription in the SNS console. |
| No subscription exists at all | `alert_email` was empty, which creates no subscription. CI fills it from the `ALERT_EMAIL` Actions secret. | Set the `ALERT_EMAIL` repository secret and redeploy. |

## Build and CI

| Symptom | Cause | Fix |
| --- | --- | --- |
| `npm run build` fails naming a file in `src/content/menu/` and a field | The menu file breaks `src/content.config.ts`: a missing or 3-decimal price, an unknown field (the schema is strict), a misspelt allergen, an animal-derived allergen, a duplicate variant id, a bad slug, a missing image | Fix the field the message names. The comments in `src/content/menu/_template.md` explain each one. See [Menu management](../features/menu-management.md). |
| `dist/catalog.json is missing. Run "astro build" first.` | `scripts/build-lambda.mjs` ran without a site build | Run `npm run build`, which does both. |
| CI fails at "Terraform format" | Unformatted `.tf` files | Run `terraform fmt -recursive infra` and commit. |
| CI fails at "Type check" | `astro check` found a type error | Run `npm run check` locally. |
| Smoke test fails with `/api/order 404` or similar | The API route doesn't reach the Lambda, so CloudFront served its 404 page | Check the `/api/*` behaviour in `infra/site.tf` and the routes in `infra/api.tf`. |
| `node` fails on the Mac with a wrong CPU type error | Another Node binary is first on `PATH` | Put `/opt/homebrew/bin` first (`README.md` names `/opt/homebrew/bin/node`). |

## Deploy and Terraform

| Symptom | Cause | Fix |
| --- | --- | --- |
| Deploy fails with `AccessDenied` on a CloudFront distribution, origin access control or ACM certificate | The deploy role may only change the IDs pinned in `infra/bootstrap/variables.tf` (`cloudfront_distribution_id`, `cloudfront_oac_id`, `certificate_arn`), because the account hosts other sites. A change that replaces one of them gets a new ID the role can't touch. | Find the new ID with `terraform -chdir=infra state show`, update the bootstrap variable, and apply bootstrap from the Mac: `AWS_PROFILE=default terraform -chdir=infra/bootstrap apply`. Then rerun the deploy. |
| Deploy fails with `AccessDenied` on `iam:CreateRole` or `iam:PutRolePolicy` | The deploy role only allows these when the role carries the `cakesite-workload-boundary` boundary (`infra/bootstrap/github.tf`) | Set `permissions_boundary = local.workload_boundary_arn` on the new role. See [Security](../security.md). |
| `Error acquiring the state lock` | Another apply holds the S3 lock file (`use_lockfile = true` in `infra/backend.tf`), for example a CI deploy while you run `npm run deploy` on the Mac | Wait for the other run. If a run was killed and left the lock behind, run `terraform -chdir=infra force-unlock <LOCK_ID>` with the id from the error. |
| Plan job fails with credentials errors on a pull request | The PR is from a fork or Dependabot, which the plan job skips, or `AWS_PLAN_ROLE_ARN` is unset | Check the repository variables. |
| Site doesn't change after a green deploy | Browser cache, or the CloudFront invalidation in `scripts/deploy.sh` is still running | Hard refresh. HTML is uploaded with `max-age=0,must-revalidate`, so it shouldn't stay stale for long. |

To roll back, revert the commit and push. See [Development workflow](development-workflow.md).
