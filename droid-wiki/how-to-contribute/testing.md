# Testing

cakesite has 50 Vitest unit tests in 7 files under `tests/`. They cover the shared order rules and the Lambda logic. The pages, browser scripts and AWS adapters are checked by hand and by the post-deploy smoke test.

## Running the tests

```sh
npm test
```

`npm test` runs `vitest run` (`package.json`), a single pass with no watch mode. For watch mode while you work, run `npx vitest`. There is no Vitest config file, so Vitest uses its defaults and finds every `*.test.ts` file in the repo. All of them are in `tests/`. The suite runs in well under a second and needs no network, AWS or Stripe access.

CI runs `npm test` in the `check` job after the type check (`.github/workflows/ci.yml`). A failing test stops the deploy.

## What each file covers

| File | Tests | Code under test | What it checks |
| --- | --- | --- | --- |
| `tests/order-rules.test.ts` | 18 | `src/lib/order-rules.ts` | Postcode normalising and rejection, zone lookup by full district, `ukToday()` using UK time, delivery date rules (lead time, weekdays, blackout dates, maximum advance, malformed dates), `validateOrder()` pricing from the catalog and ignoring browser prices, bad input shapes, unknown and `__proto__` item ids, quantities, duplicate lines, out-of-area postcodes, longest lead time in the basket, minimum order and notes length, `deliveryDaysRange()` wording |
| `tests/session.test.ts` | 4 | `lambda/session.ts` | `buildSessionParams()`: GBP line items from catalog prices with item and variant metadata, zone delivery fee, UK-only shipping addresses, delivery metadata on the session and payment intent, success and cancel URLs, empty notes left out |
| `tests/stripe-key.test.ts` | 6 | `lambda/stripe-key.ts` | Test and restricted keys accepted, whitespace trimmed, live keys refused unless `STRIPE_MODE=live`, unknown modes and missing config rejected, webhook secret must start with `whsec_` |
| `tests/order-record.test.ts` | 6 | `lambda/order-record.ts` | `checkAddress()` match, same-zone and mismatch cases; `buildOrderRecord()` fields, `awaiting_payment` status, and `deliveryDate` of `unknown` when metadata is empty |
| `tests/order-summary.test.ts` | 4 | `lambda/order-summary.ts` | `summariseSession()` returns only what the success page shows, with no name, email, phone, address, notes or payment intent id; delayed payments show as `processing`; open, expired and old sessions return `null`; `SESSION_ID_RE` accepts only Checkout Session ids |
| `tests/webhook.test.ts` | 7 | `lambda/webhook.ts` | `processEvent()` stores an order and tags the payment intent, flags address mismatches in Stripe and by alert (without contact details), ignores repeat events, resumes after a failed alert, handles async payment success and failure, throws for an unknown order so Stripe retries, ignores other event types |
| `tests/webhook-handler.test.ts` | 5 | `lambda/webhook-handler.ts` | `createWebhookHandler()` accepts signed and base64 bodies, returns 400 for missing, forged or tampered signatures, ignores events from the other Stripe mode, returns 500 when processing fails |

## Shared fixture

`tests/fixtures.ts` exports `fakeSession(overrides)`, a completed Checkout Session shaped like the one Stripe returns with line items and products expanded. Defaults: id `cs_test_a1b2c3d4e5f6g7h8`, paid, test mode, created 1 November 2026 12:00 UTC, one line of "Cake (6 inch)" x2 at 2800p, 400p delivery, delivery date `2026-11-06`, postcode `XX1 1AA`, zone `zone-a`, notes "Ring the bell".

Overrides are merged on top. Two are special:

- `metadata` is merged into the default metadata, so `fakeSession({ metadata: { delivery_date: '' } })` changes one key.
- `shippingPostcode` sets the postcode Stripe collected. Pass `null` for no shipping details.

```ts
fakeSession({ shippingPostcode: 'XX3 1AA' });   // address in another zone
fakeSession({ payment_status: 'unpaid' });      // delayed payment
fakeSession({ status: 'expired' });
```

`tests/order-record.test.ts`, `tests/order-summary.test.ts` and `tests/webhook.test.ts` use it.

## Patterns the tests rely on

These follow from [Patterns and conventions](patterns-and-conventions.md):

- **Fixed clock.** Each file defines a `now` and passes it in, for example `const now = new Date('2026-11-02T10:00:00Z')` (a Monday) in `tests/order-rules.test.ts`. The webhook tests set `now: () => new Date('2026-11-01T12:05:00Z')` in `WebhookDeps`. Don't call `new Date()` in a test.
- **Injected dependencies.** `tests/webhook.test.ts` builds a `WebhookDeps` with `memoryStore()` from `lambda/dev-adapters.ts`, `vi.fn()` Stripe calls and an alerts fake that pushes into an array. `tests/webhook-handler.test.ts` passes its own `verify` and `deps` to `createWebhookHandler()` and signs payloads with Stripe's `webhooks.generateTestHeaderString()`.
- **Environment objects.** `tests/stripe-key.test.ts` passes plain objects such as `{ STRIPE_MODE: 'live', STRIPE_SECRET_KEY: 'sk_live_abc' }` to `loadStripeKey()` instead of changing `process.env`.
- **Inline or real rules.** `tests/order-rules.test.ts` defines its own small `DeliveryRules` and `Catalog` so the tests don't change when the real menu does. The webhook and order record tests import `src/data/delivery.json`, so they depend on the placeholder zones `XX1` to `XX4` (the mismatch alert test expects "Zone A (placeholder)"). Replacing the zones before launch means updating those tests.
- **Quiet logs.** The webhook tests stub `console.log`, `console.warn` and `console.error` with `vi.spyOn(...).mockImplementation(() => {})`.
- **ICU differences.** `tests/session.test.ts` matches the payment description with `/^Delivery Friday,? 6 November 2026 to BS1 4DJ$/` because Node ICU versions disagree about the comma after the weekday.

## Adding a test

1. Put the logic in a pure function in `src/lib/` or `lambda/` that takes its clock, rules, environment or dependencies as parameters.
2. Add a `describe` block to the matching file in `tests/`, or create `tests/<module>.test.ts`. Import with a relative path, for example `import { checkAddress } from '../lambda/order-record';`.
3. Use `fakeSession()` for anything that reads a Checkout Session.
4. Run `npm test`, and `npm run check`, which also type-checks the test files (`tsconfig.json` includes everything except `dist`, `lambda/dist`, `infra` and `node_modules`).

## What isn't covered

| Area | How it's checked instead |
| --- | --- |
| Browser scripts `src/scripts/basket.ts`, `src/scripts/basket-page.ts` and `src/scripts/order-summary.ts` | Manual testing in the browser. The rules they call (`validateOrder()`, `checkDeliveryDate()`) are tested. |
| Astro pages, layout and components | `npm run check` type-checks them, `npm run build` renders them, and the smoke test fetches `/`, `/menu/` and `/basket/` |
| Menu files | The schema in `src/content.config.ts` rejects bad files during `npm run build` |
| `lambda/api.ts` routing, `lambda/checkout.ts` and `lambda/order-api.ts` handlers | Manual testing with `npm run dev:api`, and the smoke test's 400 from `/api/order?session_id=x` |
| `lambda/dynamo-store.ts` and `lambda/sns-alerts.ts` | Only run in AWS. The tests use `memoryStore()` in their place. |
| `lambda/stripe-client.ts` | Exercised by manual checkout tests |
| Terraform | `terraform fmt -check` and `terraform validate` in CI, plus the plan on pull requests. Nothing tests the deployed resources beyond the smoke test. |

## Manual end-to-end test

Use this after changing checkout, the basket page or the webhook.

1. Put a Stripe test key in `.env` as `STRIPE_SECRET_KEY` (copy `.env.example`).
2. Run `stripe listen --forward-to localhost:8787/api/stripe/webhook` and copy the `whsec_` secret it prints into `.env` as `STRIPE_WEBHOOK_SECRET`.
3. Run `npm run dev:api` in one terminal and `npm run dev` in another.
4. At http://localhost:4321, add items, enter a postcode in a zone from `src/data/delivery.json` (for example `XX1 1AA`), pick a valid date and continue to payment.
5. Pay with card `4242 4242 4242 4242`, any future expiry and any CVC.
6. Check that the success page shows the order summary, and that the `dev:api` terminal prints `[dev] order stored ...` and `webhook_ok checkout.session.completed ...`.
7. To test the mismatch alert, enter a shipping address in Stripe Checkout with a postcode in a different zone (for example `XX3 1AA` after checking `XX1 1AA`). The terminal prints `[dev] alert: ...`.

Restart `npm run dev:api` after changing menu items or prices, because it serves the catalog it built at startup.

## Smoke test after deploy

The `deploy` job in `.github/workflows/ci.yml` ends with a smoke test against the live site: 200 for `/`, `/menu/`, `/basket/` and `/catalog.json`, and 400 for `GET /api/order?session_id=x` and `POST /api/stripe/webhook` with no signature. It does not place an order. See [Development workflow](development-workflow.md).
