# How to contribute

cakesite is a one-person project, so contributing mostly means knowing where each kind of change goes and what has to be true before it reaches `main`. Every push to `main` deploys to https://cake.graye.co.uk, so the checks in `.github/workflows/ci.yml` are the safety net.

## How work gets picked up

There is no issue tracker workflow, sprint or review rota. The owner (GitHub `jonathangraye`) decides what to change next and makes the change, usually with Droid. Every commit in the history so far carries a `Co-authored-by: factory-droid[bot]` trailer. The other source of work is Dependabot, which opens pull requests every week for npm packages, GitHub Actions and Terraform providers (`.github/dependabot.yml`).

The "Going live checklist" at the end of `README.md` is the closest thing to a backlog. [Cleanup opportunities](../cleanup-opportunities.md) lists the rest.

## Where to make which change

| Change | Files | Read first |
| --- | --- | --- |
| Add, edit or hide a menu item | `src/content/menu/*.md` (copy `src/content/menu/_template.md`), photos in `src/assets/menu/` | [Menu management](../features/menu-management.md) |
| Allowed allergens, dietary labels, categories | `src/lib/menu-options.ts` | [Catalog](../primitives/catalog.md) |
| Delivery zones, fees, days, lead times, limits | `src/data/delivery.json` | [Delivery rules](../primitives/delivery-rules.md) |
| Order validation rules | `validateOrder()` in `src/lib/order-rules.ts` | [Basket and checkout](../features/basket-and-checkout.md) |
| Business name, tagline, contact email | `src/site.ts` | [Configuration](../reference/configuration.md) |
| Pages, layout, components, styles | `src/pages/`, `src/layouts/Base.astro`, `src/components/`, `src/styles/global.css` | [Storefront](../systems/storefront.md) |
| Basket and success page behaviour in the browser | `src/scripts/` | [Storefront](../systems/storefront.md) |
| Checkout session or order summary API | `lambda/api.ts`, `lambda/checkout.ts`, `lambda/session.ts`, `lambda/order-api.ts`, `lambda/order-summary.ts` | [API Lambda](../systems/api-lambda.md), [API](../api.md) |
| What happens after payment | `lambda/webhook.ts`, `lambda/webhook-handler.ts`, `lambda/order-record.ts` | [Webhook Lambda](../systems/webhook-lambda.md), [Order recording](../features/order-recording.md) |
| AWS resources | `infra/*.tf` | [Infrastructure](../systems/infrastructure.md) |
| State bucket, GitHub roles, permissions boundary | `infra/bootstrap/*.tf` (applied from the Mac only) | [Deployment](../deployment.md), [Security](../security.md) |
| CI and deploy steps | `.github/workflows/ci.yml`, `scripts/deploy.sh` | [Deployment](../deployment.md) |

## Direct push or pull request

Pushing straight to `main` is the normal way to ship. The `check` job runs first, and the `deploy` job only starts if it passes, so a failing test or a broken menu file stops the deploy.

Open a pull request instead when you want to see the effect before it ships:

- **Infrastructure changes.** Pull requests from branches in this repo get a `plan` job that runs `terraform plan` with the read-only plan role and writes the result to the run summary. Read it before merging.
- **Dependabot updates.** These arrive as pull requests. They get the `check` job but no plan, because the workflow skips the plan for `dependabot[bot]`.

See [Development workflow](development-workflow.md) for the full cycle.

## Review expectations

With one maintainer there is no second reviewer. The bar is:

- All steps of the `check` job pass: type check, unit tests, build, `terraform fmt -check`, and `terraform validate` for both stacks.
- For anything under `infra/`, the Terraform plan has been read, either in the pull request run summary or from `npm run deploy` on the Mac before you type `yes`. Look for replacements and deletions, especially of the CloudFront distribution, the origin access control, the certificate and the orders table.
- Changes to `infra/bootstrap/` are applied by hand from the Mac with `terraform -chdir=infra/bootstrap apply`. CI only validates that stack.

## Definition of done

A change is finished when:

1. `npm run check`, `npm test` and `npm run build` pass locally.
2. `terraform fmt -recursive infra` leaves no changes, if you touched Terraform.
3. New logic in `src/lib/` or `lambda/` has tests. See [Testing](testing.md).
4. `README.md` and the relevant wiki pages are updated if behaviour, setup or configuration changed.
5. UI changes have been checked at desktop and mobile widths, with screenshots of both.
6. The deploy run on `main` is green, including its smoke test.

## Pages in this section

- [Development workflow](development-workflow.md): the edit, test, push and deploy cycle.
- [Testing](testing.md): the Vitest suite, what it covers and how to add tests.
- [Debugging](debugging.md): error messages, where logs are, and fixes.
- [Patterns and conventions](patterns-and-conventions.md): the rules the code follows.
- [Tooling](tooling.md): npm scripts, build tools, Terraform and CI.
