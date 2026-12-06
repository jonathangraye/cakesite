# Pitfalls

Things in cakesite that are easy to get wrong, each with where it lives and how to stay clear of it. Most were found the hard way during the first day of development, and the commit that fixed them is cited where there is one.

## API and CloudFront

### CloudFront turns 403 and 404 into the site's 404 page

- **Where:** `custom_error_response` blocks in `infra/site.tf`; the comment in `lambda/http.ts`.
- **What happens:** any 403 or 404 from either origin, including API Gateway, is replaced by `/404.html` with a 404 status and cached for 60 seconds. A JSON error body from the API would never reach the browser. The rule exists because S3 returns 403, not 404, for missing keys in a non-listable bucket.
- **Avoid it:** never return 403 or 404 from a Lambda. Unknown routes return 400 (`lambda/api.ts`) and "order not found" returns 422 (`lambda/order-api.ts`). The CI smoke test checks that `/api/order?session_id=x` and an unsigned webhook POST both return 400, which would catch a regression.

### API responses must not be cached

- **Where:** the `/api/*` behaviour in `infra/site.tf` uses `Managed-CachingDisabled`, and `json()` in `lambda/http.ts` sets `Cache-Control: no-store`.
- **Avoid it:** keep both. Order summaries are per customer.

## Stripe

### A trailing newline in the Stripe key

- **Where:** `loadStripeKey()` and `loadWebhookSecret()` in `lambda/stripe-key.ts`.
- **What happens:** 3f2aa62 explains that "a trailing newline breaks the auth header and Stripe reports it as a connection error". It is easy to pick one up when pasting or reading from a file.
- **Avoid it:** the loader trims both values now. Keep the `.trim()` if you change how keys are read, and store keys with the prompt in `README.md`, which also refuses empty input (b3a8e8d).

### Expanding `line_items` only returns 10 lines

- **Where:** `retrieveSessionWithItems()` in `lambda/stripe-client.ts`.
- **What happens:** `checkout.sessions.retrieve(id, { expand: ['line_items'] })` returns only the first 10 line items. An order with more lines would be stored and summarised incompletely. This was the original approach in ddb0788 and was replaced 17 minutes later in bf00bf6.
- **Avoid it:** always use `retrieveSessionWithItems()`, which calls `listLineItems` with `limit: 100`. `validateOrder()` allows at most 30 lines (`MAX_LINES` in `src/lib/order-rules.ts`), so 100 is enough. Keep that true if you raise the line limit.

### Async payment events can arrive before the order exists

- **Where:** `processEvent()` in `lambda/webhook.ts`, `updateStatus()` in `lambda/dynamo-store.ts`.
- **What happens:** `updateStatus()` throws if the order has not been stored, so an `async_payment_succeeded` or `async_payment_failed` event that beats `checkout.session.completed` gets a 500. Stripe retries and the event succeeds later, but the 500 also trips the `cakesite-api-errors` alarm.
- **Avoid it:** this is intended. Do not "fix" it by creating a partial order from the async event. If the alarm fires, check for `webhook_failed` lines with an async event type before assuming an outage.

### Duplicate alert emails

- **Where:** `processEvent()` and `flagAndAlert()` in `lambda/webhook.ts`.
- **What happens:** two paths can send the same alert twice. If `markProcessed()` fails after the mismatch alert was sent, the next delivery resumes and sends it again. The failed-payment alert has no guard at all, so each redelivery of `async_payment_failed` sends another email.
- **Avoid it:** treat a second identical email as a duplicate, not a new problem. A fix would record that the alert was sent (as `processedAt` does for the completed event); see [Cleanup opportunities](../cleanup-opportunities.md).

### Live mode needs two changes, and one of them is not in git

- **Where:** `lambda/stripe-key.ts`, `stripe_mode` in `infra/variables.tf`, `.gitignore`.
- **What happens:** a live key is refused unless `STRIPE_MODE=live`, and `STRIPE_MODE` comes from the `stripe_mode` Terraform variable. The going-live checklist in `README.md` says to set `stripe_mode = "live"` in `infra/terraform.tfvars`, but that file is git-ignored, so CI never sees it. The next push to `main` would apply `stripe_mode = "test"` again, and the Lambdas would refuse the live key.
- **Avoid it:** for CI deploys, set the mode somewhere CI reads it, such as changing the default in `infra/variables.tf` or passing `TF_VAR_stripe_mode` in `.github/workflows/ci.yml`. The repository does not yet say which is intended. You also need a live-mode webhook endpoint and its `whsec_` secret, because the webhook ignores events whose `livemode` does not match.

## Storefront

### Astro drops the space before a link

- **Where:** `src/layouts/Base.astro` (announcement bar) and `src/pages/index.astro`.
- **What happens:** Astro's HTML compression can remove the whitespace between a text expression at the end of a line and an element on the next line, so the announcement bar would read "...Tuesday to Saturday.Check your postcode" with no space.
- **Avoid it:** end the line with `{' '}`, as those two files do.

### `[hidden]` losing to `display` rules

- **Where:** `src/styles/global.css`, line 29.
- **What happens:** the browser's default `[hidden] { display: none }` is weaker than any class that sets `display`, so an element with both stays visible. 7e71757 "makes [hidden] always win over display rules".
- **Avoid it:** keep `[hidden] { display: none !important; }` and show and hide elements with the `hidden` attribute, as the scripts in `src/scripts/` do.

### `dev:api` serves a stale catalog

- **Where:** the `dev:api` script in `package.json`, `getCatalog()` in `lambda/checkout.ts`.
- **What happens:** `dev:api` runs `astro build` and bundles the Lambda once, then starts the server. The catalog is read once and cached. After a menu edit, `npm run dev` shows the new price but the local API still charges the old one.
- **Avoid it:** restart `npm run dev:api` after changing menu items or delivery rules (`README.md` says the same). Restart it after changing `.env` too.

### UK dates and daylight saving

- **Where:** `ukToday()` and the day-number helpers in `src/lib/order-rules.ts`.
- **What happens:** the Lambda runs in UTC and a customer's browser may be anywhere. Using `new Date()` directly, or adding 24 hours to a local time, gives the wrong "today" near midnight and off-by-one errors around clock changes.
- **Avoid it:** get today with `ukToday()` (Europe/London), do arithmetic on whole day numbers, and pass dates around as `YYYY-MM-DD` strings. Pass a fixed `now` in tests. See [Delivery rules](../primitives/delivery-rules.md).

## Data

### `deliveryDate` defaults to `'unknown'`

- **Where:** `buildOrderRecord()` in `lambda/order-record.ts`.
- **What happens:** `deliveryDate` is the hash key of the `byDeliveryDate` index, and DynamoDB rejects an empty string for an index key. If the session somehow has no `delivery_date` metadata, the order is stored with `'unknown'`.
- **Avoid it:** do not remove the fallback. When listing orders by day, also check `deliveryDate = unknown` now and then.

### The orders table is hard to delete on purpose

- **Where:** `aws_dynamodb_table.orders` in `infra/orders.tf`; the deploy policy in `infra/bootstrap/github.tf`.
- **What happens:** the table has `prevent_destroy`, `deletion_protection_enabled` and point-in-time recovery, and the deploy role has no `dynamodb:DeleteTable`. Any change that would replace the table (renaming it, changing its key schema) fails the plan.
- **Avoid it:** add attributes freely (DynamoDB is schemaless outside keys), but plan key changes as a migration. Adding a new index is possible in place; changing `hash_key` is not.

## Infrastructure

### Pinned CloudFront and certificate IDs

- **Where:** `cloudfront_distribution_id`, `cloudfront_oac_id` and `certificate_arn` in `infra/bootstrap/variables.tf`.
- **What happens:** the account hosts other sites, so bf00bf6 limited the deploy role to these exact resources. If a change replaces one (changing `domain_name` forces a new certificate, for example), the CI deploy fails partway.
- **Avoid it:** look for `must be replaced` on these resources in the PR plan. As the comment in `infra/bootstrap/variables.tf` says, apply bootstrap from the Mac with the new ID first. More detail is on [Infrastructure](../systems/infrastructure.md).

### The ACM certificate must be in us-east-1

- **Where:** `aws_acm_certificate.site` in `infra/dns.tf` uses the `aws.us_east_1` provider alias from `infra/versions.tf`.
- **What happens:** CloudFront only accepts certificates from us-east-1. Everything else is in eu-west-2.
- **Avoid it:** keep the provider alias on the certificate and its validation resource.

### Bootstrap changes are not applied by CI

- **Where:** `infra/bootstrap/`.
- **What happens:** the deploy role cannot change IAM policies or its own trust, so CI only runs `fmt -check` and `validate` on bootstrap. A merged change to `infra/bootstrap/github.tf` or `infra/bootstrap/boundary.tf` does nothing until someone applies it, and a main-stack change that needs the new permission fails until then. 95b2247 was this kind of fix: the deploy role could not tag the roles it created.
- **Avoid it:** run `AWS_PROFILE=default terraform -chdir=infra/bootstrap apply` from the Mac before pushing main-stack changes that depend on it.

### Every new role needs the boundary

- **Where:** `local.workload_boundary_arn` in `infra/api.tf`; `infra/bootstrap/boundary.tf`.
- **What happens:** the deploy role can only create roles with `permissions_boundary` set to `cakesite-workload-boundary`, and the boundary only allows logs, `/cakesite/*` parameters, `cakesite-*` tables and `cakesite-*` topics from `cakesite-*` functions. A role without it fails to create, and a new permission outside the boundary is silently ineffective.
- **Avoid it:** set the boundary on every role, name resources `cakesite-*`, and extend the boundary (through bootstrap) when the app needs a new kind of access.

### `alert_email` is sensitive because Actions logs are public

- **Where:** `alert_email` in `infra/variables.tf`; `TF_VAR_alert_email` in `.github/workflows/ci.yml`.
- **What happens:** the plan job writes the full plan to the public run summary. The variable is `sensitive = true` and the value comes from the `ALERT_EMAIL` secret, so it shows as `(sensitive value)`. Its description still says "repo variable", which is out of date.
- **Avoid it:** keep it a secret, not a repository variable, and mark any new personal value `sensitive`.

### SNS email stays `PendingConfirmation`

- **Where:** `aws_sns_topic_subscription.alert_email` in `infra/orders.tf`.
- **What happens:** AWS emails a confirmation link when the subscription is created. Until it is clicked, no alerts are delivered, and nothing in Terraform or CI reports this. Changing the address creates a new subscription that also needs confirming.
- **Avoid it:** after setting or changing `ALERT_EMAIL`, look for the AWS email and click the link, then check the subscription status in the SNS console.

### The plan role cannot take the state lock

- **Where:** the plan step in `.github/workflows/ci.yml`.
- **What happens:** the plan role is read-only, so it cannot write the S3 lock file. The workflow runs `terraform plan -lock=false`, with a comment saying why. A plan that runs during a deploy may show a state that is about to change.
- **Avoid it:** do not remove `-lock=false` without giving the plan role write access to the lock key. Re-run the plan if a deploy was in progress.

### Dependabot and fork PRs get no plan

- **Where:** the `if:` condition on the `plan` job in `.github/workflows/ci.yml`.
- **What happens:** "Fork and Dependabot PRs can't get AWS credentials", so the plan job is skipped for them. They still get type check, tests, build and Terraform validation. A Terraform provider bump from Dependabot is therefore merged without a plan, and the first real plan is the deploy's apply.
- **Avoid it:** for provider updates, run `terraform -chdir=infra plan` locally before merging.

## Related pages

- [Design decisions](design-decisions.md) for why things are built this way.
- [Debugging](../how-to-contribute/debugging.md) for symptoms and fixes.
- [How to monitor](../how-to-monitor.md) for logs and alerts.
