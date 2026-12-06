# Design decisions

This page lists the main choices behind cakesite: what was picked, what else could have been done, and why. Reasons come from commit messages, `README.md` and code comments where those exist. Where the repository does not say, the reason given is an inference and is worded as one.

## Storefront

### Static Astro site instead of server rendering

- **Chosen:** Astro builds every page to static HTML in `dist/`, which `scripts/deploy.sh` syncs to a private S3 bucket served by CloudFront (`infra/site.tf`). `astro.config.mjs` sets no adapter, so there is no server output.
- **Alternatives:** server-side rendering on Lambda or a container, or a hosted platform.
- **Why:** the menu changes only when someone edits a Markdown file and pushes, so there is nothing to render per request. Static files behind a CDN need no server to patch or scale; [Architecture](../overview/architecture.md) calls this "static first". Only payment and order handling, which need secrets, run as Lambdas. The reasoning is inferred from the structure; no commit states it.

### Stripe Checkout (hosted) instead of a custom payment form

- **Chosen:** `lambda/session.ts` creates a Stripe Checkout Session and the browser redirects to `https://checkout.stripe.com` (`src/scripts/basket-page.ts` refuses any other host, per bf00bf6).
- **Alternatives:** Stripe Elements or Payment Element embedded in the basket page.
- **Why:** card details, address, phone and email are collected on Stripe's page, so the site never handles them. Stripe also sends receipts and seller notifications (`README.md`). This keeps the site's PCI scope small, which is likely the main motivation, though the repository does not say so directly.

### No customer accounts

- **Chosen:** there is no sign-in anywhere. Contact and address details come from Stripe Checkout per order, and the success page identifies the order by the `session_id` in the URL.
- **Alternatives:** accounts with saved addresses and order history.
- **Why (inferred):** accounts would mean storing credentials and personal data, plus password reset and session handling, for a small local bakery where repeat ordering through Stripe works well enough. The order summary is deliberately limited so that a leaked `session_id` reveals little: items, totals, delivery date and postcode district only (`lambda/order-summary.ts`, ddb0788 calls it "PII-free").

### Basket in localStorage

- **Chosen:** `src/scripts/basket.ts` stores lines as `{ id, variant, qty }` under the key `cakesite:basket:v1` and fires a `basket:change` event.
- **Alternatives:** a server-side basket keyed by a cookie.
- **Why (inferred):** a static site has no server session to hang a basket on, and the basket holds only ids and quantities, never prices. `readBasket()` drops any line that fails `isLine()`, so a tampered or outdated basket cannot break the page. The `v1` suffix appears to leave room for a format change without reading old data.

### Self-hosted fonts

- **Chosen:** Fraunces and DM Sans come from `@fontsource-variable/fraunces` and `@fontsource-variable/dm-sans`, imported in `src/layouts/Base.astro` and bundled by the build. The 7e71757 commit message says "(self-hosted)".
- **Alternatives:** Google Fonts or another font CDN.
- **Why (inferred):** no third-party requests from the customer's browser, which helps privacy (and avoids a cookie or consent question) and keeps all assets on the same domain with the same caching.

## Menu and pricing

### Menu as Markdown with a strict Zod schema

- **Chosen:** one Markdown file per item in `src/content/menu/`, validated by `src/content.config.ts`. The schema uses `z.strictObject` (unknown fields fail), `z.enum` over the lists in `src/lib/menu-options.ts`, a two-decimal price check, unique variant ids, and a rule against animal-derived allergens. Files starting with `_` (the template) are excluded by the loader's glob.
- **Alternatives:** a CMS, a database, or a single JSON file.
- **Why:** `README.md` says a missing price, misspelt allergen, unknown field or animal-derived allergen stops the build and "names the file and field", and that editing a menu file in GitHub's web editor and committing is enough to update the site. The 4b1b4da commit describes it as "Menu items as Markdown files checked against a strict schema, with a copyable _template.md". The build doubles as content validation, so a bad edit fails CI before anything deploys.

### Build-time catalog bundled into the Lambda

- **Chosen:** `src/pages/catalog.json.ts` writes `dist/catalog.json`, `scripts/build-lambda.mjs` copies it into `lambda/dist/api/`, and `lambda/checkout.ts` reads it from disk. The checkout request carries only item ids, variant ids and quantities.
- **Alternatives:** trusting prices from the browser, or looking prices up in Stripe Products or a database.
- **Why:** `README.md` says "The Lambda prices every order from the built catalog, never from the browser", and the project layout calls `catalog.json` "prices the Lambda trusts". Bundling it means a deploy updates prices and the Lambda together, with no extra service to call. The cost is that a price change needs a full deploy, which every push to `main` already does.

### One shared `validateOrder()`

- **Chosen:** `src/lib/order-rules.ts` exports `validateOrder()`, used by both `src/scripts/basket-page.ts` and `lambda/checkout.ts`.
- **Alternatives:** separate client and server validation.
- **Why:** 4b1b4da describes delivery as "validated by shared rules in the browser and the Lambda", and `README.md` describes `src/lib/order-rules.ts` as "Order validation shared by the basket page and the Lambda". The browser copy gives instant feedback, and the Lambda copy is the one that counts. Sharing one function means they cannot drift apart.

## Delivery

### Postcode check before payment, address check after

- **Chosen:** the basket page checks the postcode against the zones in `src/data/delivery.json` before checkout. The Checkout page's custom text reminds the customer to "use an address in" that postcode (`lambda/session.ts`), and Stripe only accepts GB addresses. After payment, `checkAddress()` in `lambda/order-record.ts` compares the delivery address with the checked postcode and flags mismatches in Stripe and by email.
- **Alternatives:** collecting the address on the site before redirecting, or only checking after payment.
- **Why:** `README.md` states it plainly: "Stripe Checkout cannot restrict addresses by postcode." The pre-check sets the delivery fee (a fixed shipping rate per zone) and stops most out-of-area orders. The post-check catches the rest. A mismatch is not refused automatically; the alert says to contact the customer and refund if needed.

### Placeholder delivery zones

- **Chosen:** `src/data/delivery.json` ships with two zones named "(placeholder)" covering districts `XX1` to `XX4`.
- **Why:** `README.md` says "The zones are placeholders (`XX1`–`XX4`). Replace them with real districts before launch", and the going-live checklist repeats it. `XX` is not a real UK postcode area, so the placeholders cannot accidentally match a real customer. That last point is likely intentional but not stated.

## Orders and alerts

### DynamoDB keyed by Checkout Session id

- **Chosen:** `cakesite-orders` in `infra/orders.tf`: hash key `orderId` (the Checkout Session id), global secondary index `byDeliveryDate` (hash `deliveryDate`, range `createdAt`, all attributes), `PAY_PER_REQUEST`, point-in-time recovery, `deletion_protection_enabled`, and `prevent_destroy`.
- **Alternatives:** keeping orders only in Stripe (as before ddb0788), or a relational database.
- **Why:** using the session id as the key makes the conditional put in `lambda/dynamo-store.ts` (`attribute_not_exists(orderId)`) an idempotency check for free, since Stripe may deliver `checkout.session.completed` more than once. The index comment says it "Lists the orders to bake for a given day". Pay-per-request fits a low, spiky order volume (inferred). The three protections exist because orders are the one piece of data the system cannot rebuild from the repository. bf00bf6 also removed `DeleteTable` from the deploy role.

### SNS email alerts instead of an admin UI

- **Chosen:** the webhook publishes to `cakesite-alerts` for address mismatches and failed delayed payments, and the CloudWatch alarm publishes API errors to the same topic. Orders are read in the DynamoDB console and the Stripe dashboard (`README.md`).
- **Alternatives:** an admin page with sign-in, or a chat integration.
- **Why (inferred):** an admin UI would need authentication and its own attack surface. Email reaches a phone with no extra code, and the cases needing action are rare. Alert bodies leave out contact details and link to Stripe instead.

### Separate webhook Lambda with its own role

- **Chosen:** ddb0788 split the system into `cakesite-checkout` (public API) and `cakesite-webhook`. The checkout role can read only the Stripe secret key parameter (`infra/api.tf`). The webhook role can also read the webhook secret, read and write orders, and publish alerts (`infra/orders.tf`).
- **Alternatives:** one Lambda handling all three routes.
- **Why (inferred):** the endpoints a customer's browser calls never need to write orders or send email, so a bug there cannot touch the table. The two functions also have different timeouts (10 s and 15 s) and different dependencies; only the API bundle includes `catalog.json`.

## Infrastructure and deployment

### Terraform with a separate bootstrap stack

- **Chosen:** the main stack in `infra/` is applied by CI on every push to `main`. `infra/bootstrap/` holds the state bucket, GitHub OIDC roles and the permissions boundary, and is applied from a Mac only.
- **Alternatives:** one stack, or click-ops for the CI roles.
- **Why:** `README.md` says bootstrap "holds the things the pipeline depends on and can't manage itself". Keeping them apart means the pipeline cannot widen its own permissions. 6387191 moved state from local files to the S3 bucket "so your Mac and GitHub Actions share it" (`README.md`), using S3 lock files rather than a DynamoDB lock table.

### GitHub OIDC with the immutable subject

- **Chosen:** no AWS keys in GitHub. The deploy role trusts pushes to `main` and the plan role trusts pull requests, matched on `repo:jonathangraye@71887682/cakesite@1441907430` (`infra/bootstrap/variables.tf`).
- **Alternatives:** long-lived access keys as secrets, or name-based subjects (`repo:owner/name:...`).
- **Why:** c4c7ea1: "The repo issues subjects as owner@id/repo@id, so a renamed or recreated repo can't inherit AWS access."

### Permissions boundary on every application role

- **Chosen:** `cakesite-workload-boundary` in `infra/bootstrap/boundary.tf`. The deploy role can only create or change roles that carry it, and its secret, order and alert permissions require `lambda:SourceFunctionArn` to match a `cakesite-*` function.
- **Why:** the file's comment says the boundary exists "so a compromised workflow can't mint a role with more access than the app needs", and that the `SourceFunctionArn` condition means "a role assumed from anywhere else (for example a backdoor trust policy) can't read secrets or orders, or send alerts". bf00bf6 added that condition. The deploy role is also pinned to this site's CloudFront distribution, origin access control and certificate because "the account hosts other sites" (bf00bf6).

### Test-mode guard on Stripe keys

- **Chosen:** `loadStripeKey()` in `lambda/stripe-key.ts` refuses a `sk_live_` or `rk_live_` key unless `STRIPE_MODE=live`, and `stripe_mode` defaults to `test` in `infra/variables.tf`. The webhook ignores events whose `livemode` does not match.
- **Why:** the code comment says "so test deploys can't take real payments". Going live takes two deliberate changes: a live key in SSM and `stripe_mode = "live"`.

### Secrets in SSM, created by hand

- **Chosen:** the Stripe key and webhook secret are SSM SecureString parameters that Terraform only knows by name.
- **Why:** the variable descriptions in `infra/variables.tf` say they are "Created outside Terraform so the key never enters state". b3a8e8d made the README's storage command refuse empty input, and 3f2aa62 made the Lambda trim the value.

### arm64 Node 24 Lambdas

- **Chosen:** both functions use `nodejs24.x` on `arm64` with 256 MB (`infra/api.tf`, `infra/orders.tf`). `package.json` requires Node `>=24` and esbuild targets `node24`. The AWS SDK is left out of the bundle and loaded from the runtime.
- **Why (inferred):** arm64 (Graviton) Lambda is cheaper per millisecond than x86, and the bundles have no native modules, so nothing ties them to x86. Matching the local Node version to the runtime avoids differences between `npm run dev:api` and AWS.

### HTTP API (v2) behind the same CloudFront domain

- **Chosen:** an API Gateway HTTP API (`protocol_type = "HTTP"`, payload format 2.0) in `infra/api.tf`, reached through CloudFront's `/api/*` behaviour with caching disabled. There is no CORS configuration.
- **Alternatives:** a REST API (v1), Lambda function URLs, or exposing the API on its own domain.
- **Why (inferred):** HTTP APIs are cheaper and simpler than REST APIs for plain Lambda proxying. Serving the API on `cake.graye.co.uk` means the browser makes same-origin requests, so no CORS headers are needed, and Stripe's webhook URL lives on the site's own domain. One side effect is that CloudFront's error-page rule applies to API responses too; see [Pitfalls](pitfalls.md).

## Related pages

- [Pitfalls](pitfalls.md) for the consequences of several of these choices.
- [Security](../security.md) for the IAM and secrets design in detail.
- [Infrastructure](../systems/infrastructure.md) and [Deployment](../deployment.md) for the resources and pipeline.
- [Lore](../lore.md) for when each decision was made.
