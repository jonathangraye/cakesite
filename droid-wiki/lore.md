# Lore

The whole history of cakesite fits into one afternoon. All 10 commits were made on 1 November 2026 between 14:28 and 19:10 UTC, each co-authored by factory-droid[bot]. This page groups them into eras. Times are UTC. Where a commit message does not say why something changed, the reasons given here are inferences and are marked as such.

## Eras

### Initial commit (1 Nov 2026, 14:28 UTC)

The repository started with a `README.md` and a `.gitignore`, 31 lines in total.

- 14:28, a905f81: "Initial commit".

### The first working site (1 Nov 2026, 15:57 UTC)

An hour and a half later, one commit added almost half of today's code. 4b1b4da brought in 53 files and 2,406 lines (lock files excluded): the Astro storefront, the menu as Markdown files checked by a schema, shared order rules, a single checkout Lambda, and Terraform for S3, CloudFront, ACM, Route 53, API Gateway and Lambda. The size of the commit suggests the work was done locally and committed in one go, rather than built up commit by commit.

- 15:57, 4b1b4da: menu items in `src/content/menu/` with a copyable `src/content/menu/_template.md`, validated by `src/content.config.ts`.
- Pages for the home page, menu, item, basket, delivery, order success and order cancelled, plus `src/pages/catalog.json.ts`.
- `src/lib/order-rules.ts` shared between `src/scripts/basket-page.ts` and `lambda/checkout.ts`.
- `lambda/stripe-key.ts` reading the Stripe key from SSM and refusing live keys unless the mode is live.
- 3 test files with 23 tests.
- Deploys ran from a laptop with `npm run deploy` (`scripts/deploy.sh`), using a hard-coded AWS profile and local Terraform state.

### Stripe key troubles (1 Nov 2026, 16:10 to 16:33 UTC)

The next two commits are both about getting the Stripe secret key into AWS correctly. They read like fixes found during a first real deploy, though the messages do not say so directly.

- 16:10, b3a8e8d: the README's command for storing the key in SSM now prompts for the key and refuses empty input instead of storing a blank value.
- 16:33, 3f2aa62: `lambda/stripe-key.ts` trims the key after loading it. The commit message explains that a trailing newline breaks the auth header and Stripe reports it as a connection error. The same commit logs the Stripe error type and code on checkout failure and lets `scripts/deploy.sh` pass arguments through to `terraform apply`.

### Deploying from GitHub (1 Nov 2026, 18:12 to 18:15 UTC)

After a gap of 1 hour 39 minutes, the longest in the history, deployment moved from the laptop to GitHub Actions.

- 18:12, 6387191: added `infra/bootstrap/` (S3 state bucket with lock files, GitHub OIDC deploy and plan roles, and the `cakesite-workload-boundary` permissions boundary), moved the main stack to the S3 backend in `infra/backend.tf`, removed the `aws_profile` variable, added `.github/workflows/ci.yml` and `.github/dependabot.yml`. The minimum Terraform version went from 1.7 to 1.10, likely for S3 lock files (`use_lockfile`).
- 18:15, c4c7ea1: the deploy and plan roles now trust GitHub's immutable OIDC subject format (`owner@id/repo@id`) so that a renamed or recreated repository cannot inherit AWS access.

See [Deployment](deployment.md) and [Security](security.md).

### Recording orders (1 Nov 2026, 18:33 to 18:36 UTC)

Until this point, paid orders existed only in Stripe. ddb0788 was the second-largest commit and added the webhook side of the system.

- 18:33, ddb0788: 32 files and 1,348 lines. Added `infra/orders.tf` (DynamoDB table, SNS topic, alarm, webhook Lambda), the webhook code (`lambda/webhook-handler.ts`, `lambda/webhook.ts`, `lambda/order-record.ts`, `lambda/dynamo-store.ts`, `lambda/sns-alerts.ts`, `lambda/dev-adapters.ts`), and the order summary for the success page (`lambda/order-api.ts`, `lambda/order-summary.ts`, `src/scripts/order-summary.ts`). The single checkout Lambda became an API Lambda routed by `lambda/api.ts`, with shared helpers split out into `lambda/http.ts` and `lambda/stripe-client.ts`. Tests went from 24 to 48.
- 18:36, 95b2247: a one-line fix in `infra/bootstrap/github.tf` so the deploy role can tag the roles it creates. The message explains that `iam:PermissionsBoundary` is not in the request context for the `TagRole` call made during `CreateRole`. Coming three minutes after ddb0788, it was likely found when the pipeline first tried to create the new webhook role.

See [Order recording](features/order-recording.md).

### Security review (1 Nov 2026, 18:50 UTC)

- 18:50, bf00bf6: the permissions boundary in `infra/bootstrap/boundary.tf` now requires `lambda:SourceFunctionArn`, so secrets, orders and alerts only work from the app's own Lambda code. The plan role gained more explicit denies, and the deploy role was limited to this site's CloudFront distribution, origin access control and certificate. `lambda/stripe-client.ts` gained `retrieveSessionWithItems`, and `src/scripts/basket-page.ts` only redirects to `https://checkout.stripe.com`.

### Storefront redesign (1 Nov 2026, 19:10 UTC)

- 19:10, 7e71757: self-hosted Fraunces and DM Sans fonts, an announcement bar, split hero, trust strip, product cards, variant tiles and accordions, a sticky checkout card and a darker footer. Added `src/components/Icon.astro` and `src/components/TrustStrip.astro`, touched every page in `src/pages/` except `src/pages/catalog.json.ts`, and rewrote most of `src/styles/global.css`. Two tests were added to `tests/order-rules.test.ts`, bringing the total to 50.

## Longest-standing features

4b1b4da, the first commit with real code, added 53 files. All 53 still exist; nothing in the repository has ever been deleted or renamed. 25 of them have not been touched since, and 28 were changed by at least one later commit.

Untouched since 15:57 UTC:

- The menu content and schema: `src/content.config.ts`, `src/lib/menu-options.ts`, `src/lib/catalog.ts`, the 4 files in `src/content/menu/` and the 4 images in `src/assets/menu/`.
- Delivery rules in `src/data/delivery.json`, still with the placeholder zones.
- The browser basket store, `src/scripts/basket.ts`.
- Stripe Checkout session building in `lambda/session.ts` and its test file `tests/session.test.ts`.
- The site and DNS Terraform in `infra/site.tf` and `infra/dns.tf`, and the CloudFront function `infra/functions/index-rewrite.js`.
- `src/site.ts`, `src/pages/catalog.json.ts`, `src/components/DietaryBadges.astro`, `astro.config.mjs`, `tsconfig.json`, `public/favicon.svg`.

Most-touched among the original files, counting commits after 4b1b4da:

| File | Later commits |
| --- | --- |
| `lambda/stripe-key.ts` | 2 (3f2aa62, ddb0788) |
| `lambda/checkout.ts` | 2 (3f2aa62, ddb0788) |
| `tests/stripe-key.test.ts` | 2 (3f2aa62, ddb0788) |
| `scripts/deploy.sh` | 2 (3f2aa62, 6387191) |
| `infra/api.tf` | 2 (6387191, ddb0788) |
| `infra/variables.tf` | 2 (6387191, ddb0788) |
| `src/styles/global.css` | 2 (ddb0788, 7e71757) |
| `src/scripts/basket-page.ts` | 2 (bf00bf6, 7e71757) |
| `src/pages/order/success.astro` | 2 (ddb0788, 7e71757) |
| `package.json` | 2 (ddb0788, 7e71757) |

`README.md` predates 4b1b4da and has been changed by 3 commits since then, 5 in total.

The core idea from 4b1b4da, one `validateOrder` in `src/lib/order-rules.ts` used by both the browser and the Lambda, has survived unchanged in shape. The file was edited only once afterwards, in the redesign, which added 9 lines.

## Deprecated features

Nothing was deleted as a file, but several approaches inside files were replaced. Each item below is checked against the diffs.

- **Hard-coded AWS profile** (removed 18:12, 6387191). `infra/variables.tf` had an `aws_profile` variable used by both AWS providers in `infra/versions.tf`, and `scripts/deploy.sh` passed `--profile` to every `aws` command. Both now take credentials from the environment (`AWS_PROFILE` locally, OIDC in CI). The matching line was also removed from `infra/terraform.tfvars.example`.
- **Local Terraform state** (replaced 18:12, 6387191). The 4b1b4da README said state was stored locally in `infra/` and suggested moving it to S3 later. `infra/backend.tf` now points at the `cakesite-tfstate-856359718185` bucket.
- **Laptop-only deploys** (changed 18:12, 6387191). `npm run deploy` was not removed. It is now what the CI deploy job runs (`npm run deploy -- -auto-approve`), and running it from a Mac became the secondary route.
- **Name-based OIDC subjects** (replaced 18:15, c4c7ea1). The trust policies in `infra/bootstrap/github.tf` matched `repo:${var.github_repo}:ref:refs/heads/main` and `repo:${var.github_repo}:pull_request`. They now use `var.github_sub_prefix`, defaulting to `repo:jonathangraye@71887682/cakesite@1441907430`. The `github_repo` variable still exists in `infra/bootstrap/variables.tf`.
- **The single checkout Lambda** (replaced 18:33, ddb0788). `lambda/checkout.ts` used to export the Lambda `handler` and contain its own `json()` helper and Stripe client. It now exports `checkout()`, called from `lambda/api.ts`, and the helpers live in `lambda/http.ts` and `lambda/stripe-client.ts`. `scripts/build-lambda.mjs` changed from one bundle at `lambda/dist/index.mjs` to one folder per Lambda.
- **Expanded line items** (replaced 18:50, bf00bf6). ddb0788 fetched sessions with `expand: ['line_items']` in `lambda/order-api.ts` and `expand: ['line_items.data.price.product']` in `lambda/webhook-handler.ts`. bf00bf6 replaced both with `retrieveSessionWithItems` in `lambda/stripe-client.ts`, which calls `listLineItems` with a limit of 100 because expansion only returns the first 10 lines. This approach lasted 17 minutes.
- **Conditioned `TagRole`** (moved 18:36, 95b2247). `iam:TagRole` moved out of the boundary-conditioned statement in `infra/bootstrap/github.tf` into the unconditioned `RolesRead` statement.
- **Original styles** (replaced 19:10, 7e71757). The first design used system UI fonts with Georgia headings, a plain header and footer, and simple cards. These rules were removed from `src/styles/global.css` in the redesign.

## Major rewrites

The storefront redesign (7e71757) is the only commit that rewrote existing code at scale. It changed 17 files with 739 insertions and 188 deletions (lock file excluded), the most deletions of any commit.

| File | Insertions | Deletions |
| --- | --- | --- |
| `src/styles/global.css` | 318 | 69 |
| `src/pages/menu/[id].astro` | 83 | 29 |
| `src/pages/index.astro` | 64 | 15 |
| `src/pages/delivery.astro` | 52 | 26 |
| `src/layouts/Base.astro` | 45 | 10 |
| `src/pages/order/success.astro` | 21 | 17 |

`src/styles/global.css` was 114 lines before the redesign. 69 of those lines were removed and 318 added, so the file grew to 363 lines, a little over three times its old size. Only about 45 of the original lines survive.

ddb0788 also restructured `lambda/checkout.ts` (4 insertions, 20 deletions) and `scripts/build-lambda.mjs` (26 insertions, 17 deletions), as described above, but those are refactors around new code rather than rewrites.

## Growth trajectory

Files are tracked files including lock files and images. Lines exclude lock files and images.

| Commit | Time (UTC) | Files | Lines | Test files | Tests |
| --- | --- | --- | --- | --- | --- |
| a905f81 | 14:28 | 2 | 31 | 0 | 0 |
| 4b1b4da | 15:57 | 55 | 2,436 | 3 | 23 |
| b3a8e8d | 16:10 | 55 | 2,441 | 3 | 23 |
| 3f2aa62 | 16:33 | 55 | 2,447 | 3 | 24 |
| 6387191 | 18:12 | 66 | 3,142 | 3 | 24 |
| c4c7ea1 | 18:15 | 66 | 3,148 | 3 | 24 |
| ddb0788 | 18:33 | 84 | 4,436 | 7 | 48 |
| 95b2247 | 18:36 | 84 | 4,436 | 7 | 48 |
| bf00bf6 | 18:50 | 84 | 4,513 | 7 | 48 |
| 7e71757 | 19:10 | 86 | 5,064 | 7 | 50 |

Milestones:

- Tests appeared with the first real code at 15:57 (4b1b4da), not later.
- `infra/bootstrap/` and CI appeared at 18:12 (6387191), adding 8 files under `infra/bootstrap/`.
- The webhook Lambda appeared at 18:33 (ddb0788), when `lambda/` went from 3 files to 14 and `tests/` from 3 files to 8 (including `tests/fixtures.ts`).
- The last 2 files, `src/components/Icon.astro` and `src/components/TrustStrip.astro`, arrived at 19:10 (7e71757).

For where the codebase might go next, see [Cleanup opportunities](cleanup-opportunities.md) and [Design decisions](background/design-decisions.md).
