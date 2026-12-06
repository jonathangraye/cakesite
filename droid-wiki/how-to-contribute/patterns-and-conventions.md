# Patterns and conventions

The rules the cakesite code follows, with an example of each. Follow them when you change or add code so the browser, the Lambdas and the tests keep agreeing with each other.

## Business rules live in one place

**Validate orders with `validateOrder()` and nothing else.** `validateOrder()` in `src/lib/order-rules.ts` is the single source of truth for whether an order can be placed. The basket page (`src/scripts/basket-page.ts`) runs it for instant feedback, and the API Lambda (`lambda/checkout.ts`) runs it again before talking to Stripe. If you add a rule (say, a maximum order value), add it to `validateOrder()` so both sides get it.

**Keep delivery settings in data, not code.** Zones, fees, weekdays, lead times and limits live in `src/data/delivery.json`. Code reads them through the `DeliveryRules` type. Copy on the site is generated from the same data, for example `deliveryDaysSentence()` and `deliveryDaysRange()` in `src/lib/order-rules.ts`, so the announcement bar can't disagree with the validation.

**Keep menu options in one list.** Allergens, dietary labels and categories are `as const` arrays with label maps in `src/lib/menu-options.ts`. The schema in `src/content.config.ts` builds its enums from those arrays, and pages read the label maps.

See [Delivery rules](../primitives/delivery-rules.md) and [Catalog](../primitives/catalog.md).

## Money and prices

- **Integer pence everywhere except the menu files.** Menu files use pounds (`price: 28.00`) because they are edited by hand. Everything after that uses pence. `toPence()` in `src/lib/catalog.ts` converts, and `formatGBP()` formats for display.
- **The server never trusts a browser price.** The checkout request only carries item ids, variant ids and quantities. `lambda/checkout.ts` looks up prices in the catalog bundled at build time.
- **Prices have at most two decimal places.** The schema in `src/content.config.ts` rejects `24.505`.

## Dates

- **Use the UK calendar date, not the machine's.** `ukToday()` in `src/lib/order-rules.ts` gets today's date in Europe/London with `Intl.DateTimeFormat`, so the Lambda (which runs in UTC) and a browser abroad agree on what "today" is.
- **Do date arithmetic on day numbers.** Internal helpers turn `YYYY-MM-DD` strings into whole days since the epoch in UTC and back. This avoids daylight-saving bugs from adding 24 hours to a local time.
- **Dates travel as `YYYY-MM-DD` strings.** They're compared as strings (`date < earliest`), which works because the format sorts correctly.
- **Format dates for people with `formatDeliveryDate()`**, which gives "Friday, 6 November 2026".

## Testable code

- **Pass the clock in.** Functions that depend on today take a `now: Date = new Date()` parameter, for example `validateOrder()`, `deliveryWindow()` and `summariseSession()` in `lambda/order-summary.ts`. Tests pass a fixed date.
- **Inject dependencies into the webhook.** `processEvent()` in `lambda/webhook.ts` takes a `WebhookDeps` object (Stripe calls, order store, alerts, rules, clock). Production builds real ones in `lambda/webhook-handler.ts`, tests pass fakes, and local development uses `lambda/dev-adapters.ts`.
- **Pass the environment in.** `loadStripeKey(env = process.env)` and `stripeMode(env)` in `lambda/stripe-key.ts` take the environment as a parameter so tests don't have to mutate `process.env`.
- **Keep handlers thin.** Lambda entry points (`lambda/api.ts`, `lambda/webhook-handler.ts`) parse and route. The logic sits in pure functions such as `buildSessionParams()`, `buildOrderRecord()` and `checkAddress()`.

See [Testing](testing.md).

## API responses

- **Use the `json()` helper** in `lambda/http.ts` for every response. It sets `Content-Type: application/json` and `Cache-Control: no-store`.
- **Never return 403 or 404 from the API.** CloudFront replaces those status codes with the site's 404 page (`infra/site.tf`), which would hide the JSON body. Unknown routes return 400, and "order not found" returns 422.
- **Errors are a list of customer-facing sentences.** Failures return `{ "errors": ["..."] }` written in plain British English, ready to show on the page. The basket page displays them as-is.
- **Cap request sizes.** The checkout handler rejects bodies over 20,000 bytes and the webhook rejects bodies over 1,000,000 bytes with a 413.

See [API](../api.md).

## Logging and privacy

- **Log events, not data.** Log lines start with a short event name (`checkout_failed`, `order_summary_failed`, `webhook_ok`, `webhook_failed`, `webhook_bad_signature`, `webhook_wrong_mode`) followed by ids and an error summary.
- **Never log request bodies or customer details.** Orders contain postcodes, notes, names and addresses. `errorSummary()` in `lambda/http.ts` logs an error's type, code and message only.
- **Show the customer as little as possible.** The success page summary in `lambda/order-summary.ts` excludes name, email, phone and full address, and shows only the postcode district.

See [Security](../security.md) and [How to monitor](../how-to-monitor.md).

## Webhooks are safe to repeat

Stripe delivers each event at least once and retries failures. `processEvent()` in `lambda/webhook.ts` is written so any step can run twice:

- The order is written with a conditional put (`attribute_not_exists(orderId)`) in `lambda/dynamo-store.ts`, so a duplicate event can't overwrite it.
- `processedAt` is set only after the Stripe flag and any alert succeed. A retry finds the existing record and finishes the job, or returns `duplicate` if it's already done.
- Any failure returns a 500 so Stripe tries again later.

See [Order recording](../features/order-recording.md).

## Lambda code

- **Cache expensive objects at module level with `??=`.** The Stripe client, webhook secret and catalog (`lambda/stripe-client.ts`, `lambda/checkout.ts`) and the webhook dependencies (`lambda/webhook-handler.ts`) are created on first use and reused while the Lambda stays warm.
- **Import the AWS SDK dynamically.** `@aws-sdk/*` packages are provided by the Lambda runtime and marked external in `scripts/build-lambda.mjs`. Code loads them with `await import(...)`, so local development and tests don't need them unless they run that path.
- **Trim secrets.** `lambda/stripe-key.ts` trims keys because a trailing newline makes Stripe fail with a misleading connection error.
- **Fail closed on configuration.** A live Stripe key is refused unless `STRIPE_MODE=live`, and the webhook refuses to start in Lambda without `ORDERS_TABLE` and `ALERT_TOPIC_ARN`.

## Astro pages and browser scripts

- **Build-time code in the frontmatter, browser code in `<script>`.** Anything that can be computed at build time (prices, allergen lists, delivery copy) is computed in the `---` block. `<script>` blocks import small modules from `src/scripts/`.
- **Find elements with `data-*` attributes.** Scripts look up `[data-basket]`, `[data-postcode]`, `[data-add-form]` and so on, never CSS classes. Classes are for styling only.
- **Show and hide with the `hidden` attribute.** `src/styles/global.css` has `[hidden] { display: none !important; }`, so `hidden` wins over any `display` rule.
- **Build DOM with `textContent`, not `innerHTML`.** `src/scripts/basket-page.ts` and `src/scripts/order-summary.ts` create elements and set `textContent`, so data from the catalog or API can't inject HTML.
- **Only redirect to Stripe.** The basket page follows the checkout URL only if it is `https://checkout.stripe.com/...` (`stripeCheckoutUrl()` in `src/scripts/basket-page.ts`).
- **Mind whitespace before links.** Astro's HTML compression can drop the space between a text expression and an element on the next line. Write `{' '}` at the end of the line, as in `src/layouts/Base.astro` and `src/pages/index.astro`.

## Accessibility

- A skip link (`.skip-link`) leads to `<main id="main">` in `src/layouts/Base.astro`.
- Navigation links set `aria-current="page"` on the current section.
- Field messages in the basket form use `aria-live="polite"`, the error list uses `role="alert"`, and the add-to-basket status uses `role="status"`.
- Icon-only controls have an `aria-label` (the quantity stepper buttons). On narrow screens the basket link's text is visually hidden with `.basket-label`, not removed, so screen readers still announce it.
- Focus is always visible: `:focus-visible` draws a sage outline in `src/styles/global.css`.

## Styling

- One stylesheet, `src/styles/global.css`, imported by `src/layouts/Base.astro`. There are no component-scoped styles.
- Colours, fonts, radii and shadows are CSS custom properties on `:root` (`--cream`, `--cocoa`, `--sage`, `--font-display` and others). Use them instead of literal values.
- Fonts are self-hosted through `@fontsource-variable/fraunces` and `@fontsource-variable/dm-sans`. There are no requests to Google Fonts.
- Icons come from `src/components/Icon.astro`, which holds SVG paths adapted from Lucide (ISC licence).

## Terraform

- Every resource name starts with `var.project` (`cakesite`).
- Both providers set `default_tags` (`Project`, `ManagedBy`) in `infra/versions.tf`.
- Every IAM role created by the main stack sets `permissions_boundary = local.workload_boundary_arn` (`infra/api.tf`). The deploy role can't create a role without it.
- Values that would leak in public CI logs are `sensitive` (`alert_email` in `infra/variables.tf`).
- Secrets are never Terraform variables. The stack only knows the SSM parameter names.
- Data you can't recreate is protected: the orders table has `deletion_protection_enabled` and `prevent_destroy` (`infra/orders.tf`).
- CI runs `terraform fmt -check -recursive infra`, so format before pushing.

See [Infrastructure](../systems/infrastructure.md).

## Comments and copy

- Comments explain why, not what. Examples: "Never return 403/404: CloudFront swaps those for the site's 404 page" in `lambda/http.ts`, and "S3 returns 403 (not 404) for missing keys" in `infra/site.tf`.
- Customer-facing text uses British English and plain sentences ("Sorry, we don't deliver to XX9 1AA yet.").
- Menu file fields are documented in comments in `src/content/menu/_template.md`, because non-developers edit those files.

## Commits

Commit subjects are short, imperative and in sentence case, for example "Record orders from Stripe webhooks and show an order summary". Bodies explain what changed and why. Commits made with Droid include a `Co-authored-by: factory-droid[bot] <138933559+factory-droid[bot]@users.noreply.github.com>` trailer. See [Development workflow](development-workflow.md).
