# Development workflow

Changes go from your editor to the live site through one GitHub Actions workflow, `.github/workflows/ci.yml`. Pushing to `main` is the normal way to ship. This page covers that cycle, when to use a pull request instead, and how to undo a bad deploy.

## The cycle

```mermaid
graph TD
  A["Edit code or content"] --> B["Run locally: npm run dev (+ npm run dev:api)"]
  B --> C["npm run check, npm test, npm run build"]
  C --> D["Commit"]
  D --> E{"Infra change?"}
  E -- No --> F["git push to main"]
  E -- Yes --> G["Push a branch, open a PR"]
  G --> H["CI: check + Terraform plan in run summary"]
  H --> I["Merge to main"]
  I --> F
  F --> J["CI: check job"]
  J --> K["CI: deploy job + smoke test"]
  K --> L["Live at cake.graye.co.uk"]
```

1. **Edit.** See [How to contribute](index.md) for which file holds what.
2. **Run.** `npm run dev` serves the site on http://localhost:4321. Add `npm run dev:api` in a second terminal if you are testing checkout or webhooks. See [Getting started](../overview/getting-started.md).
3. **Test.** Run the same commands CI runs: `npm run check`, `npm test`, `npm run build`. If you changed Terraform, also run `terraform fmt -recursive infra`.
4. **Commit** using the style below.
5. **Push.** `git push` to `main` starts a deploy.

## Editing menu files in the browser

You don't need a local checkout to change the menu. Open a file in `src/content/menu/` on GitHub, edit it in the web editor and commit to `main`. CI builds the site, and the build rejects any file that breaks the schema in `src/content.config.ts`, naming the file and field. If the build fails, nothing is deployed. `README.md` describes this as "enough to update the live site".

Adding a new item also needs a photo in `src/assets/menu/`. You can upload it through GitHub's "Add file" button in the same folder. See [Menu management](../features/menu-management.md).

## When to open a pull request

- **Infrastructure changes** under `infra/`. A pull request from a branch in this repo runs the `plan` job, which signs in with the read-only role in `vars.AWS_PLAN_ROLE_ARN` and writes the `Plan:` line plus the full plan to the run summary. The plan runs with `-lock=false` because the plan role can't write the lock file.
- **Dependabot updates**, which always arrive as pull requests (`.github/dependabot.yml`: weekly npm with minor and patch updates grouped, weekly GitHub Actions, weekly Terraform providers for `infra` and `infra/bootstrap`). These get the `check` job only. The workflow skips the plan for `dependabot[bot]` and for forks, because they can't get AWS credentials.

Merging the pull request pushes to `main`, which deploys.

## Commit messages

From `git log`:

- The subject is a short imperative sentence in sentence case with no trailing full stop: "Record orders from Stripe webhooks and show an order summary", "Let the deploy role tag the roles it creates".
- Small commits put the reason in a short paragraph body. "Let the deploy role tag the roles it creates" explains that `iam:PermissionsBoundary` isn't in the request context for the `TagRole` call.
- Larger commits use a bulleted body, one bullet per change.
- Every commit so far ends with `Co-authored-by: factory-droid[bot] <138933559+factory-droid[bot]@users.noreply.github.com>` because it was made with Droid.

## What CI runs, in order

The workflow runs on pushes to `main`, on every pull request, and on manual `workflow_dispatch`. It pins Terraform 1.17.1 and Node 24.

| Job | When | Steps |
| --- | --- | --- |
| `check` ("Check and build") | Always | `npm ci`, `npm run check`, `npm test`, `npm run build`, `terraform fmt -check -recursive infra`, then `init -backend=false` and `validate` for `infra` and `infra/bootstrap` |
| `plan` ("Terraform plan") | Pull requests from this repo, not Dependabot; after `check` | `npm ci`, `npm run build`, assume the plan role, `terraform init`, `terraform plan -lock=false`, write the plan to the run summary |
| `deploy` ("Deploy") | Push or manual run on `main`; after `check` | `npm ci`, assume the deploy role, `terraform init`, `npm run deploy -- -auto-approve -input=false -no-color`, smoke test |

The deploy job is in the `deploy-production` concurrency group with `cancel-in-progress: false`, so two quick pushes deploy one after the other rather than at the same time.

The smoke test reads `site_url` from Terraform and requires 200 from `/`, `/menu/`, `/basket/` and `/catalog.json`, then 400 from `GET /api/order?session_id=x` and `POST /api/stripe/webhook`. The 400s prove the API routes reach the Lambdas rather than CloudFront's 404 page. [Deployment](../deployment.md) has the details of what `scripts/deploy.sh` does.

## Watching a run

```sh
gh run list --limit 5          # recent runs and their status
gh run watch                   # pick a run and follow it live
gh run view --log-failed       # logs of the failed steps of a run
```

The same information is on the repository's Actions tab. The run summary shows "Deployed to https://cake.graye.co.uk" when the smoke test passes.

To redeploy `main` without a new commit, for example after fixing an SSM parameter, run `gh workflow run ci.yml --ref main`.

## Undoing a bad deploy

There is no separate rollback mechanism. Revert the commit and push:

```sh
git revert <sha>
git push
```

CI runs again and deploys the previous state: Terraform applies the old configuration, and `scripts/deploy.sh` syncs the rebuilt site with `--delete` and invalidates CloudFront. Data is not rolled back. Orders written to DynamoDB stay, and the orders table has `prevent_destroy` and deletion protection (`infra/orders.tf`), so a revert can't remove it.

If CI itself is broken, deploy the reverted code from the Mac with `npm run deploy`. See [Deployment](../deployment.md) and [Debugging](debugging.md).
