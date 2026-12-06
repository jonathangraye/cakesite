# How to monitor

cakesite has two Lambda log groups, one CloudWatch alarm on API server errors and an SNS topic that emails alerts. There is no tracing, no dashboard and no metric beyond the alarm, so most monitoring means reading alert emails, tailing logs and checking the Stripe dashboard.

```mermaid
graph LR
    CHK["cakesite-checkout"] -->|logs| LG1["/aws/lambda/cakesite-checkout"]
    WH["cakesite-webhook"] -->|logs| LG2["/aws/lambda/cakesite-webhook"]
    APIGW["API Gateway<br/>cakesite-checkout HTTP API"] -->|5xx metric| ALARM["cakesite-api-errors"]
    ALARM -->|ALARM and OK| SNS["SNS cakesite-alerts"]
    WH -->|mismatch and failed-payment alerts| SNS
    SNS -->|email, once confirmed| INBOX["alert_email inbox"]
    STRIPE["Stripe"] -->|receipts, seller notifications, delivery log| INBOX
```

## Logging

### Log groups

Both log groups are created by Terraform with 14-day retention, and both functions use the `Text` log format (`logging_config` blocks in `infra/api.tf` and `infra/orders.tf`).

| Log group | Function | Defined in |
| --- | --- | --- |
| `/aws/lambda/cakesite-checkout` | API Lambda (`POST /api/checkout`, `GET /api/order`) | `infra/api.tf` |
| `/aws/lambda/cakesite-webhook` | Stripe webhook Lambda (`POST /api/stripe/webhook`) | `infra/orders.tf` |

Each function's IAM policy allows `logs:CreateLogStream` and `logs:PutLogEvents` only on its own group. With the `Text` format, the Node runtime prefixes each `console` line with a timestamp, the request id and the level (`INFO`, `WARN` or `ERROR`), and Lambda adds its own `START`, `END` and `REPORT` lines. The `REPORT` line, with duration and memory used, is the only performance data the project keeps.

API Gateway access logging is not configured: the `$default` stage in `infra/api.tf` has no `access_log_settings`.

### Log events

Every application log line starts with a short event name. This is the full list from `lambda/`:

| Event | Level | Log group | Logged with | Meaning |
| --- | --- | --- | --- | --- |
| `checkout_failed: SITE_URL is not set` | error | checkout | nothing else | The `SITE_URL` environment variable is missing. Terraform always sets it, so this points to a broken deploy or local setup. The customer gets a 500. (`lambda/checkout.ts`) |
| `checkout_failed:` | error | checkout | `errorSummary(err)` | Creating the Stripe Checkout Session failed: a Stripe API error, a bad or missing key, an SSM read failure, or a session without a URL. The customer gets a 500. (`lambda/checkout.ts`) |
| `order_summary_failed:` | error | checkout | `errorSummary(err)` | The success page's `GET /api/order` failed for a reason other than an unknown session (`resource_missing` returns 422 and is not logged). The customer sees "We couldn't load your order details." (`lambda/order-api.ts`) |
| `webhook_bad_signature` | warn | webhook | nothing else | The Stripe signature check failed. An occasional one from a stray request is harmless (requests with no `stripe-signature` header at all, like the CI smoke test's, get a 400 without being logged). A run of these after changing the signing secret means SSM and Stripe disagree. Returns 400. (`lambda/webhook-handler.ts`) |
| `webhook_wrong_mode` | warn | webhook | event id | A correctly signed event whose `livemode` does not match `STRIPE_MODE`. It is acknowledged with 200 and ignored. (`lambda/webhook-handler.ts`) |
| `webhook_ok` | info | webhook | event type, event id, result | The event was processed. The result is `stored`, `resumed`, `duplicate`, `updated` or `ignored` (see [Order recording](features/order-recording.md)). (`lambda/webhook-handler.ts`) |
| `webhook_failed` | error | webhook | event type, event id, `errorSummary(err)` | Processing threw, so the handler returned 500 and Stripe will retry. Causes include DynamoDB or SNS errors, a Stripe API error, missing `ORDERS_TABLE` or `ALERT_TOPIC_ARN`, or an async payment event for an order that is not stored yet. (`lambda/webhook-handler.ts`) |

Two more lines come from `lambda/dev-adapters.ts` and only appear when running locally with `npm run dev:api`: `[dev] order stored <orderId> <addressCheck> <n> items` and `[dev] alert: <subject>` followed by the message.

`errorSummary()` in `lambda/http.ts` produces the error's type (or name), code and message, and nothing else.

### What is deliberately not logged

- Request bodies. The comment in `lambda/checkout.ts` says why: "order details include the customer's postcode and notes."
- Customer names, emails, phone numbers and addresses. These reach the webhook Lambda but are only written to DynamoDB.
- Checkout Session ids on the order summary path. `order_summary_failed` logs only the error.
- Successful checkouts and successful order summaries. Only failures are logged on the API Lambda, so the checkout log group is normally quiet apart from Lambda's own lines.
- Anything about a request that fails the signature check, since its content cannot be trusted.

The conventions behind this are on [Patterns and conventions](how-to-contribute/patterns-and-conventions.md) and [Security](security.md).

### Reading logs

Tail the webhook log for the last hour and keep following:

```sh
aws logs tail /aws/lambda/cakesite-webhook --since 1h --follow --profile default --region eu-west-2
```

Use `/aws/lambda/cakesite-checkout` for the API Lambda. To show only failures, add `--filter-pattern webhook_failed` (or `checkout_failed`). In the console, CloudWatch Logs Insights works on the same groups, for example:

```
fields @timestamp, @message
| filter @message like /webhook_failed|checkout_failed|order_summary_failed/
| sort @timestamp desc
```

Logs are kept for 14 days, so anything older is only in Stripe. [Debugging](how-to-contribute/debugging.md) covers what to do once you have found an error.

## Metrics

The project defines one alarm, `cakesite-api-errors`, in `infra/orders.tf`:

| Setting | Value |
| --- | --- |
| Metric | `AWS/ApiGateway` `5xx`, dimension `ApiId` = the `cakesite-checkout` HTTP API |
| Statistic and period | `Sum` over 300 seconds |
| Threshold | `>= 1` for 1 evaluation period |
| Missing data | `notBreaching` |
| Actions | `alarm_actions` and `ok_actions` both publish to `cakesite-alerts` |

The HTTP API carries all three routes, so a single 500 from checkout, the order summary or the webhook sets it off within five minutes, and you get a second email when it returns to OK. Its description tells the reader to check both log groups and notes that Stripe retries failed webhooks for 3 days. A Lambda that crashes or times out also appears to surface as a 5xx at API Gateway, so the alarm likely catches those too, but there is no alarm on the Lambda metrics themselves.

Nothing else is measured on purpose. CloudWatch still collects the default Lambda, API Gateway and DynamoDB metrics, which you can look at in the console, but no alarm watches them.

## Alerting

### The SNS topic

`infra/orders.tf` creates the `cakesite-alerts` topic and a topic policy that lets `cloudwatch.amazonaws.com` publish, but only when `aws:SourceAccount` is this account and `aws:SourceArn` matches an alarm named `cakesite-*` in `eu-west-2`. The webhook Lambda publishes through its own IAM policy (`sns:Publish` on the topic), which the workload boundary in `infra/bootstrap/boundary.tf` also allows.

The email subscription exists only when `alert_email` is not empty (`count = var.alert_email == "" ? 0 : 1`). In CI, `alert_email` comes from the `ALERT_EMAIL` GitHub Actions secret through `TF_VAR_alert_email` in `.github/workflows/ci.yml`. The variable's description in `infra/variables.tf` calls it a "repo variable", but the workflow and `README.md` use a secret. After the first apply, AWS emails a confirmation link, and no alerts arrive until it is clicked (comment in `infra/orders.tf`, and `README.md`). An unconfirmed subscription shows as `PendingConfirmation` in the SNS console.

### Alert types

| Alert | Sent by | Subject | Body |
| --- | --- | --- | --- |
| Address mismatch | `mismatchAlert()` in `lambda/webhook.ts`, on `checkout.session.completed` when `addressCheck` is `mismatch` | `cakesite: check the delivery address for order ending <last 8 of session id>` | See below |
| Failed delayed payment | `failedAlert()` in `lambda/webhook.ts`, on `checkout.session.async_payment_failed` | `cakesite: payment failed for order ending <last 8>` | See below |
| API server errors | CloudWatch alarm `cakesite-api-errors` | AWS's standard alarm notification, for both ALARM and OK | The alarm description plus AWS's state details |

The mismatch alert body:

```
A paid order's delivery address is in a different delivery zone from the postcode the customer checked.

Order: ending <last 8>
Delivery date: <formatted date>
Postcode checked on the site: <postcode> (<zone name or "outside the delivery area">), or "no valid postcode"
Postcode on the delivery address: <same format>
Customer: <name or "unknown">

Open the payment in Stripe: <dashboard link>
Contact the customer before baking, and refund if you can't deliver.
```

The failed-payment alert body:

```
A delayed payment for this order failed, so it has not been paid.

Order: ending <last 8>
Delivery date: <formatted date>
Customer: <name or "unknown">

Open it in Stripe: <dashboard link>
Don't bake this order unless the customer pays another way.
```

The dashboard link is `https://dashboard.stripe.com/payments/<PaymentIntent id>`, with `/test` after the host for test-mode orders, or the Checkout Sessions list if there is no PaymentIntent. Neither alert includes the customer's email, phone or street address. `lambda/sns-alerts.ts` strips non-ASCII characters from the subject and cuts it to 99 characters, because SNS requires that.

### Stripe's own emails

`README.md` asks for two Stripe settings: customer receipts (**Settings, Emails, Successful payments**) and email notifications for successful payments in your user's notification settings. With the second turned on, Stripe emails the seller for each payment, independent of AWS. Stripe does not send customer receipts in test mode.

## Stripe-side monitoring

The webhook endpoint in the Stripe dashboard (**Developers, Webhooks**, endpoint `https://cake.graye.co.uk/api/stripe/webhook`) shows every event delivery with its HTTP status and response body, and lets you resend an event. This is the best place to see:

- events that are failing and being retried (non-2xx responses),
- deliveries that never reached the Lambda,
- older events, after the 14-day CloudWatch retention has expired.

Stripe retries failed deliveries for up to 3 days (as the alarm description notes), so a fix deployed within that window lets the retries succeed without resending anything. Payments flagged by the address check carry `address_check` metadata, and mismatches have a `[CHECK ADDRESS]` description, so they stand out in the payments list.

## Gaps

- **No Lambda alarms.** There are no alarms on Lambda `Errors`, `Throttles` or `Duration`. Errors that end in a 5xx are caught by the API Gateway alarm, but a function creeping towards its timeout (10 s for checkout, 15 s for the webhook) would go unnoticed.
- **No 4xx alarm.** API Gateway throttling (burst 20, rate 10 on the `$default` stage) returns 429, and validation failures return 400, 413 or 422. None of these are alarmed, so a run of `webhook_bad_signature` 400s after a secret change would not raise an alert. Stripe would show the failures in its delivery log, and it may email the account owner about a failing endpoint.
- **No CloudFront monitoring.** There are no alarms on the distribution, and CloudFront access logging is not configured in `infra/site.tf`. Static page errors and origin failures are invisible.
- **No tracing.** X-Ray is not enabled on either function, and there are no correlation ids beyond the Stripe event id in webhook logs.
- **No dashboard.** No `aws_cloudwatch_dashboard` exists.
- **Repeat alerts.** The failed-payment alert has no "already sent" guard, so a redelivered `async_payment_failed` event sends a second email. The mismatch alert is sent again if `markProcessed()` fails after the alert was sent. See [Pitfalls](background/pitfalls.md).
- **Alarm noise from ordering.** An async payment event that arrives before its order is stored returns 500 by design, which also trips `cakesite-api-errors` once.

## A suggested daily routine

The repository does not prescribe one, but the pieces above suggest something like this:

1. Check the inbox for `cakesite:` alerts and any `cakesite-api-errors` ALARM email since yesterday.
2. In the DynamoDB console (**Tables, cakesite-orders, Explore items**), query the `byDeliveryDate` index with `deliveryDate` set to tomorrow's date as `YYYY-MM-DD`. Results come back sorted by `createdAt`. Look at `status` (skip `payment_failed`, hold `awaiting_payment`) and `addressCheck`. Also query `deliveryDate = unknown`, which should normally return nothing.
3. Glance at the webhook endpoint in Stripe for failed deliveries.

The same query from the command line:

```sh
aws dynamodb query --table-name cakesite-orders --index-name byDeliveryDate \
  --key-condition-expression "deliveryDate = :d" \
  --expression-attribute-values '{":d":{"S":"2026-11-06"}}' \
  --profile default --region eu-west-2
```

The returned items include customer names, contact details and addresses, so keep the output off shared screens and logs. The table layout is on [Data models](reference/data-models.md).
