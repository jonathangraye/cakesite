# Security

This page describes where cakesite draws its trust boundaries, which threats the code and infrastructure defend against, how the CI/CD pipeline is limited in AWS, and the gaps that are known and currently accepted. Everything here is traced to files in the repo; statements about AWS or Stripe defaults that the repo does not show are marked as inferences.

## Trust boundaries

```mermaid
graph LR
    subgraph Untrusted
        BR["Customer browser"]
        ANY["Anyone on the internet"]
    end
    subgraph AWS["AWS account 856359718185"]
        CF["CloudFront + ACM TLS"]
        S3[("Private S3 site bucket")]
        GW["API Gateway HTTP API"]
        API["cakesite-checkout Lambda"]
        WH["cakesite-webhook Lambda"]
        DATA[("SSM secrets, DynamoDB orders, SNS")]
    end
    ST["Stripe"]
    GH["GitHub Actions OIDC"]
    BR --> CF
    ANY --> CF
    CF -->|"OAC, SigV4"| S3
    CF -->|"/api/*, HTTPS"| GW
    GW --> API
    GW --> WH
    ST -->|"signed webhook"| CF
    API -->|"secret key"| ST
    WH --> DATA
    GH -->|"AssumeRoleWithWebIdentity"| AWS
```

| Boundary | What is trusted | What is not |
| --- | --- | --- |
| Browser to CloudFront | Nothing the browser sends. Prices, totals and delivery rules are recomputed server-side. | The basket in `localStorage`, every request body and query string. |
| CloudFront to S3 | Only this distribution may read objects (`AWS:SourceArn` condition in `infra/site.tf`). | Direct S3 access: the bucket blocks all public access. |
| CloudFront to API Gateway | HTTPS only, TLS 1.2 (`origin_protocol_policy = "https-only"`). | The API is not authenticated; every caller is treated as untrusted. |
| Stripe to webhook | Events whose signature verifies with the `whsec_` secret. | Any unsigned or altered request to `/api/stripe/webhook`. |
| Lambda to AWS services | Each Lambda role grants only the specific log group, SSM parameters, table and topic it uses, under a permissions boundary. | Roles assumed from anywhere other than the app's Lambda code (see [the workload boundary](#workload-permissions-boundary)). |
| GitHub to AWS | OIDC tokens for this repo's immutable subject: `main` pushes for deploy, same-repo PRs for plan. | Forks, Dependabot, other branches and other repos. |

## Threats and mitigations

| Threat | Mitigation | Where |
| --- | --- | --- |
| Price tampering | The checkout request carries only item ids, variant ids and quantities. The Lambda prices each line from the `catalog.json` bundled at build time and computes the delivery fee from the zone. Stripe gets `price_data` built by the server. | `lambda/checkout.ts`, `lambda/session.ts`, `src/lib/order-rules.ts` |
| Invalid or hostile input | Body capped at 20,000 bytes (413) before parsing; `JSON.parse` in a `try` (400); `validateOrder()` type-checks every field, allows at most 30 lines and 1 to 20 per line, rejects duplicates and unknown or unavailable items using `Object.hasOwn` (so keys like `__proto__` are not looked up on the prototype), checks postcode format and zone, date rules, notes length and the minimum order. | `lambda/checkout.ts`, `src/lib/order-rules.ts` |
| Malformed order lookups | `session_id` must match `^cs_(test\|live)_[A-Za-z0-9]{10,250}$` before Stripe is called, so the route cannot be used to fetch other kinds of Stripe object or inject path segments. | `lambda/order-summary.ts`, `lambda/order-api.ts` |
| Open redirect after checkout | The basket page only navigates to the API's `url` if it parses as `https:` on host `checkout.stripe.com` (`stripeCheckoutUrl()`); anything else shows an error. | `src/scripts/basket-page.ts` |
| Cross-site scripting | Browser scripts write all dynamic text with `textContent` or `document.createElement`, including item names that come back from Stripe on the success page. Astro escapes template expressions, and there is no `set:html` or `innerHTML` anywhere under `src/`. Menu Markdown is rendered as HTML, but it is authored in the repo, not by customers. | `src/scripts/basket-page.ts`, `src/scripts/order-summary.ts` |
| Webhook spoofing | Requests without a `stripe-signature` header get 400. The body is capped at 1 MB, then verified with `constructEventAsync()` over the exact bytes received (base64 bodies are decoded to a `Buffer`, never re-serialised). A failed check logs `webhook_bad_signature` and returns 400. | `lambda/webhook-handler.ts` |
| Replayed or duplicate events | Stripe delivers at least once and retries. Every step of `processEvent()` is safe to repeat: the order is created with a conditional put (`attribute_not_exists(orderId)`), a completed order with `processedAt` returns `duplicate`, and status updates require the order to exist. Inference: the Stripe library also rejects signatures with a timestamp older than its default tolerance of five minutes, which limits replay of captured requests. | `lambda/webhook.ts`, `lambda/dynamo-store.ts` |
| Test and live mix-ups | `loadStripeKey()` refuses a key whose prefix (`sk_`/`rk_` plus `test_` or `live_`) does not match `STRIPE_MODE`, so a test deploy cannot take real payments. The webhook ignores events whose `livemode` does not match, with a 200 so Stripe stops retrying. The webhook secret must start with `whsec_`. | `lambda/stripe-key.ts`, `lambda/webhook-handler.ts` |
| Personal data in the order summary | `OrderSummary` contains only items, totals, delivery date, payment status and the postcode district. Name, email, phone, address, full postcode, notes and the PaymentIntent id are excluded, and `tests/order-summary.test.ts` asserts this. Summaries stop being served 30 days after checkout. | `lambda/order-summary.ts` |
| Personal data in logs | Handlers log event names, Stripe event ids and `errorSummary()` (error type, code and message only), never request bodies. Log groups keep 14 days. | `lambda/http.ts`, `lambda/checkout.ts`, `infra/api.tf`, `infra/orders.tf` |
| Personal data in alerts | Alert emails do contain personal data: the customer's name, the checked and shipping postcodes, the delivery date and a link to the payment in the Stripe dashboard. They go by plain email to the `ALERT_EMAIL` address. | `lambda/webhook.ts`, `infra/orders.tf` |
| Personal data at rest | The orders table holds name, email, phone and shipping address for every order (see [Order record](primitives/order-record.md)). Only the webhook role can read or write items, and the plan role is explicitly denied. The table has no TTL, so records are kept until deleted by hand. | `lambda/order-record.ts`, `infra/orders.tf` |
| Leaked Stripe secrets | Both secrets are SSM SecureString parameters created outside Terraform, so they never appear in state or plan output. The `README.md` command reads the key with `read -rs` and refuses empty input. Lambda roles may call `ssm:GetParameter` only on the exact parameter ARNs they need (the API Lambda only on the secret key). Values are trimmed on load. `.env` is git-ignored. The deploy role has no SSM permissions. | `infra/variables.tf`, `infra/api.tf`, `infra/orders.tf`, `lambda/stripe-key.ts` |
| Direct access to site files | The S3 bucket blocks all public access, uses `BucketOwnerEnforced`, AES256 encryption, and a bucket policy that allows `s3:GetObject` only to `cloudfront.amazonaws.com` with `AWS:SourceArn` equal to this distribution, through an OAC that always signs with SigV4. | `infra/site.tf` |
| Eavesdropping | Viewers are redirected to HTTPS (`/api/*` is HTTPS only), with `minimum_protocol_version = "TLSv1.2_2021"` and SNI. CloudFront reaches API Gateway over HTTPS with TLS 1.2. The state bucket denies any request without TLS. | `infra/site.tf`, `infra/bootstrap/state.tf` |
| Browser-level attacks on static pages | The default behaviour attaches `Managed-SecurityHeadersPolicy`. Inference from AWS documentation: it adds `Strict-Transport-Security` (one year), `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: strict-origin-when-cross-origin` and `X-XSS-Protection`. It is not attached to the `/api/*` behaviour, so API responses carry only the headers the Lambda sets. | `infra/site.tf` |
| Floods and cost abuse | The `$default` stage throttles at burst 20 and 10 requests per second. Each checkout call creates a Stripe session, so the throttle also bounds how fast someone can create sessions. 5xx responses trigger the `cakesite-api-errors` alarm. | `infra/api.tf`, `infra/orders.tf` |

## CI/CD security

### GitHub OIDC and the two roles

The roles in `infra/bootstrap/github.tf` trust the existing GitHub OIDC provider, require `aud = sts.amazonaws.com`, and match `sub` exactly. The subject prefix is `repo:jonathangraye@71887682/cakesite@1441907430`, GitHub's immutable format with owner and repository ids, so a renamed, deleted or recreated repository with the same name cannot assume the roles (comment in `infra/bootstrap/variables.tf`).

| Role | `sub` must equal | Used by |
| --- | --- | --- |
| `github-cakesite-deploy` | `<prefix>:ref:refs/heads/main` | `deploy` job on pushes to `main` and dispatches from `main` |
| `github-cakesite-plan` | `<prefix>:pull_request` | `plan` job on same-repo PRs |

The `plan` job is skipped for fork PRs and Dependabot PRs (`.github/workflows/ci.yml`), so they never request a token or see `ALERT_EMAIL`. Sessions last at most one hour.

Inference: a PR from a branch in this repo can edit the workflow file, and its token would still carry the `pull_request` subject. The plan role's protection therefore comes from its permissions, not from the workflow steps. Anyone who can push a branch can run arbitrary commands with the plan role, and anyone who can push to `main` controls the deploy role. No branch protection settings are visible in the repo.

### Plan role

`github-cakesite-plan` has AWS `ReadOnlyAccess`, read access to the state bucket (`s3:GetObject`, `s3:ListBucket`), and two explicit denies from the `github-cakesite-plan` policy:

- `DenySecretsAndCustomerData` on all resources: `ssm:GetParameter*`, `secretsmanager:GetSecretValue`, `kms:Decrypt`; `dynamodb:GetItem`, `BatchGetItem`, `Query`, `Scan`, `PartiQLSelect`, `GetRecords`, `GetShardIterator`, `ExportTableToPointInTime`; `logs:GetLogEvents`, `FilterLogEvents`, `StartQuery`, `GetQueryResults`, `StartLiveTail`; and `lambda:GetFunction`.
- `DenyOtherBucketObjects`: `s3:GetObject*` on every object except those in the state bucket and the site bucket. This keeps it out of other sites' buckets in the same account.

It cannot write anything, which is why the plan runs with `-lock=false`. It can read Terraform state. Inference: state stores sensitive values in plain text, so the alert email address (marked `sensitive` only to hide it from plan output) is readable through state. The Stripe secrets are not in state.

### Deploy role

`github-cakesite-deploy` has two policies, `github-cakesite-deploy-site` and `github-cakesite-deploy-app`. Notable limits:

- **State**: list, get, put and delete objects in the state bucket only.
- **Site**: `s3:*` on the `cakesite-site-<account id>` bucket only.
- **CloudFront**: `cloudfront:*` only on distribution `E1R1HKLBFXWJDX`, OAC `E1DK2LZL4HIAX0` and functions named `cakesite-*`, plus read-only calls everywhere. The account hosts other sites, so the role cannot touch their distributions.
- **ACM**: `acm:*` only on the one certificate ARN; `RequestCertificate` and `ListCertificates` anywhere.
- **Route 53**: record changes in the `graye.co.uk` zone only for names in `site_domains` and their subdomains (`ForAllValues:StringLike` on normalised record names).
- **Lambda, logs, SNS, alarms**: only resources named `cakesite-*`.
- **IAM**: create roles and put role policies only for `cakesite-*` roles and only with `iam:PermissionsBoundary` equal to `cakesite-workload-boundary`. `iam:PassRole` only to `lambda.amazonaws.com`. It cannot create managed policies or change its own role.
- **DynamoDB**: control-plane actions on `cakesite-*` tables with no `DeleteTable` (comment: order history must survive a compromised or mistaken deploy). It has no item-level permissions. The table also has deletion protection and `prevent_destroy`.
- **No SSM**: the pipeline cannot read the Stripe secrets.

### Workload permissions boundary

`cakesite-workload-boundary` in `infra/bootstrap/boundary.tf` is the ceiling for every role the deploy role creates. It allows only log writes to `/aws/lambda/cakesite-*`, `ssm:GetParameter` on `/cakesite/*`, item reads and writes plus `Query` on `cakesite-*` tables and their indexes, and `sns:Publish` on `cakesite-*` topics. The SSM, DynamoDB and SNS statements also require `lambda:SourceFunctionArn` to match a `cakesite-*` function. The file's comment explains why: the deploy role can change who may assume these roles, and the condition key is only present when the call comes from the app's own Lambda code, so a role assumed through a backdoor trust policy cannot read secrets or orders, or send alerts.

### Other pipeline settings

- `alert_email` is `sensitive = true` in `infra/variables.tf` because Actions run output is public on this repo, and CI passes it from the `ALERT_EMAIL` secret, not a variable.
- The workflow's default permissions are `contents: read`; only the two AWS jobs add `id-token: write`.
- `.github/dependabot.yml` checks npm (minor and patch grouped), GitHub Actions and Terraform providers in `infra` and `infra/bootstrap` weekly.

## Known gaps and accepted risks

| Gap | Detail |
| --- | --- |
| One throttle for everyone | The stage throttle (burst 20 and rate 10 on each route) is the only rate limit. There is no WAF, no per-IP limit and no CAPTCHA, so one client can use up the checkout route's allowance and block real customers. Flooding the webhook route the same way would delay real Stripe events until Stripe retries them. |
| Direct API endpoint | Inference: the HTTP API does not set `disable_execute_api_endpoint`, so its `execute-api` URL (the `api_endpoint` output) is reachable without CloudFront. CloudFront adds no protection for `/api/*` today, so this changes little, but any future CloudFront-level control could be bypassed. |
| Actions pinned by tag | `actions/checkout@v7`, `actions/setup-node@v7`, `hashicorp/setup-terraform@v4` and `aws-actions/configure-aws-credentials@v6` are referenced by tag, not commit SHA. A moved tag would run new code with access to the AWS roles. |
| No Content-Security-Policy | Inference: `Managed-SecurityHeadersPolicy` does not set a CSP, and the repo defines no custom headers policy, so an injected script would not be blocked by the browser. |
| No headers on API responses | The security headers policy is not attached to `/api/*`. |
| Order summary by URL | Anyone with a success page URL can load its summary for 30 days. It contains no personal data, only items, totals, date and postcode district. |
| Personal data retention | Orders in DynamoDB have no expiry. Alert emails with customer names sit in the recipient's mailbox. There is no privacy policy page yet (`README.md` checklist). |
| Broad API Gateway grant | Inference: the deploy role's `HttpApi` statement allows `GET`, `POST`, `PUT`, `PATCH` and `DELETE` on every `/apis/*` path in the region, including APIs that are not part of cakesite, so it could change other HTTP APIs in the account. |
| Compromised deploy | The deploy role can ship any code to the `cakesite-*` Lambdas, and that code runs with the Lambda roles' access to secrets and orders. The boundary limits the blast radius but cannot prevent this. Branch protection on `main` is the main defence and is outside the repo. |
| Placeholder zones | The delivery zones in `src/data/delivery.json` are `XX1` to `XX4` placeholders, so real postcodes are rejected until they are replaced. |

## Key source files

| File | Purpose |
| --- | --- |
| `lambda/checkout.ts`, `src/lib/order-rules.ts` | Body limit, parsing and server-side validation and pricing |
| `lambda/order-summary.ts`, `lambda/order-api.ts` | Session id pattern, privacy-safe summary, 30-day window |
| `lambda/webhook-handler.ts`, `lambda/webhook.ts` | Signature check, mode check, idempotent processing, alert text |
| `lambda/stripe-key.ts` | Key and secret loading, mode and prefix checks |
| `lambda/http.ts` | Response headers and log-safe errors |
| `src/scripts/basket-page.ts` | Redirect allow-list, DOM writes |
| `infra/site.tf` | Private bucket, OAC, TLS, security headers |
| `infra/api.tf`, `infra/orders.tf` | Lambda roles, throttling, alerts |
| `infra/bootstrap/github.tf` | OIDC trust, deploy and plan role policies |
| `infra/bootstrap/boundary.tf` | Workload permissions boundary |
| `.github/workflows/ci.yml`, `.github/dependabot.yml` | Pipeline conditions and dependency updates |
