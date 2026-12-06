# Deployment

Every push to `main` builds the site and both Lambdas, applies the main Terraform stack, uploads the static files to S3 and runs a smoke test, all from `.github/workflows/ci.yml` and `scripts/deploy.sh`. Pull requests get the same checks plus a read-only Terraform plan. The bootstrap stack is never applied by CI; it is applied by hand from a Mac.

For what the Terraform stacks contain, see [Infrastructure](systems/infrastructure.md). For the IAM reasoning behind the two GitHub roles, see [Security](security.md).

## Triggers and jobs

The workflow `CI` runs on `push` to `main`, on every `pull_request`, and on manual `workflow_dispatch`. The top-level `permissions` are `contents: read`. Shared settings are `TF_VERSION: 1.17.1`, `NODE_VERSION: 24` and `AWS_REGION: eu-west-2`.

```mermaid
graph TD
    EV["push to main, pull_request, workflow_dispatch"] --> CHECK["check: npm ci, astro check, vitest, build, terraform fmt and validate"]
    CHECK -->|"same-repo PR, not Dependabot"| PLAN["plan: assume AWS_PLAN_ROLE_ARN"]
    PLAN --> TFPLAN["terraform plan -lock=false"]
    TFPLAN --> SUMMARY["Plan written to step summary"]
    CHECK -->|"main, push or dispatch"| DEPLOY["deploy: assume AWS_DEPLOY_ROLE_ARN"]
    DEPLOY --> SCRIPT["npm run deploy -- -auto-approve"]
    SCRIPT --> SMOKE["Smoke test against site_url"]
    CHECK -->|"other cases"| STOP["No AWS access"]
```

| Job | Runs when | What it does |
| --- | --- | --- |
| `check` (Check and build) | Every run | `npm ci`, `npm run check` (`astro check`), `npm test` (Vitest), `npm run build` (which fails on any invalid menu item), `terraform fmt -check -recursive infra`, then `init -backend=false` and `validate` for both `infra` and `infra/bootstrap`. No AWS credentials. |
| `plan` (Terraform plan) | `needs: check`, and the event is `pull_request`, the PR's head repo is this repo, and the actor is not `dependabot[bot]` | Builds, assumes `vars.AWS_PLAN_ROLE_ARN`, runs `terraform init` and `plan -input=false -lock=false -no-color`, and writes the summary to the run. |
| `deploy` (Deploy) | `needs: check`, `github.ref == 'refs/heads/main'`, and the event is `push` or `workflow_dispatch` | Assumes `vars.AWS_DEPLOY_ROLE_ARN`, runs `terraform init`, runs `npm run deploy -- -auto-approve -input=false -no-color`, then the smoke test. |

Both AWS jobs set job-level `permissions: contents: read, id-token: write`, which lets `aws-actions/configure-aws-credentials@v6` request a GitHub OIDC token, and both pass `TF_VAR_alert_email: ${{ secrets.ALERT_EMAIL }}`. The `deploy` job uses `concurrency: group: deploy-production` with `cancel-in-progress: false`, so a second push waits for the running deploy instead of cancelling it. Both jobs install Terraform with `terraform_wrapper: false` so that `terraform output -raw` prints plain values.

A `workflow_dispatch` on any branch other than `main` runs `check` only. Pushes to other branches do not trigger the workflow at all.

## OIDC role assumption

There are no AWS keys in GitHub. Each AWS job exchanges a short-lived GitHub OIDC token for a one-hour session (`max_session_duration = 3600`) on a role created by `infra/bootstrap/github.tf`:

| Repo variable | Role | Trust condition on `token.actions.githubusercontent.com:sub` |
| --- | --- | --- |
| `AWS_DEPLOY_ROLE_ARN` | `github-cakesite-deploy` | `repo:jonathangraye@71887682/cakesite@1441907430:ref:refs/heads/main` |
| `AWS_PLAN_ROLE_ARN` | `github-cakesite-plan` | `repo:jonathangraye@71887682/cakesite@1441907430:pull_request` |

Both also require `aud = sts.amazonaws.com`. The subject uses GitHub's immutable `owner@id/repo@id` format from `github_sub_prefix` in `infra/bootstrap/variables.tf`. The role ARNs are the `deploy_role_arn` and `plan_role_arn` outputs of the bootstrap stack.

## What `scripts/deploy.sh` does

`npm run deploy` runs `sh scripts/deploy.sh` (`package.json`). The script uses `set -eu`, so any failing step stops it, and changes to the repo root first. AWS credentials come from the environment: OIDC in CI, `AWS_PROFILE` on a Mac.

1. **Build.** `npm run build` runs `astro build` (site to `dist/`, including `dist/catalog.json`) and `scripts/build-lambda.mjs` (bundles to `lambda/dist/api/` and `lambda/dist/webhook/`).
2. **Apply.** `terraform -chdir=infra apply "$@"`. Any arguments after `npm run deploy --` are passed straight to `terraform apply`; CI passes `-auto-approve -input=false -no-color`. Terraform zips the Lambda bundles with `archive_file` and updates the functions when the zip hash changes.
3. **Read outputs.** `site_bucket` and `distribution_id` from `terraform output -raw`.
4. **Upload hashed assets.** `aws s3 sync dist/_astro s3://$BUCKET/_astro --cache-control "public,max-age=31536000,immutable"`. File names under `_astro/` contain content hashes, so they can be cached for a year.
5. **Upload everything else.** `aws s3 sync dist/ s3://$BUCKET --delete --exclude "_astro/*" --cache-control "public,max-age=0,must-revalidate"`. HTML and `catalog.json` are revalidated on every request. `--delete` removes pages that no longer exist in `dist/`.
6. **Invalidate.** `aws cloudfront create-invalidation --paths "/*"`. The script does not wait for it to finish.
7. Prints `Deployed to <site_url>`.

Two consequences of this order, inferred from the script rather than documented in the repo:

- Old files under `_astro/` are never deleted, because the first sync has no `--delete` and the second excludes `_astro/*`. Pages cached by a browser before the deploy can still load their old scripts and styles. The bucket grows slowly over time.
- Terraform applies before the upload, so for a short time the new Lambdas (with the new bundled catalog) run behind the old HTML. A menu change that removes an item could briefly make the old basket page send an item the new Lambda rejects with a 422.

## Smoke test

After the deploy step, the job reads `site_url` from Terraform and uses `curl` to check:

- `/`, `/menu/`, `/basket/` and `/catalog.json` return 200.
- `/api/order?session_id=x` returns 400.
- `POST /api/stripe/webhook` with no signature returns 400.

The 400 checks prove that both API routes reach their Lambdas, since a missing route would come back as CloudFront's 404 page. On success it adds `Deployed to <url>` to the run summary. A failed smoke test fails the run, but the deploy has already happened by then. The expected responses are documented on [API](api.md).

## Pull request plans

The `plan` job builds the site first, because the Lambda zips in `infra/api.tf` and `infra/orders.tf` read from `lambda/dist/`. It then runs:

```sh
terraform -chdir=infra plan -input=false -lock=false -no-color | tee plan.txt
```

`-lock=false` is needed because the plan role can read the state bucket but cannot write the S3 lock file (its extra policy grants only `s3:GetObject` and `s3:ListBucket` on the state bucket). The step summary gets a `### Terraform plan` heading, the `Plan:` or `No changes` line, and the last 60,000 bytes of the plan in a collapsed `<details>` block. Plan output is visible to anyone who can see the repo's Actions runs, which is why `alert_email` is marked `sensitive` in `infra/variables.tf`.

PRs from forks and Dependabot PRs skip this job, since GitHub does not give them the OIDC token or the secret. They still run `check`.

## Deploying from a Mac

From `README.md`, with Terraform 1.10 or later and the AWS CLI:

```sh
export AWS_PROFILE=default
terraform -chdir=infra init   # first time only
npm run deploy                # build, terraform apply, upload to S3, invalidate CloudFront
```

Without `-auto-approve`, Terraform shows the plan and asks for confirmation. The Mac and CI share the same remote state, so they see the same resources.

Pass the same inputs CI uses. CI sets `TF_VAR_alert_email` from the `ALERT_EMAIL` secret. If you deploy locally without `TF_VAR_alert_email` (or an `alert_email` line in `infra/terraform.tfvars`), `alert_email` defaults to `""` and Terraform plans to delete the `aws_sns_topic_subscription.alert_email` resource, which stops alert emails until the next CI deploy recreates it and the new subscription is confirmed. This follows from `count = var.alert_email == "" ? 0 : 1` in `infra/orders.tf`. Check the plan before approving.

## Bootstrap stack

`infra/bootstrap/` holds the state bucket, the two GitHub roles and the workload permissions boundary. CI only formats and validates it. Apply changes from the Mac with admin credentials:

```sh
AWS_PROFILE=default terraform -chdir=infra/bootstrap apply
```

Apply bootstrap first whenever a main-stack change needs new deploy-role permissions, or when one of the pinned CloudFront distribution, OAC or certificate IDs in `infra/bootstrap/variables.tf` changes. Otherwise the CI deploy fails with an access denied error partway through the apply. [Infrastructure](systems/infrastructure.md#pinned-cloudfront-and-acm-ids) covers the pinned IDs.

## Terraform state

| Stack | Backend file | Key |
| --- | --- | --- |
| Main | `infra/backend.tf` | `cakesite/main.tfstate` |
| Bootstrap | `infra/bootstrap/backend.tf` | `cakesite/bootstrap.tfstate` |

Both use the S3 bucket `cakesite-tfstate-856359718185` in `eu-west-2` with `encrypt = true` and `use_lockfile = true`, which takes the lock with an S3 object instead of a DynamoDB table (Terraform 1.10 and later). The bucket is defined in `infra/bootstrap/state.tf`: versioning on, AES256 encryption, all public access blocked, a policy that denies non-TLS requests, `prevent_destroy`, and a lifecycle rule that deletes noncurrent versions after 90 days.

## Rollback

There is no one-command rollback. The options, by what needs undoing:

| What went wrong | How to recover |
| --- | --- |
| Bad code, content or infra change | Revert the commit on `main` (`git revert`) and push. CI rebuilds and redeploys the previous version. This is the normal route. |
| Static site files | The site bucket has no versioning resource in `infra/site.tf`, and `aws s3 sync --delete` overwrites or removes files, so old pages cannot be restored from S3. Redeploy an older commit. Old `_astro/` assets are still present. |
| Lambda code | `aws_lambda_function` sets no `publish`, and there are no aliases, so only `$LATEST` exists. Redeploy an older commit. |
| Order data | The `cakesite-orders` table has point-in-time recovery (`infra/orders.tf`), so it can be restored to a new table at an earlier time from the AWS console. The deploy role cannot delete the table. |
| Terraform state | The state bucket is versioned, so an earlier state object can be restored within 90 days of being replaced. |

## First-time setup checklist

Assembled from `README.md`, `infra/` and `.github/workflows/ci.yml`. Items marked as inference are not written down in the repo.

1. Make sure the GitHub OIDC provider exists in the AWS account; `infra/bootstrap/github.tf` reads it as a data source and does not create it.
2. Set the repo's OIDC subject to the immutable format and confirm `github_sub_prefix` matches (`gh api repos/OWNER/REPO/actions/oidc/customization/sub`).
3. Apply `infra/bootstrap/` from the Mac. Inference: on a brand new account the state bucket does not exist yet, so the first bootstrap apply needs local state and then `terraform init -migrate-state`.
4. Inference: the deploy role is limited to an existing distribution, OAC and certificate, so the first apply of the main stack has to run from the Mac with admin credentials, after which you set those IDs in `infra/bootstrap/variables.tf` and apply bootstrap again.
5. In GitHub, set the repo variables `AWS_DEPLOY_ROLE_ARN` and `AWS_PLAN_ROLE_ARN` from the bootstrap outputs, and the repo secret `ALERT_EMAIL`. (The description of `alert_email` in `infra/variables.tf` calls it a repo variable; the workflow reads it from `secrets`.)
6. Create the SSM SecureString parameters `/cakesite/stripe_secret_key` and `/cakesite/stripe_webhook_secret` with the commands in `README.md`. Terraform never creates them.
7. In Stripe, add a webhook endpoint for the `webhook_url` output (`https://cake.graye.co.uk/api/stripe/webhook`) with `checkout.session.completed`, `checkout.session.async_payment_succeeded` and `checkout.session.async_payment_failed`, and store its signing secret.
8. Push to `main` and wait for the deploy and smoke test.
9. Click the confirmation link AWS emails to the alert address. Alerts are not delivered until then.
10. Turn on Stripe's receipt and payment notification emails.

## Going live

`README.md` lists the steps: real zones, business details and photos, a live Stripe key in SSM, a live-mode webhook endpoint with its secret in SSM, Stripe emails, and privacy and terms pages. The mode switch is `stripe_mode = "live"`, which sets `STRIPE_MODE` on both Lambdas. With a live key and `STRIPE_MODE=test`, `loadStripeKey()` in `lambda/stripe-key.ts` refuses to start, and the reverse is also refused.

The README says to set `stripe_mode = "live"` in `infra/terraform.tfvars`. That file is git-ignored (`.gitignore`), and the workflow sets no `TF_VAR_stripe_mode`, so CI always applies the default from `infra/variables.tf`, which is `"test"`. A tfvars change on the Mac would only last until the next push to `main`, when CI would switch both Lambdas back to test mode and checkout would start failing against the live key. For CI deploys to stay live, either change the variable's `default` to `"live"` in `infra/variables.tf`, or add `TF_VAR_stripe_mode: live` to the `plan` and `deploy` job environments in `.github/workflows/ci.yml`. The repo does neither yet.

## Key source files

| File | Purpose |
| --- | --- |
| `.github/workflows/ci.yml` | `check`, `plan` and `deploy` jobs, smoke test |
| `scripts/deploy.sh` | Build, apply, S3 sync, CloudFront invalidation |
| `package.json` | `build` and `deploy` scripts |
| `infra/backend.tf`, `infra/bootstrap/backend.tf` | Remote state configuration |
| `infra/bootstrap/state.tf` | State bucket |
| `infra/bootstrap/github.tf` | OIDC trust and the deploy and plan roles |
| `infra/variables.tf` | `stripe_mode`, `alert_email` and other inputs |
| `README.md` | Mac deploy, Stripe setup and going-live checklist |
