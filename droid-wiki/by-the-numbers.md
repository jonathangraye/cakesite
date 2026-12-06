# By the numbers

Data collected on 1 November 2026 at commit 7e71757.

Line counts come from `git ls-files`, so untracked local folders such as `dist/`, `node_modules/` and `droid-wiki/` are left out. `package-lock.json`, `infra/.terraform.lock.hcl` and `infra/bootstrap/.terraform.lock.hcl` are excluded from line counts because they are generated. The four PNG files in `src/assets/menu/` are binary and are also left out of line counts.

## Size

The repository has 86 tracked files and 5,064 lines of text, excluding the lock files and images.

```mermaid
xychart-beta horizontal
    title "Lines by file type at 7e71757"
    x-axis ["TypeScript (app)", "Terraform", "Astro", "TypeScript (tests)", "CSS", "Markdown", "YAML", "JavaScript (.mjs, .js)", "Other", "JSON"]
    y-axis "Lines" 0 --> 1600
    bar [1468, 1267, 708, 594, 363, 274, 159, 94, 71, 66]
```

| File type | Files | Lines |
| --- | --- | --- |
| TypeScript, app code (`src/`, `lambda/`) | 23 | 1,468 |
| Terraform (`infra/`, `infra/bootstrap/`) | 15 | 1,267 |
| Astro components and pages | 13 | 708 |
| TypeScript, tests (`tests/`) | 8 | 594 |
| CSS (`src/styles/global.css`) | 1 | 363 |
| Markdown (`README.md`, menu items) | 5 | 274 |
| YAML (`.github/`) | 2 | 159 |
| JavaScript (`scripts/*.mjs`, `astro.config.mjs`, `infra/functions/index-rewrite.js`) | 4 | 94 |
| Other (`.gitignore`, `scripts/deploy.sh`, `.env.example`, `infra/terraform.tfvars.example`, `public/favicon.svg`) | 5 | 71 |
| JSON (`package.json`, `src/data/delivery.json`, `tsconfig.json`) | 3 | 66 |

### Tracked files by role

| Role | Files | What is included |
| --- | --- | --- |
| Source | 40 | 23 files under `src/` (pages, components, layout, styles, browser scripts, shared libraries, `src/site.ts`, `src/content.config.ts`), 14 files under `lambda/`, and the 3 files under `scripts/` |
| Tests | 8 | 7 `*.test.ts` files plus `tests/fixtures.ts` |
| Config and infrastructure | 27 | 19 files under `infra/` (including both lock files and `infra/functions/index-rewrite.js`), the 2 files under `.github/`, `package.json`, `package-lock.json`, `tsconfig.json`, `astro.config.mjs`, `.gitignore`, `.env.example` |
| Content and docs | 11 | `README.md`, 4 Markdown files in `src/content/menu/`, 4 PNGs in `src/assets/menu/`, `src/data/delivery.json`, `public/favicon.svg` |

### Product surface

| Measure | Count | Notes |
| --- | --- | --- |
| Menu items | 3 | `src/content/menu/chocolate-fudge-cake.md`, `src/content/menu/lemon-drizzle-loaf.md`, `src/content/menu/salted-caramel-cookies.md`. `src/content/menu/_template.md` is skipped by the loader in `src/content.config.ts`. |
| Page files | 8 | `.astro` files in `src/pages/`. `src/pages/menu/[id].astro` renders one page per menu item, so a build produces 10 HTML pages. |
| Build-time endpoints | 1 | `src/pages/catalog.json.ts` |
| API routes | 3 | `POST /api/checkout` and `GET /api/order` in `infra/api.tf`, `POST /api/stripe/webhook` in `infra/orders.tf` |
| Delivery zones | 2 | Placeholder districts `XX1` to `XX4` in `src/data/delivery.json` |

### Terraform

Counted as lines starting with `resource` or `data` in the `.tf` files of each stack.

| Stack | Resources | Data sources |
| --- | --- | --- |
| `infra/` | 34 | 13 |
| `infra/bootstrap/` | 17 | 10 |
| Total | 51 | 23 |

See [Infrastructure](systems/infrastructure.md) for what these resources are.

### Tests

`npm test` runs 50 Vitest tests in 7 files, and all of them pass. The suite takes under a second.

| Test file | Tests |
| --- | --- |
| `tests/order-rules.test.ts` | 18 |
| `tests/webhook.test.ts` | 7 |
| `tests/stripe-key.test.ts` | 6 |
| `tests/order-record.test.ts` | 6 |
| `tests/webhook-handler.test.ts` | 5 |
| `tests/order-summary.test.ts` | 4 |
| `tests/session.test.ts` | 4 |

There are 594 lines of test code against 1,468 lines of non-test TypeScript, a ratio of about 0.40. Astro pages, components and CSS have no tests, so the ratio against all application code (2,655 lines including Astro, CSS and scripts) is about 0.22. See [Testing](how-to-contribute/testing.md).

## Activity

All 10 commits were made on 1 November 2026, between 14:28 and 19:10 UTC. The hours below are UTC.

```mermaid
xychart-beta
    title "Commits by hour (UTC), 1 November 2026"
    x-axis ["14:00", "15:00", "16:00", "17:00", "18:00", "19:00"]
    y-axis "Commits" 0 --> 6
    bar [1, 1, 2, 0, 5, 1]
```

Half the commits landed between 18:12 and 18:50. No commits were made between 16:33 and 18:12, the longest gap in the history at 1 hour 39 minutes.

### Changes per commit

Lock files are excluded from these counts.

| Commit | Time (UTC) | Subject | Files changed | Insertions | Deletions |
| --- | --- | --- | --- | --- | --- |
| a905f81 | 14:28 | Initial commit | 2 | 31 | 0 |
| 4b1b4da | 15:57 | Add Astro site, Stripe checkout Lambda and AWS Terraform | 53 | 2,406 | 1 |
| b3a8e8d | 16:10 | Make the Stripe key storage command refuse empty input | 1 | 7 | 2 |
| 3f2aa62 | 16:33 | Fix Stripe connection failures from a key with a trailing newline | 4 | 11 | 5 |
| 6387191 | 18:12 | Deploy from GitHub Actions with remote Terraform state | 17 | 718 | 23 |
| c4c7ea1 | 18:15 | Trust GitHub's immutable OIDC subject for the deploy and plan roles | 2 | 8 | 2 |
| ddb0788 | 18:33 | Record orders from Stripe webhooks and show an order summary | 32 | 1,348 | 60 |
| 95b2247 | 18:36 | Let the deploy role tag the roles it creates | 1 | 2 | 2 |
| bf00bf6 | 18:50 | Security review fixes | 8 | 93 | 16 |
| 7e71757 | 19:10 | Redesign the storefront | 17 | 739 | 188 |
| Total | | | | 5,363 | 299 |

Insertions minus deletions (5,064) matches the current line count. No file has ever been deleted or renamed.

### Churn hotspots

Files touched by the most commits, from `git log --name-only`:

| File | Commits |
| --- | --- |
| `README.md` | 5 |
| `infra/bootstrap/github.tf` | 4 |
| `src/styles/global.css` | 3 |
| `src/scripts/basket-page.ts` | 3 |
| `src/pages/order/success.astro` | 3 |
| `lambda/stripe-key.ts` | 3 |
| `lambda/checkout.ts` | 3 |
| `tests/stripe-key.test.ts` | 3 |
| `scripts/deploy.sh` | 3 |
| `infra/api.tf` | 3 |
| `infra/variables.tf` | 3 |
| `infra/bootstrap/variables.tf` | 3 |
| `package.json` | 3 |
| `.gitignore` | 3 |

`infra/bootstrap/github.tf`, which holds the GitHub deploy and plan roles, is the most-edited code file. It was changed in 4 of the 5 commits made after it was created. The Stripe key loader and its tests come next, which fits the early key bugs described in [Lore](lore.md).

## Bot-attributed commits

All 10 commits (100%) contain a `Co-authored-by: factory-droid[bot]` trailer. No other `[bot]` co-author appears.

This is a lower bound on AI-assisted work. The trailer only records that a tool was credited in the commit message. Work done with AI help and committed without a trailer would not show up here.

## Complexity

### Largest source files

| File | Lines |
| --- | --- |
| `src/styles/global.css` | 363 |
| `infra/bootstrap/github.tf` | 318 |
| `src/lib/order-rules.ts` | 236 |
| `src/scripts/basket-page.ts` | 235 |
| `infra/orders.tf` | 214 |
| `infra/site.tf` | 171 |
| `tests/order-rules.test.ts` | 170 |
| `src/pages/menu/[id].astro` | 156 |
| `.github/workflows/ci.yml` | 140 |
| `lambda/order-record.ts` | 133 |
| `lambda/webhook.ts` | 130 |

No file is longer than 363 lines.

### Average file size by directory

| Directory | Files | Lines | Average lines per file |
| --- | --- | --- | --- |
| `src/pages/` (including `src/pages/menu/` and `src/pages/order/`) | 9 | 510 | 57 |
| `src/lib/` | 3 | 329 | 110 |
| `src/scripts/` | 3 | 336 | 112 |
| `src/components/` | 4 | 124 | 31 |
| `lambda/` | 14 | 727 | 52 |
| `tests/` | 8 | 594 | 74 |
| `infra/` (`.tf` files only, not `infra/bootstrap/`) | 8 | 700 | 88 |
| `infra/bootstrap/` (`.tf` files) | 7 | 567 | 81 |

The Lambda code is split into many small files: 14 modules averaging 52 lines. The browser scripts and shared libraries are fewer and larger, mostly because of `src/lib/order-rules.ts` and `src/scripts/basket-page.ts`.

### Exported symbols per module

Counted as lines starting with `export`.

| Module | Exports |
| --- | --- |
| `src/lib/order-rules.ts` | 17 |
| `src/lib/menu-options.ts` | 10 |
| `src/lib/catalog.ts` | 5 |
| `lambda/order-record.ts` | 8 |
| `lambda/webhook.ts` | 7 |
| `lambda/order-summary.ts` | 4 |
| `lambda/stripe-client.ts` | 3 |
| `lambda/stripe-key.ts` | 3 |
| `lambda/webhook-handler.ts` | 3 |
| `lambda/dev-adapters.ts` | 2 |
| `lambda/http.ts` | 2 |
| `lambda/api.ts` | 1 |
| `lambda/checkout.ts` | 1 |
| `lambda/dynamo-store.ts` | 1 |
| `lambda/order-api.ts` | 1 |
| `lambda/session.ts` | 1 |
| `lambda/sns-alerts.ts` | 1 |

`src/lib/` exports 32 symbols across 3 files and `lambda/` exports 38 across 14. `src/lib/order-rules.ts` has the widest public surface because both the browser and the Lambdas use it.

### Longest import chain

The longest chain of local imports is five modules deep (four hops). Several chains tie:

- `lambda/api.ts` -> `lambda/checkout.ts` -> `lambda/session.ts` -> `src/lib/order-rules.ts` -> `src/lib/catalog.ts`
- `lambda/webhook-handler.ts` -> `lambda/webhook.ts` -> `lambda/order-record.ts` -> `src/lib/order-rules.ts` -> `src/lib/catalog.ts`
- `lambda/sns-alerts.ts` -> `lambda/webhook.ts` -> `lambda/order-record.ts` -> `src/lib/order-rules.ts` -> `src/lib/catalog.ts` (type-only at the first hop)

Every long chain ends in `src/lib/order-rules.ts` and `src/lib/catalog.ts`, which import nothing else local except each other. See [Architecture](overview/architecture.md).

## Dependencies

`package.json` lists 5 runtime dependencies and 10 dev dependencies.

| Kind | Count | Packages |
| --- | --- | --- |
| Runtime | 5 | `astro`, `sharp`, `stripe`, `@fontsource-variable/dm-sans`, `@fontsource-variable/fraunces` |
| Dev | 10 | `@astrojs/check`, `@aws-sdk/client-dynamodb`, `@aws-sdk/client-sns`, `@aws-sdk/client-ssm`, `@aws-sdk/lib-dynamodb`, `@types/aws-lambda`, `@types/node`, `esbuild`, `typescript`, `vitest` |

The AWS SDK packages are dev dependencies because the Lambda runtime already provides them, and `scripts/build-lambda.mjs` marks `@aws-sdk/*` as external. The two font packages were added in the storefront redesign (7e71757). See [Dependencies](reference/dependencies.md).
