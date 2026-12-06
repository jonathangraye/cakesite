# Infrastructure

Active contributors: jonathangraye

All of cakesite's AWS resources are defined in two Terraform stacks: the main stack in `infra/`, which CI applies on every deploy, and the bootstrap stack in `infra/bootstrap/`, which holds the things CI itself depends on and is applied from a laptop. This page lists what each file creates, how the resources connect and what to watch for when changing them.

## Purpose

The main stack serves the site and runs the API: a private S3 bucket behind CloudFront, an ACM certificate and Route 53 records for `cake.graye.co.uk`, an API Gateway HTTP API with two Lambdas, a DynamoDB table, an SNS topic and an alarm. The bootstrap stack creates the Terraform state bucket, the IAM roles GitHub Actions assumes, and the permissions boundary every application role must carry. Keeping them apart means the pipeline can never change its own permissions.

## Directory layout

```
infra/
  versions.tf               Terraform and provider versions, default tags, us-east-1 alias
  backend.tf                S3 state backend (key cakesite/main.tfstate)
  variables.tf              project, region, domain, Stripe mode and parameters, alert email
  outputs.tf                URLs, bucket, distribution, table and topic names
  site.tf                   S3 site bucket, OAC, CloudFront Function, distribution
  dns.tf                    ACM certificate, DNS validation, A/AAAA alias records
  api.tf                    API Lambda, HTTP API, routes, stage
  orders.tf                 DynamoDB table, SNS topic, alarm, webhook Lambda and route
  terraform.tfvars.example  commented overrides
  functions/
    index-rewrite.js        CloudFront Function for directory URLs
  bootstrap/
    main.tf                 provider and locals
    backend.tf              S3 state backend (key cakesite/bootstrap.tfstate)
    state.tf                state bucket
    github.tf               OIDC trust, deploy and plan roles and policies
    boundary.tf             cakesite-workload-boundary
    variables.tf            repo, OIDC subject, domains, pinned resource IDs
    outputs.tf              bucket, role and boundary ARNs
```

`infra/.build/` (Lambda zips) and `infra/terraform.tfvars` are git-ignored.

## Key abstractions

| Name | File | Description |
| --- | --- | --- |
| `aws_cloudfront_distribution.site` | `infra/site.tf` | The only public entry point. S3 origin by default, API Gateway origin for `/api/*`. |
| `aws_apigatewayv2_api.checkout` | `infra/api.tf` | HTTP API `cakesite-checkout` that carries all three API routes. |
| `aws_lambda_function.checkout`, `.webhook` | `infra/api.tf`, `infra/orders.tf` | The two functions. See [API Lambda](api-lambda.md) and [Webhook Lambda](webhook-lambda.md). |
| `aws_dynamodb_table.orders` | `infra/orders.tf` | `cakesite-orders`, protected against deletion three ways. |
| `local.workload_boundary_arn` | `infra/api.tf` | The ARN of the boundary created by bootstrap, attached to both Lambda roles. |
| `aws_iam_role.deploy`, `.plan` | `infra/bootstrap/github.tf` | `github-cakesite-deploy` (pushes to `main`) and `github-cakesite-plan` (pull requests). |
| `aws_iam_policy.workload_boundary` | `infra/bootstrap/boundary.tf` | `cakesite-workload-boundary`, the ceiling for any role the pipeline creates. |
| `aws_s3_bucket.state` | `infra/bootstrap/state.tf` | `cakesite-tfstate-<account id>`, holding both stacks' state. |

## How it works

### Request path

```mermaid
graph TD
    R53["Route 53<br/>A + AAAA alias"] -->|cake.graye.co.uk| CF["CloudFront distribution"]
    ACM["ACM certificate<br/>us-east-1"] -->|TLS| CF
    CFF["index-rewrite<br/>CloudFront Function"] -->|viewer-request| CF
    CF -->|"default, via OAC"| S3[("S3 site bucket")]
    CF -->|"/api/*, no cache"| APIGW["API Gateway HTTP API<br/>$default stage"]
    APIGW -->|"POST /api/checkout<br/>GET /api/order"| CHK["cakesite-checkout"]
    APIGW -->|"POST /api/stripe/webhook"| WH["cakesite-webhook"]
    CHK -->|GetParameter| SSM[("SSM /cakesite/*")]
    WH -->|GetParameter| SSM
    WH -->|Get/Put/UpdateItem| DDB[("DynamoDB cakesite-orders")]
    WH -->|Publish| SNS["SNS cakesite-alerts"]
    ALARM["CloudWatch alarm<br/>cakesite-api-errors"] -->|"5xx >= 1"| SNS
    SNS -->|email| INBOX["alert_email"]
```

Terraform does not create the SSM parameters. They are created by hand so the Stripe secrets never enter state, and Terraform only knows their names.

### Main stack resources

**`infra/versions.tf`, `infra/backend.tf`**

| Resource | Notes |
| --- | --- |
| `terraform` block | Terraform `>= 1.10.0`, `hashicorp/aws ~> 6.0`, `hashicorp/archive ~> 2.7`. |
| `provider "aws"` | Region `var.aws_region` (default `eu-west-2`). Default tags `Project = var.project`, `ManagedBy = "terraform"`. |
| `provider "aws"` alias `us_east_1` | Same tags. Used only for the ACM certificate, because CloudFront only accepts certificates from us-east-1. |
| `data.aws_caller_identity.current` | Account id for ARNs and the site bucket name. |
| `backend "s3"` | Bucket `cakesite-tfstate-856359718185`, key `cakesite/main.tfstate`, `eu-west-2`, `encrypt = true`, `use_lockfile = true`. |

`use_lockfile` uses an S3 lock object instead of a DynamoDB lock table, which is why Terraform 1.10 is the minimum.

**`infra/site.tf`**

| Resource | Notes |
| --- | --- |
| `aws_s3_bucket.site` | `cakesite-site-<account id>`, `force_destroy = true` because its contents are rebuilt on every deploy. |
| `aws_s3_bucket_public_access_block.site` | All four public access blocks on. |
| `aws_s3_bucket_ownership_controls.site` | `BucketOwnerEnforced` (ACLs off). |
| `aws_s3_bucket_server_side_encryption_configuration.site` | AES256. |
| `aws_cloudfront_origin_access_control.site` | S3 OAC, always signs with SigV4. |
| `aws_s3_bucket_policy.site` | `s3:GetObject` for `cloudfront.amazonaws.com` only when `AWS:SourceArn` is this distribution. |
| `aws_cloudfront_function.index_rewrite` | `cloudfront-js-2.0`, code from `infra/functions/index-rewrite.js`. |
| Data sources | Managed policies `Managed-CachingOptimized`, `Managed-CachingDisabled`, `Managed-AllViewerExceptHostHeader`, `Managed-SecurityHeadersPolicy`. |
| `aws_cloudfront_distribution.site` | Alias `var.domain_name`, `default_root_object = "index.html"`, `http2and3`, IPv6, `PriceClass_100`, TLS 1.2 (2021) with SNI. |

The distribution has two behaviours. The default sends `GET` and `HEAD` to S3 with redirect-to-HTTPS, compression, caching optimised, the security headers policy and the index rewrite function on viewer request. The `/api/*` behaviour sends all methods to the API Gateway origin over HTTPS only (TLS 1.2), with caching disabled and every viewer header except `Host` forwarded. Both 403 and 404 from either origin become a 404 with `/404.html`, cached for 60 seconds; S3 returns 403 for missing keys because the bucket is not listable. That rule is why the Lambdas never return 403 or 404 (see [Patterns and conventions](../how-to-contribute/patterns-and-conventions.md)).

`infra/functions/index-rewrite.js` appends `index.html` to a URI ending in `/`, and `/index.html` to a URI whose last segment has no dot. So `/menu` and `/menu/` both serve `/menu/index.html`, and `/catalog.json` is left alone.

**`infra/dns.tf`**

| Resource | Notes |
| --- | --- |
| `data.aws_route53_zone.main` | The existing public zone `graye.co.uk`. Terraform does not create it. |
| `aws_acm_certificate.site` | In us-east-1, DNS validation, `create_before_destroy`. |
| `aws_route53_record.cert_validation` | One record per validation option, TTL 60, `allow_overwrite`. |
| `aws_acm_certificate_validation.site` | Waits for validation. The distribution uses its `certificate_arn`. |
| `aws_route53_record.site` | `A` and `AAAA` alias records to the distribution. |

**`infra/api.tf`** creates the API Lambda's role, policy, log group, function, the HTTP API, its integration, the `POST /api/checkout` and `GET /api/order` routes, the `$default` stage (burst 20, rate 10) and the invoke permission. Details are on [API Lambda](api-lambda.md).

**`infra/orders.tf`**

| Resource | Notes |
| --- | --- |
| `aws_dynamodb_table.orders` | `cakesite-orders`, `PAY_PER_REQUEST`, hash key `orderId`. GSI `byDeliveryDate` (hash `deliveryDate`, range `createdAt`, projection `ALL`). Point-in-time recovery on, `deletion_protection_enabled`, and `prevent_destroy`. |
| `aws_sns_topic.alerts` | `cakesite-alerts`. |
| `aws_sns_topic_policy.alerts` | Lets `cloudwatch.amazonaws.com` publish, limited to this account and alarms named `cakesite-*`. |
| `aws_sns_topic_subscription.alert_email` | Email subscription, created only when `alert_email` is not empty. AWS sends a confirmation link first. |
| `aws_cloudwatch_metric_alarm.api_errors` | `cakesite-api-errors`: `AWS/ApiGateway` `5xx` sum `>= 1` over one 300-second period, missing data not breaching, alarm and OK actions to the topic. |
| Webhook role, policy, log group, zip, function | See [Webhook Lambda](webhook-lambda.md). |
| `aws_apigatewayv2_integration.webhook`, `aws_apigatewayv2_route.webhook`, `aws_lambda_permission.webhook_api_gateway` | `POST /api/stripe/webhook` on the shared API. |

The table and its index are described on [Data models](../reference/data-models.md). The alarm and alerts are covered on [How to monitor](../how-to-monitor.md).

### Main stack variables

| Variable | Default | Notes |
| --- | --- | --- |
| `project` | `cakesite` | Name prefix for every resource. |
| `aws_region` | `eu-west-2` | Region for everything except the certificate. |
| `hosted_zone_name` | `graye.co.uk` | Existing public Route 53 zone. |
| `domain_name` | `cake.graye.co.uk` | Must be inside `hosted_zone_name`. |
| `stripe_mode` | `test` | Validated to `test` or `live`. Passed to both Lambdas as `STRIPE_MODE`. |
| `stripe_secret_param_name` | `/cakesite/stripe_secret_key` | SSM SecureString created outside Terraform. |
| `stripe_webhook_secret_param_name` | `/cakesite/stripe_webhook_secret` | SSM SecureString created outside Terraform. |
| `alert_email` | `""` | `sensitive = true` to keep it out of public plan output; validated as an email address or empty. CI passes it as `TF_VAR_alert_email` from the `ALERT_EMAIL` secret in `.github/workflows/ci.yml` (the variable's description says repo variable). |

AWS credentials come from the environment (`AWS_PROFILE` locally, OIDC in GitHub Actions). Overrides can go in `infra/terraform.tfvars`, starting from `infra/terraform.tfvars.example`. Every variable and secret is listed on [Configuration](../reference/configuration.md).

### Main stack outputs

| Output | Value |
| --- | --- |
| `site_url` | `https://${var.domain_name}` |
| `site_bucket` | Site bucket name, used by the deploy script for `aws s3 sync` |
| `distribution_id` | CloudFront distribution id, used for the invalidation |
| `api_endpoint` | API Gateway endpoint (the direct URL, bypassing CloudFront) |
| `stripe_secret_param_name` | The SSM parameter name |
| `webhook_url` | `https://${var.domain_name}/api/stripe/webhook`, to register in Stripe |
| `orders_table` | DynamoDB table name |
| `alert_topic_arn` | SNS topic ARN |

### Bootstrap stack resources

```mermaid
graph LR
    GH["GitHub Actions<br/>OIDC token"] -->|"sub = ...:ref:refs/heads/main"| DEP["github-cakesite-deploy"]
    GH -->|"sub = ...:pull_request"| PLAN["github-cakesite-plan"]
    DEP -->|read/write| STATE[("cakesite-tfstate bucket")]
    PLAN -->|read| STATE
    DEP -->|"CreateRole only with boundary"| ROLES["cakesite-* Lambda roles"]
    BND["cakesite-workload-boundary"] -->|caps| ROLES
    DEP -->|"apply main stack"| MAIN["infra/ resources"]
```

| File | Resources |
| --- | --- |
| `infra/bootstrap/main.tf` | Terraform `>= 1.10.0`, `aws ~> 6.0`, provider in `var.aws_region` with default tags `Project` and `ManagedBy = "terraform-bootstrap"`; `aws_caller_identity`; locals `account_id` and `region`. |
| `infra/bootstrap/backend.tf` | Same bucket as the main stack, key `cakesite/bootstrap.tfstate`, `use_lockfile = true`. |
| `infra/bootstrap/state.tf` | `aws_s3_bucket.state` with `prevent_destroy`; versioning; AES256 encryption; public access block; `BucketOwnerEnforced`; lifecycle rule expiring noncurrent versions after 90 days; bucket policy denying all `s3:*` without TLS. |
| `infra/bootstrap/github.tf` | Data sources for the existing GitHub OIDC provider (`token.actions.githubusercontent.com`) and the Route 53 zone; trust documents `deploy_trust` and `plan_trust`; policies `github-cakesite-deploy-site`, `github-cakesite-deploy-app` and `github-cakesite-plan`; roles `github-cakesite-deploy` and `github-cakesite-plan` (one-hour sessions); attachments, including AWS `ReadOnlyAccess` on the plan role. |
| `infra/bootstrap/boundary.tf` | `aws_iam_policy.workload_boundary` (`cakesite-workload-boundary`): log writes, `ssm:GetParameter` on `/cakesite/*`, DynamoDB item actions and `Query` on `cakesite-*` tables and indexes, and `sns:Publish` on `cakesite-*` topics. The last three require `lambda:SourceFunctionArn` to match a `cakesite-*` function. |

The OIDC provider itself is a data source, so it must already exist in the account. Both trust policies require `aud = sts.amazonaws.com` and a `sub` built from `github_sub_prefix`, which uses GitHub's immutable `owner@id/repo@id` form.

The deploy role's two policies split the work. `deploy_site` covers state access, the site bucket, CloudFront, ACM and Route 53 changes limited to the record names in `site_domains` and their subdomains. `deploy_app` covers `cakesite-*` Lambda functions, HTTP APIs, IAM roles (create and put-policy only with the boundary attached, pass-role only to Lambda), log groups, DynamoDB control-plane actions without `DeleteTable`, SNS topics and CloudWatch alarms. The deploy role has no SSM permissions, so the pipeline cannot read the Stripe secrets. The plan role gets `ReadOnlyAccess` plus explicit denies on secrets, order data, log contents, `lambda:GetFunction` and objects in other buckets. [Security](../security.md) explains the reasoning behind each limit.

### Bootstrap variables and outputs

| Variable | Default | Notes |
| --- | --- | --- |
| `project` | `cakesite` | Name prefix. |
| `aws_region` | `eu-west-2` | |
| `github_repo` | `jonathangraye/cakesite` | Used in role descriptions. |
| `github_sub_prefix` | `repo:jonathangraye@71887682/cakesite@1441907430` | OIDC subject prefix. Check with `gh api repos/OWNER/REPO/actions/oidc/customization/sub`. |
| `hosted_zone_name` | `graye.co.uk` | |
| `site_domains` | `["cake.graye.co.uk"]` | Record names the deploy role may change, plus `*.` subdomains for ACM validation. |
| `cloudfront_distribution_id` | `E1R1HKLBFXWJDX` | The only distribution the deploy role may manage. |
| `cloudfront_oac_id` | `E1DK2LZL4HIAX0` | The only OAC the deploy role may manage. |
| `certificate_arn` | `arn:aws:acm:us-east-1:856359718185:certificate/dced18a1-51f4-4d46-b6f3-8439d270ebf1` | The only certificate the deploy role may manage. |

| Output | Value |
| --- | --- |
| `state_bucket` | State bucket name |
| `deploy_role_arn` | ARN for the deploy job's `role-to-assume` |
| `plan_role_arn` | ARN for the plan job |
| `workload_boundary_arn` | Boundary ARN, which the main stack rebuilds itself in `local.workload_boundary_arn` |

### The two-stack split

| | Main stack (`infra/`) | Bootstrap stack (`infra/bootstrap/`) |
| --- | --- | --- |
| Applied by | GitHub Actions deploy job, through `scripts/deploy.sh` | You, from a laptop with admin credentials |
| When | Every push to `main` | Only when roles, the boundary, the state bucket or pinned IDs change |
| Checked in CI | `fmt -check`, `validate`, PR `plan` | `fmt -check`, `validate` only |
| State key | `cakesite/main.tfstate` | `cakesite/bootstrap.tfstate` |

The deploy role cannot create IAM policies or change its own trust, so anything in `infra/bootstrap/` has to be applied by hand: `terraform -chdir=infra/bootstrap apply`. The main stack depends on bootstrap in two ways. It names the boundary by ARN in `local.workload_boundary_arn`, and the deploy role it runs as only allows the resources bootstrap lists. Apply bootstrap first whenever both change. The CI jobs and the deploy script are described on [Deployment](../deployment.md).

The bootstrap backend points at the state bucket that bootstrap creates. A first-ever setup would need local state until the bucket exists, then a `terraform init -migrate-state`. The repo does not document this step, so treat it as an inference.

### Pinned CloudFront and ACM IDs

The account hosts other sites, so `deploy_site` grants `cloudfront:*` only on the distribution `E1R1HKLBFXWJDX`, the OAC `E1DK2LZL4HIAX0` and `cakesite-*` functions, and `acm:*` only on the one certificate ARN. Creating a new distribution, OAC or certificate is outside those grants (except `acm:RequestCertificate`, which is allowed on `*`, but later calls on the new ARN are not).

If a change would replace one of these resources (for example changing `domain_name`, which forces a new certificate), a CI deploy will fail partway. The comment in `infra/bootstrap/variables.tf` gives the fix: apply bootstrap from your Mac with the new ID first, finding it with `terraform -chdir=infra state show`. One way to do that is to create the replacement with admin credentials (running the main stack apply locally), reading the new ID from state, updating the bootstrap variable and applying bootstrap, then let CI continue. The repo does not spell out these steps beyond the comment. Run `terraform plan` before any such change and look for `must be replaced` on these three resources.

Other safeguards against data loss: the orders table has deletion protection, `prevent_destroy` and point-in-time recovery, and the deploy role has no `dynamodb:DeleteTable`. The state bucket has `prevent_destroy` and versioning.

## Integration points

- **Build output.** `data.archive_file` zips `lambda/dist/api` and `lambda/dist/webhook`, so `npm run build` must run before `plan` or `apply`.
- **Deploy script.** `scripts/deploy.sh` reads the `site_bucket` and `distribution_id` outputs to sync `dist/` and invalidate the cache. See [Deployment](../deployment.md).
- **Stripe.** Register the `webhook_url` output as the endpoint, and put the keys in the SSM parameters named by the variables.
- **GitHub.** The OIDC provider, repository id and branch name in the trust policies decide which workflow runs can reach AWS. See [Security](../security.md).

## Entry points for modification

For new application resources, add them to the main stack with a `${var.project}-` name prefix so the deploy role's resource patterns match, and check that `infra/bootstrap/github.tf` grants the actions Terraform needs; if it does not, update and apply bootstrap first. Any new IAM role must set `permissions_boundary = local.workload_boundary_arn`, and anything the Lambda needs at runtime must also be allowed by `infra/bootstrap/boundary.tf`. Run `terraform fmt` on both stacks, because CI fails on unformatted files.

## Key source files

| File | Purpose |
| --- | --- |
| `infra/versions.tf` | Versions, providers, default tags |
| `infra/backend.tf` | Main stack state backend |
| `infra/variables.tf` | Main stack inputs |
| `infra/outputs.tf` | Values for the deploy script and Stripe setup |
| `infra/site.tf` | S3, OAC, CloudFront Function, distribution |
| `infra/dns.tf` | Certificate, validation and alias records |
| `infra/api.tf` | API Lambda and HTTP API |
| `infra/orders.tf` | Orders table, alerts, alarm, webhook Lambda |
| `infra/functions/index-rewrite.js` | Directory URL rewrite |
| `infra/bootstrap/main.tf` | Bootstrap provider and locals |
| `infra/bootstrap/state.tf` | State bucket |
| `infra/bootstrap/github.tf` | OIDC trust, deploy and plan roles |
| `infra/bootstrap/boundary.tf` | Workload permissions boundary |
| `infra/bootstrap/variables.tf` | Repo identity and pinned resource IDs |
