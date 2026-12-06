# Cleanup opportunities

A list of loose ends found in the cakesite repository on 1 November 2026, with the files involved. Most are placeholders that must change before launch; the rest are small code and test gaps. Nothing here is urgent for the test-mode site as it runs today.

## Before launch

These are placeholders the code or `README.md` already flags.

| Item | Where | Notes |
| --- | --- | --- |
| Placeholder delivery zones | `src/data/delivery.json` | Two zones, "Zone A (placeholder)" (`XX1`, `XX2`, £4.00) and "Zone B (placeholder)" (`XX3`, `XX4`, £7.00). `README.md` says to replace them before launch. The delivery page and alerts show these names. |
| Placeholder email | `src/site.ts` | `orders@example.com`, with the comment "Placeholder: replace with the real orders inbox before launch." |
| Placeholder business name | `src/site.ts` | `name: 'cakesite'`. The going-live checklist asks for the real business name. |
| Placeholder photos | `src/assets/menu/` | `src/assets/menu/chocolate-fudge-cake.png`, `src/assets/menu/lemon-drizzle-loaf.png` and `src/assets/menu/salted-caramel-cookies.png` are flat placeholder images of about 8.7 KB each. The checklist asks for real photos (4:3, wider than tall, such as 1600x1200). |
| Template-only image | `src/assets/menu/example.png` | Referenced only by `src/content/menu/_template.md`, which the content loader skips (`!**/_*.md` in `src/content.config.ts`). It is not on any page. Keep it if the template should still point at a working image; otherwise the template could point at a real photo. |
| Privacy policy and terms pages | `src/pages/` | Listed on the going-live checklist in `README.md`. No such pages exist; `src/pages/` has the home, menu, item, basket, delivery, order success, order cancelled and 404 pages only. The site collects names, addresses and phone numbers through Stripe and stores them in DynamoDB, so a privacy notice is likely needed. |
| Live Stripe mode | `infra/variables.tf`, `README.md` | The checklist says to set `stripe_mode = "live"` in `infra/terraform.tfvars`, but that file is git-ignored, so CI deploys would not see it. The checklist needs updating along with the decision on where the mode is set. See [Pitfalls](background/pitfalls.md). |

## Stale text

- **`alert_email` description.** `infra/variables.tf` says the value is "Set by the ALERT_EMAIL repo variable in CI". It is a GitHub Actions secret (`secrets.ALERT_EMAIL` in `.github/workflows/ci.yml`, and `README.md` explains why). The comment two lines below already says the plan output is public.
- **`.gitignore` template entries.** `build/`, `.next/` and `out/` do not match anything this Astro project produces. Harmless, but they suggest a generic template.

## Duplicate alert emails

Two paths in `lambda/webhook.ts` can send the same email twice (see [Pitfalls](background/pitfalls.md)):

- The mismatch alert is resent if `markProcessed()` fails after `flagAndAlert()` succeeded.
- The failed-payment alert in the `checkout.session.async_payment_failed` case has no record that it was sent, so every redelivery emails again.

A possible fix for the second is to send the alert only when `updateStatus()` actually changes the status, for example with a DynamoDB condition `#status <> :failed` in `lambda/dynamo-store.ts` and a matching change in `lambda/dev-adapters.ts`, plus a test in `tests/webhook.test.ts`. The first is harder to remove entirely and is probably acceptable.

## Untested code

The 50 tests in `tests/` cover `src/lib/order-rules.ts` and the pure Lambda modules. No test imports these files:

| File | What it does | Risk |
| --- | --- | --- |
| `lambda/api.ts` | Routes by `routeKey`, 400 for unknown routes | Low; covered indirectly by the CI smoke test. |
| `lambda/checkout.ts` | Body cap, JSON parsing, `validateOrder()`, Stripe call, error responses | Medium; its status codes are part of the API contract. |
| `lambda/order-api.ts` | `session_id` check, `resource_missing` to 422, error handling | Medium; the 422 mapping matters because of the CloudFront 404 rule. |
| `lambda/stripe-client.ts` | Client cache, `retrieveSessionWithItems()` | Medium; the `listLineItems` fix (bf00bf6) has no regression test. |
| `lambda/dynamo-store.ts` | Conditional put, consistent get, conditional updates | Medium; the idempotency rules live in its condition expressions. |
| `lambda/sns-alerts.ts` | Subject sanitising and publish | Low. |
| `src/lib/catalog.ts` | `toPence()`, `formatGBP()` | Low; prices reach it already validated by the schema. |
| `src/scripts/basket.ts`, `src/scripts/basket-page.ts`, `src/scripts/order-summary.ts` | Browser basket, checkout form, success page | Medium; includes the redirect-only-to-Stripe check. Would need a DOM environment such as jsdom or happy-dom. |
| `infra/functions/index-rewrite.js` | CloudFront directory URL rewrite | Low; the smoke test fetches `/menu/` and `/basket/`. |

`lambda/dynamo-store.ts` and `lambda/sns-alerts.ts` could be tested by injecting a fake client, which would mean passing the client in rather than creating it inside the factory. `lambda/checkout.ts` and `lambda/order-api.ts` could follow the `createWebhookHandler()` pattern of taking dependencies as options. [Testing](how-to-contribute/testing.md) describes the current setup.

## Unused code

- **`generatedAt` in the catalog.** `src/pages/catalog.json.ts` writes `generatedAt: new Date().toISOString()` and `src/lib/catalog.ts` declares it on the `Catalog` type, but no code reads it (the only other mention is an empty value in `tests/order-rules.test.ts`). It may be useful when debugging which build a Lambda is running; if not, it can go.
- **`byDeliveryDate` index.** Defined in `infra/orders.tf` and described in `README.md` for console use, but no code queries it, and the webhook's IAM policy grants no `dynamodb:Query`. This is by design (it is for the baker), so it is not dead, but there is no code path that would notice if it broke.
- **Exports used only in their own file.** These are exported but no other file in `src/`, `lambda/`, `tests/` or `scripts/` imports them: `weekdayName` and `isoWeekday` (`src/lib/order-rules.ts`), `statusFromSession` (`lambda/order-record.ts`), `SUMMARY_MAX_AGE_DAYS` (`lambda/order-summary.ts`) and `mismatchAlert` (`lambda/webhook.ts`). Several exported types are in the same position (`AddressCheck`, `OrderItem`, `OrderAddress`, `HandlerOptions`, `StripeApi`, `WebhookResult`, `Allergen`, `Category`, `DeliveryZone`, `OrderLine`, `OrderResult`). Dropping `export` would be tidy but changes nothing at runtime.
- **Icons.** All 11 icons in `src/components/Icon.astro` (`arrow`, `bag`, `calendar`, `check`, `clock`, `cross`, `leaf`, `minus`, `plus`, `search`, `truck`) are used somewhere in `src/pages/`, `src/components/` or `src/layouts/`. Nothing to remove.

## TODO, FIXME and HACK comments

None. `git grep -E 'TODO|FIXME|HACK'` across tracked files finds no matches outside generated wiki pages.

## Complexity hotspots

The largest hand-written files, excluding lock files and images:

| File | Lines | Notes |
| --- | --- | --- |
| `src/styles/global.css` | 363 | The only stylesheet. Rewritten and tripled in size by the redesign (7e71757). 124 of its lines hold three or more declarations, so it is denser than the line count suggests. Splitting by page or component would make it easier to find rules. |
| `infra/bootstrap/github.tf` | 318 | Trust policies and three IAM policies. Long but flat; most of the length is resource ARN lists. Changes here need a manual bootstrap apply, so mistakes are slower to fix. |
| `src/lib/order-rules.ts` | 236 | 17 exports, including `validateOrder()`. Well tested (`tests/order-rules.test.ts`, 170 lines). Date helpers and validation could live in separate modules if it grows. |
| `src/scripts/basket-page.ts` | 235 | Basket rendering, postcode and date checks, form submission and redirect, all in one untested file. The most likely place for a regression to go unnoticed. |

## Dependencies

`npm outdated` on 1 November 2026 (exit code 1 because something is outdated):

| Package | Current | Wanted | Latest | Comment |
| --- | --- | --- | --- | --- |
| `@types/node` | 24.19.2 | 24.19.2 | 26.6.6 | Should stay on 24.x to match the `nodejs24.x` runtime and `"node": ">=24"` in `package.json`. `.github/dependabot.yml` groups only minor and patch updates and has no `ignore` rule, so Dependabot is likely to open separate PRs for the major bump. An `ignore` entry for `@types/node` major versions would stop that. |
| `typescript` | 6.0.3 | 6.0.3 | 7.0.2 | A major version. Check that `@astrojs/check` supports it before moving. |

Every other dependency in `package.json` is at the latest version its range allows: `astro`, `stripe`, `sharp`, both `@fontsource-variable` packages, `@astrojs/check`, the four `@aws-sdk/*` packages, `@types/aws-lambda`, `esbuild` and `vitest`. Dependabot (`.github/dependabot.yml`) checks npm, GitHub Actions and Terraform providers weekly. See [Dependencies](reference/dependencies.md).

## Monitoring gaps

There are no Lambda error, throttle or duration alarms, no 4xx or CloudFront monitoring and no tracing. These are listed on [How to monitor](how-to-monitor.md#gaps).
