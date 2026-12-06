# Tooling

The tools cakesite uses to build, check, test and deploy, and how they are configured. Everything runs through npm scripts in `package.json`, Terraform and one GitHub Actions workflow.

## npm scripts

| Script | Command | Use |
| --- | --- | --- |
| `npm run dev` | `astro dev` | Dev server on http://localhost:4321 with live reload |
| `npm run dev:api` | `astro build && node scripts/build-lambda.mjs && node --env-file-if-exists=.env scripts/dev-api.mjs` | Builds everything, then serves both Lambda handlers on http://localhost:8787 |
| `npm run build` | `astro build && node scripts/build-lambda.mjs` | Site into `dist/`, Lambda bundles into `lambda/dist/` |
| `npm run preview` | `astro preview` | Serves the built `dist/` |
| `npm run check` | `astro check` | Type-checks `.astro` and TypeScript files |
| `npm test` | `vitest run` | Runs the unit tests once |
| `npm run deploy` | `sh scripts/deploy.sh` | Build, `terraform apply`, upload to S3, invalidate CloudFront |

`package.json` requires Node 24 or later (`"engines": { "node": ">=24" }`) and sets `"type": "module"`, so `.mjs` and `.ts` files use ES modules.

## Astro

Astro 7 (`astro` in `package.json`) builds the static site. `astro.config.mjs` sets `site: 'https://cake.graye.co.uk'` and a Vite dev proxy that sends `/api` to `http://localhost:8787`, where `npm run dev:api` listens. There are no Astro integrations.

- `astro dev` reads menu files and pages live.
- `astro build` validates every menu file against `src/content.config.ts`, optimises images from `src/assets/menu/` with `sharp`, and writes `dist/`, including `dist/catalog.json` from `src/pages/catalog.json.ts`.
- `astro check` (from `@astrojs/check`, using `typescript`) type-checks `.astro` components and `.ts` files, including the tests. CI runs it first.
- `astro preview` serves `dist/`. It doesn't proxy `/api`.

Generated types live in `.astro/`, which is gitignored.

## TypeScript

`tsconfig.json` extends `astro/tsconfigs/strict`, includes `.astro/types.d.ts` and every file in the repo, and excludes `dist`, `lambda/dist`, `infra` and `node_modules`. The same config covers the site, the Lambdas and the tests. TypeScript is only a type checker here: Vite, Vitest and esbuild do the compiling.

## Vitest

Vitest 5 runs the tests in `tests/`. There is no `vitest.config.*`, so it uses its defaults. See [Testing](testing.md).

## esbuild Lambda bundles

`scripts/build-lambda.mjs` bundles the two Lambda entry points with esbuild:

| Lambda | Entry | Output |
| --- | --- | --- |
| API | `lambda/api.ts` | `lambda/dist/api/index.mjs` |
| Webhook | `lambda/webhook-handler.ts` | `lambda/dist/webhook/index.mjs` |

Settings: `bundle: true`, `platform: 'node'`, `target: 'node24'`, `format: 'esm'`, and `external: ['@aws-sdk/*']` because the Lambda runtime provides the AWS SDK. A banner defines `require` with `createRequire`, because bundled CommonJS dependencies (Stripe) call `require()` for Node built-ins.

The script exits with `dist/catalog.json is missing. Run "astro build" first.` if the site hasn't been built. It deletes `lambda/dist/` first, then copies `dist/catalog.json` into `lambda/dist/api/` so the API Lambda can price orders. Terraform zips each folder separately (`archive_file` in `infra/api.tf` and `infra/orders.tf`).

## Local API server

`scripts/dev-api.mjs` imports the two bundles from `lambda/dist/` and serves them on port 8787 with Node's `http` module. It maps `POST /api/checkout` and `GET /api/order` to the API handler and `POST /api/stripe/webhook` to the webhook handler, building an API Gateway-style event with `routeKey`, query parameters, lower-cased headers and the raw body. Other routes get a 400. It sets `SITE_URL` to `http://localhost:4321` unless already set.

Because it runs the built bundles, restart it after any code or menu change. Settings come from `.env` (see `.env.example`): `STRIPE_SECRET_KEY`, `STRIPE_MODE` and `STRIPE_WEBHOOK_SECRET`. Without `ORDERS_TABLE` and `ALERT_TOPIC_ARN`, the webhook uses the in-memory store and console alerts from `lambda/dev-adapters.ts`.

## Deploy script

`scripts/deploy.sh` (POSIX `sh`, `set -eu`) runs from the repo root:

1. `npm run build`
2. `terraform -chdir=infra apply "$@"`, passing through extra arguments such as `-auto-approve`
3. `aws s3 sync dist/_astro` with `public,max-age=31536000,immutable`
4. `aws s3 sync dist/` for everything else with `--delete` and `public,max-age=0,must-revalidate`
5. `aws cloudfront create-invalidation --paths "/*"`

AWS credentials come from the environment: `AWS_PROFILE` on the Mac, OIDC in CI. See [Deployment](../deployment.md).

## Terraform

| | Main stack | Bootstrap stack |
| --- | --- | --- |
| Directory | `infra/` | `infra/bootstrap/` |
| Version constraint | `>= 1.10.0` (`infra/versions.tf`) | `>= 1.10.0` (`infra/bootstrap/main.tf`) |
| Providers | `hashicorp/aws ~> 6.0`, `hashicorp/archive ~> 2.7` | `hashicorp/aws ~> 6.0` |
| State | S3 bucket `cakesite-tfstate-856359718185`, key `cakesite/main.tfstate`, `use_lockfile = true` (`infra/backend.tf`) | Same bucket, key `cakesite/bootstrap.tfstate`, `use_lockfile = true` (`infra/bootstrap/backend.tf`) |
| Applied by | CI on every push to `main`, or `npm run deploy` | The Mac only |

CI pins Terraform 1.17.1 (`TF_VERSION` in `.github/workflows/ci.yml`). The commands you'll use:

```sh
terraform fmt -recursive infra          # format both stacks; CI runs it with -check
terraform -chdir=infra init -backend=false && terraform -chdir=infra validate
terraform -chdir=infra plan             # needs AWS credentials
AWS_PROFILE=default terraform -chdir=infra/bootstrap apply
```

`infra/terraform.tfvars` is gitignored. `infra/terraform.tfvars.example` shows its shape. See [Infrastructure](../systems/infrastructure.md).

## GitHub Actions

`.github/workflows/ci.yml` has three jobs:

| Job | Runs on | Purpose |
| --- | --- | --- |
| `check` | Every push to `main`, pull request and manual run | `npm ci`, type check, tests, build, `terraform fmt -check`, `terraform validate` for both stacks |
| `plan` | Pull requests from this repo, not Dependabot | `terraform plan -lock=false` with the plan role, written to the run summary |
| `deploy` | Pushes and manual runs on `main` | `npm run deploy -- -auto-approve`, then the smoke test |

Actions used: `actions/checkout@v7`, `actions/setup-node@v7` (with npm cache), `hashicorp/setup-terraform@v4`, `aws-actions/configure-aws-credentials@v6`. AWS access uses OIDC roles named by the repository variables `AWS_DEPLOY_ROLE_ARN` and `AWS_PLAN_ROLE_ARN`. `ALERT_EMAIL` is a repository secret passed as `TF_VAR_alert_email`. See [Development workflow](development-workflow.md).

## Dependabot

`.github/dependabot.yml` opens weekly pull requests for:

- npm in `/`, with minor and patch updates grouped into one `minor-and-patch` pull request
- GitHub Actions in `/`
- Terraform providers in `/infra` and `/infra/bootstrap`

## External command-line tools

| Tool | Used for |
| --- | --- |
| Stripe CLI | `stripe listen --forward-to localhost:8787/api/stripe/webhook` for local webhooks |
| AWS CLI v2 | `scripts/deploy.sh` (S3 sync, CloudFront invalidation), storing SSM parameters (`README.md`), `aws logs tail` ([Debugging](debugging.md)) |
| GitHub CLI (`gh`) | Watching runs (`gh run watch`), checking the OIDC subject (`gh api repos/OWNER/REPO/actions/oidc/customization/sub`, in `infra/bootstrap/variables.tf`) |
| Terraform | Both stacks |

## Linting and formatting

There is no linter or formatter for TypeScript, Astro or CSS. The repo has no ESLint, Prettier or Biome config and none of them are dependencies. The only enforced formatting is `terraform fmt`. Type checking with `astro check` under the strict config is the main static check. Follow the existing style by eye: two-space indentation, single quotes and semicolons, as in `lambda/` and `src/lib/`.
