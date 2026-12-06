# Webhook Lambda

Active contributors: jonathangraye

The `cakesite-webhook` Lambda function receives Stripe events at `POST /api/stripe/webhook`, checks their signatures, and records paid orders in DynamoDB with alerts sent through SNS. This page covers the handler, its injected dependencies and its deployment. The business flow (address check, flags and alerts) is on [Order recording](../features/order-recording.md).

## Purpose

Stripe tells the site about payments only through this webhook, so it is the one place where orders are written. The code splits into a thin HTTP handler that deals with signatures and status codes, and a `processEvent()` function that takes all its side effects as parameters. That split lets tests run the event logic with fakes and lets local development run without AWS.

## Directory layout

```
lambda/
  webhook-handler.ts  HTTP handler, signature check, productionDeps()
  webhook.ts          interfaces, processEvent(), alert text
  order-record.ts     OrderRecord, checkAddress(), buildOrderRecord()
  dynamo-store.ts     OrderStore backed by DynamoDB
  sns-alerts.ts       Alerts backed by SNS
  dev-adapters.ts     in-memory OrderStore and console Alerts
  stripe-client.ts    cached Stripe client, webhook secret, line items
  stripe-key.ts       key and secret loading, stripeMode()
  dist/webhook/       build output: index.mjs (git-ignored)
infra/
  orders.tf           table, topic, alarm, webhook role, function, route
```

## Key abstractions

| Name | File | Description |
| --- | --- | --- |
| `createWebhookHandler(opts)` | `lambda/webhook-handler.ts` | Builds the API Gateway handler from `HandlerOptions`: `verify(payload, signature)`, `deps()` and `live`. |
| `handler` | `lambda/webhook-handler.ts` | The exported Lambda entry point, wired with Stripe's `constructEventAsync`, `productionDeps` and `stripeMode() === 'live'`. |
| `productionDeps()` | `lambda/webhook-handler.ts` | Builds and caches the `WebhookDeps` for this container. |
| `processEvent(event, deps)` | `lambda/webhook.ts` | Handles `checkout.session.completed`, `checkout.session.async_payment_succeeded` and `checkout.session.async_payment_failed`; returns a `WebhookResult`. |
| `OrderStore` | `lambda/webhook.ts` | `createOrder` (false if it already exists), `getOrder`, `markProcessed`, `updateStatus` (throws if the order is missing). |
| `Alerts` | `lambda/webhook.ts` | `send(subject, message)`. |
| `StripeApi` | `lambda/webhook.ts` | `retrieveSession(id)` and `updatePaymentIntent(id, params)`. |
| `WebhookDeps` | `lambda/webhook.ts` | `{ stripe, store, alerts, rules, now }`. |
| `WebhookResult` | `lambda/webhook.ts` | `'stored' \| 'resumed' \| 'duplicate' \| 'updated' \| 'ignored'`, written to the `webhook_ok` log line. |
| `buildOrderRecord()`, `checkAddress()` | `lambda/order-record.ts` | Map a Stripe session to an `OrderRecord` and compute the `AddressCheck`. See [Order record](../primitives/order-record.md). |
| `dynamoStore(table)` | `lambda/dynamo-store.ts` | Conditional `PutCommand` with `attribute_not_exists(orderId)`, `ConsistentRead` gets, and updates conditioned on `attribute_exists(orderId)`. |
| `snsAlerts(topicArn)` | `lambda/sns-alerts.ts` | Publishes to SNS after stripping non-ASCII characters from the subject and cutting it to 99 characters. |
| `memoryStore()`, `consoleAlerts()` | `lambda/dev-adapters.ts` | A `Map`-backed store and an alert sink that prints to the terminal. |

## How it works

### Handler steps

`createWebhookHandler()` returns a function that runs these checks in order:

| Step | Outcome |
| --- | --- |
| No `stripe-signature` header | 400 `{"error":"Missing Stripe signature."}` |
| Body larger than 1,000,000 bytes | 413 `{"error":"Payload too large."}` |
| `opts.verify()` throws | Logs `webhook_bad_signature`, returns 400 `{"error":"Invalid signature."}` |
| `event.livemode` differs from `opts.live` | Logs `webhook_wrong_mode` and the event id, returns 200 `{"received":true,"ignored":"wrong mode"}` |
| `processEvent()` succeeds | Logs `webhook_ok`, the event type, id and result, returns 200 `{"received":true}` |
| `processEvent()` or `deps()` throws | Logs `webhook_failed`, type, id and `errorSummary(err)`, returns 500 so Stripe retries |

The signature is computed over the exact bytes Stripe sent, so a base64-encoded body is decoded to a `Buffer` and passed as-is, never re-serialised. The production `verify` is `(await getStripe()).webhooks.constructEventAsync(payload, signature, await getWebhookSecret())`. This means the webhook needs the Stripe secret key as well as the signing secret, even before it processes anything. A wrong-mode event gets 200 rather than an error so that Stripe stops retrying it.

`live` is evaluated once, when the module loads. An invalid `STRIPE_MODE` therefore makes the function fail at cold start rather than on a request.

### Dependency injection

```mermaid
graph TD
    H["handler<br/>lambda/webhook-handler.ts"] -->|"verify()"| V["constructEventAsync<br/>+ getWebhookSecret()"]
    H -->|"deps()"| PD["productionDeps()"]
    H -->|"event, deps"| PE["processEvent()<br/>lambda/webhook.ts"]
    PD -->|"ORDERS_TABLE and ALERT_TOPIC_ARN set"| DS["dynamoStore()<br/>lambda/dynamo-store.ts"]
    PD -->|"ORDERS_TABLE and ALERT_TOPIC_ARN set"| SA["snsAlerts()<br/>lambda/sns-alerts.ts"]
    PD -->|"neither, not in Lambda"| MS["memoryStore()<br/>lambda/dev-adapters.ts"]
    PD -->|"neither, not in Lambda"| CA["consoleAlerts()<br/>lambda/dev-adapters.ts"]
    PD -->|"always"| ST["StripeApi<br/>retrieveSessionWithItems + paymentIntents.update"]
    PE -->|"store"| DS
    PE -->|"alerts"| SA
    PE -->|"stripe"| ST
    T["tests/webhook.test.ts<br/>tests/webhook-handler.test.ts"] -->|"fakes"| PE
```

`productionDeps()` chooses the adapters on first call:

1. If both `ORDERS_TABLE` and `ALERT_TOPIC_ARN` are set, it dynamically imports `lambda/dynamo-store.ts` and `lambda/sns-alerts.ts`.
2. Otherwise, if `AWS_LAMBDA_FUNCTION_NAME` is set (the code is running in Lambda), it throws `ORDERS_TABLE and ALERT_TOPIC_ARN must be set in Lambda`. The handler turns that into a 500, so a misconfigured function never silently drops orders into memory.
3. Otherwise it uses `memoryStore()` and `consoleAlerts()`, which is what `npm run dev:api` gets.

It always adds a `StripeApi` whose `retrieveSession` calls `retrieveSessionWithItems(stripe, id, { products: true })`, so line items come back with `price.product` expanded and the `item_id` and `variant_id` product metadata is available to `buildOrderRecord()`. `rules` is `src/data/delivery.json` and `now` is `() => new Date()`. The result is cached in the module-level `deps` variable, alongside the cached Stripe client and webhook secret in `lambda/stripe-client.ts` (`??=`).

The tests call `createWebhookHandler()` and `processEvent()` directly with their own fakes instead of going through `productionDeps()`.

### Event processing

`processEvent()` is written so every step can run more than once, because Stripe delivers events at least once and retries failures. In short: `checkout.session.completed` creates the order if it is new, resumes it if `processedAt` is missing, and returns `duplicate` if it is already done. The two async payment events update `status`, and a failure also sends an alert. Any other event type returns `ignored`. The full flow, including the `[CHECK ADDRESS]` flag on the PaymentIntent, is on [Order recording](../features/order-recording.md).

The DynamoDB adapter supports this with conditions. `createOrder` maps `ConditionalCheckFailedException` to `false`. `updateStatus` fails on a missing order, so an async payment event that arrives before `checkout.session.completed` gets a 500 and Stripe retries it later. `removeUndefinedValues: true` lets records without `processedAt` be written.

## Deployment (`infra/orders.tf`)

| Resource | Settings |
| --- | --- |
| `aws_iam_role.webhook` (`cakesite-webhook`) | Trusts `lambda.amazonaws.com` (the `lambda_assume` document in `infra/api.tf`), with the `cakesite-workload-boundary` permissions boundary. |
| `aws_iam_role_policy.webhook` | `WriteLogs` on its log group; `ReadStripeSecrets`: `ssm:GetParameter` on both Stripe parameters; `WriteOrders`: `dynamodb:GetItem`, `PutItem` and `UpdateItem` on the orders table; `SendAlerts`: `sns:Publish` on the alerts topic. |
| `aws_cloudwatch_log_group.webhook` | `/aws/lambda/cakesite-webhook`, 14-day retention, text log format. |
| `data.archive_file.webhook` | Zips `lambda/dist/webhook` to `infra/.build/webhook.zip`. |
| `aws_lambda_function.webhook` | `nodejs24.x`, `arm64`, `index.handler`, 256 MB, 15 s timeout. Environment: `STRIPE_MODE`, `STRIPE_SECRET_PARAM`, `STRIPE_WEBHOOK_SECRET_PARAM`, `ORDERS_TABLE`, `ALERT_TOPIC_ARN`. |
| `aws_apigatewayv2_integration.webhook` | `AWS_PROXY`, payload format 2.0, on the shared `cakesite-checkout` HTTP API. |
| `aws_apigatewayv2_route.webhook` | `POST /api/stripe/webhook`. |
| `aws_lambda_permission.webhook_api_gateway` | Invoke allowed only from `${execution_arn}/*/POST/api/stripe/webhook`. |

The same file defines the `cakesite-orders` table, the `cakesite-alerts` topic and the `cakesite-api-errors` alarm. See [Infrastructure](infrastructure.md). The webhook URL to register in Stripe is the `webhook_url` output, `https://cake.graye.co.uk/api/stripe/webhook`.

The function inherits the `$default` stage throttling (burst 20, rate 10) from `infra/api.tf`. The bundle is built by `scripts/build-lambda.mjs` in the same way as the [API Lambda](api-lambda.md), without a catalog copy.

### Running locally

`npm run dev:api` serves this handler at `http://localhost:8787/api/stripe/webhook` through `scripts/dev-api.mjs`. Set `STRIPE_SECRET_KEY`, `STRIPE_MODE` and `STRIPE_WEBHOOK_SECRET` in `.env`, then forward events with `stripe listen --forward-to localhost:8787/api/stripe/webhook`. Without `ORDERS_TABLE`, orders go to the in-memory store and print as `[dev] order stored ...`, and alerts print as `[dev] alert: ...`. The memory store is lost when the server stops.

## Integration points

- **Stripe** sends signed events and is called back for the session, line items and PaymentIntent update.
- **DynamoDB** table `cakesite-orders`. See [Data models](../reference/data-models.md).
- **SNS** topic `cakesite-alerts`, which emails the address in `alert_email`. See [How to monitor](../how-to-monitor.md).
- **SSM Parameter Store** for the Stripe secret key and the `whsec_` signing secret. See [Security](../security.md) and [Configuration](../reference/configuration.md).
- **Shared code**: `findZone()`, `normalisePostcode()` and `formatDeliveryDate()` from `src/lib/order-rules.ts`, and `src/data/delivery.json`.
- **API contract**: status codes and bodies are listed on [API](../api.md).

## Entry points for modification

To handle another Stripe event type, add a `case` to `processEvent()` in `lambda/webhook.ts`, keep it safe to repeat, add a test in `tests/webhook.test.ts`, and enable the event on the Stripe webhook endpoint. To add a side effect such as a new store method, extend the interface in `lambda/webhook.ts`, implement it in both `lambda/dynamo-store.ts` and `lambda/dev-adapters.ts`, and grant only the IAM actions it needs in `infra/orders.tf` (the workload boundary in `infra/bootstrap/boundary.tf` must allow them too).

## Key source files

| File | Purpose |
| --- | --- |
| `lambda/webhook-handler.ts` | HTTP handling, signature verification, mode check, dependency selection |
| `lambda/webhook.ts` | Dependency interfaces, `processEvent()`, alert messages |
| `lambda/order-record.ts` | Order record type, address check, session-to-record mapping |
| `lambda/dynamo-store.ts` | DynamoDB `OrderStore` with conditional writes |
| `lambda/sns-alerts.ts` | SNS `Alerts` with subject sanitising |
| `lambda/dev-adapters.ts` | Local in-memory store and console alerts |
| `lambda/stripe-client.ts` | Stripe client, webhook secret cache, line items |
| `lambda/stripe-key.ts` | Key and secret loading, mode validation |
| `infra/orders.tf` | Webhook IAM, logs, function, route and permission |
| `tests/webhook-handler.test.ts`, `tests/webhook.test.ts` | Handler and event processing tests |
