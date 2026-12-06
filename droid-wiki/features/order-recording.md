# Order recording

Active contributors: jonathangraye

After a customer pays, Stripe calls the webhook Lambda, which saves the order to DynamoDB, tags the payment in Stripe with the result of an address check and emails the baker if the delivery address looks wrong. Delayed payment methods get a second event later that moves the order to `paid` or `payment_failed`. Every step is safe to repeat, because Stripe retries any event that doesn't get a 2xx response.

## Purpose

The Checkout Session in Stripe holds everything about an order, but the baker needs a list of what to bake on which day and a warning when the customer gave a delivery address outside the zone they paid for. This feature turns Stripe payment events into one order record per Checkout Session and raises those warnings. The Lambda wiring and dependencies are described in [Webhook Lambda](../systems/webhook-lambda.md); this page follows what happens to one order.

## Directory layout

```
lambda/
  webhook-handler.ts   HTTP entry point: signature, size cap, mode check, production deps
  webhook.ts           processEvent(), alerts, Stripe flag, OrderStore/Alerts/StripeApi interfaces
  order-record.ts      OrderRecord type, checkAddress(), buildOrderRecord()
  stripe-client.ts     getStripe(), retrieveSessionWithItems(), getWebhookSecret()
  dynamo-store.ts      OrderStore on DynamoDB (conditional writes)
  sns-alerts.ts        Alerts on SNS (email)
  dev-adapters.ts      memoryStore() and consoleAlerts() for local development
infra/
  orders.tf            cakesite-orders table, byDeliveryDate index, SNS topic, webhook Lambda and route
tests/
  webhook-handler.test.ts
  webhook.test.ts
  order-record.test.ts
  fixtures.ts          fakeSession()
```

## Key abstractions

| Name | File | Description |
| --- | --- | --- |
| `createWebhookHandler()` | `lambda/webhook-handler.ts` | Builds the Lambda handler from a `verify` function, a `deps` factory and the expected Stripe mode. |
| `processEvent()` | `lambda/webhook.ts` | Handles one verified Stripe event and returns `stored`, `resumed`, `duplicate`, `updated` or `ignored`. |
| `WebhookDeps` | `lambda/webhook.ts` | The injected Stripe API, order store, alerts, delivery rules and clock. |
| `OrderStore` | `lambda/webhook.ts` | `createOrder`, `getOrder`, `markProcessed`, `updateStatus`. |
| `buildOrderRecord()` | `lambda/order-record.ts` | Maps a Checkout Session with line items and products into an `OrderRecord`. |
| `checkAddress()` | `lambda/order-record.ts` | Compares the checked postcode with the delivery address postcode: `match`, `same_zone` or `mismatch`. |
| `flagAndAlert()` | `lambda/webhook.ts` | Writes `address_check` to the PaymentIntent metadata and, on a mismatch, prefixes the description and sends an alert. |
| `retrieveSessionWithItems()` | `lambda/stripe-client.ts` | Fetches a session and up to 100 line items in parallel, optionally expanding each line's product. |
| `dashboardUrl()` | `lambda/webhook.ts` | The Stripe dashboard link put in alert emails. |

## How it works

### From Stripe to the handler

The Stripe webhook endpoint for `https://cake.graye.co.uk/api/stripe/webhook` is set up by hand in the Stripe dashboard with three events (see `README.md`): `checkout.session.completed`, `checkout.session.async_payment_succeeded` and `checkout.session.async_payment_failed`. CloudFront forwards `/api/*` to the API Gateway HTTP API, whose `POST /api/stripe/webhook` route (in `infra/orders.tf`) invokes `cakesite-webhook`.

`createWebhookHandler()` in `lambda/webhook-handler.ts` then checks the request in this order:

| Check | Response |
| --- | --- |
| No `stripe-signature` header | 400 `Missing Stripe signature.` |
| Body larger than 1,000,000 bytes (`MAX_BODY_BYTES`) | 413 `Payload too large.` |
| `stripe.webhooks.constructEventAsync()` rejects the signature | 400 `Invalid signature.`, logs `webhook_bad_signature` |
| `event.livemode` differs from the configured mode | 200 `{ received: true, ignored: 'wrong mode' }`, logs `webhook_wrong_mode` |
| `processEvent()` throws | 500 `Processing failed.`, logs `webhook_failed` with `errorSummary()` |
| Otherwise | 200 `{ received: true }`, logs `webhook_ok` with the event type, id and result |

The signature is verified over the exact bytes Stripe sent, so a base64-encoded body is decoded into a `Buffer` first rather than parsed. The expected mode comes from `stripeMode()` in `lambda/stripe-key.ts`, and the signing secret from `getWebhookSecret()` in `lambda/stripe-client.ts`. A wrong-mode event gets a 200 so Stripe stops sending it; the deps are never loaded for it. Trust boundaries and secret handling are covered in [Security](../security.md).

### The completed event

```mermaid
sequenceDiagram
    participant S as Stripe
    participant H as webhook-handler.ts
    participant P as processEvent()
    participant D as DynamoDB cakesite-orders
    participant N as SNS cakesite-alerts
    S->>H: POST /api/stripe/webhook (checkout.session.completed)
    H->>H: verify signature, check livemode
    H->>P: processEvent(event, deps)
    P->>S: retrieve session + list line items (products expanded)
    P->>P: buildOrderRecord() runs checkAddress()
    P->>D: createOrder (attribute_not_exists)
    alt already exists
        P->>D: getOrder (consistent read)
        Note over P: processedAt set: return duplicate
    end
    P->>S: update PaymentIntent metadata address_check
    opt addressCheck is mismatch
        P->>N: publish mismatch alert
    end
    P->>D: markProcessed (processedAt, updatedAt)
    P-->>H: stored / resumed / duplicate
    H-->>S: 200 received
```

Step by step, in `processEvent()` in `lambda/webhook.ts`:

1. **Fetch the session.** The event only carries the session id that matters here, so the Lambda fetches the session itself with `retrieveSessionWithItems(stripe, id, { products: true })`. That function retrieves the session and calls `listLineItems` with `limit: 100` and `expand: ['data.price.product']` in parallel. Line items are fetched separately because expanding `line_items` on a session only returns the first 10. Expanding the product gives access to the `item_id` and `variant_id` metadata that `lambda/session.ts` put on each line.
2. **Build the record.** `buildOrderRecord()` in `lambda/order-record.ts` uses `session.id` as `orderId` and reads the delivery date, zone, postcode and notes from the session metadata, the customer's name, email and phone from `customer_details`, and the delivery address from `collected_information.shipping_details`. Amounts are in pence: `amount_subtotal`, `shipping_cost.amount_total` and `amount_total`. `createdAt` is the session's creation time and `updatedAt` is now. `deliveryDate` falls back to `'unknown'` because it is the hash key of the `byDeliveryDate` index and can't be empty. The full field list is in [Order record](../primitives/order-record.md) and [Data models](../reference/data-models.md).
3. **Create once.** `createOrder()` returns `false` if the order already exists. In `lambda/dynamo-store.ts` this is a `PutCommand` with `ConditionExpression: 'attribute_not_exists(orderId)'`, and a `ConditionalCheckFailedException` becomes `false`.
4. **Duplicate or resume.** If the order exists, `getOrder()` reads it back (a consistent read in DynamoDB). If it has `processedAt`, the work is already done and the result is `duplicate`. If not, an earlier attempt failed part way, so processing continues with the stored record and the result is `resumed`.
5. **Flag and alert.** `flagAndAlert()` updates the PaymentIntent (skipped if the session has no `paymentIntentId`) with `metadata.address_check` set to the check result. On a `mismatch` it also sets the description to `[CHECK ADDRESS] Delivery <date> to <checked postcode>`, replacing the `Delivery <date> to <postcode>` description that `lambda/session.ts` set at checkout, and sends the mismatch alert.
6. **Mark processed.** `markProcessed()` sets `processedAt` and `updatedAt`. DynamoDB only does this if the item exists (`attribute_exists(orderId)`).

### The address check

Stripe can't restrict a delivery address to a postcode, so the customer could check `XX1 1AA` on the basket page and then type a different address on the Stripe page. `checkAddress()` compares the `delivery_postcode` metadata with the delivery address `postal_code`, after normalising both with `normalisePostcode()` from `src/lib/order-rules.ts`:

| Result | When |
| --- | --- |
| `match` | Both postcodes are valid and identical after normalising (`xx11aa` matches `XX1 1AA`). |
| `same_zone` | Different postcodes, but `findZone()` puts both in the same zone, so the fee paid is still right. |
| `mismatch` | Either postcode is missing or invalid, the zones differ, or the delivery address is outside every zone. |

Only `mismatch` adds the `[CHECK ADDRESS]` description and sends an email. Zones and normalisation are covered in [Delivery rules](../primitives/delivery-rules.md).

### Alert emails

Alerts go through `snsAlerts()` in `lambda/sns-alerts.ts`, which strips non-ASCII characters from the subject and cuts it to 99 characters before publishing to the `cakesite-alerts` topic. Both alerts identify the order by the last eight characters of its id.

The mismatch alert (`mismatchAlert()`) has the subject `cakesite: check the delivery address for order ending <last 8>` and lists the delivery date, the postcode checked on the site and the postcode on the delivery address (each with its zone name, `outside the delivery area` or `no valid postcode`), the customer's name, a link to the payment in Stripe and the instruction "Contact the customer before baking, and refund if you can't deliver." It deliberately leaves out the email address, phone number and street address; `tests/webhook.test.ts` checks that.

The failed-payment alert (`failedAlert()`) has the subject `cakesite: payment failed for order ending <last 8>` and gives the delivery date, the customer's name, the Stripe link and "Don't bake this order unless the customer pays another way."

`dashboardUrl()` builds the link as `https://dashboard.stripe.com/payments/<PaymentIntent id>`, with `/test` inserted after the host for test-mode orders. If the order has no PaymentIntent id it links to `.../checkout/sessions` instead. Where alerts arrive and how to subscribe is in [How to monitor](../how-to-monitor.md).

### Delayed payments and order statuses

`statusFromSession()` sets the initial status: `awaiting_payment` when the session's `payment_status` is `unpaid` (a delayed method such as a bank debit), otherwise `paid`. The two async events then call `updateStatus()`:

- `checkout.session.async_payment_succeeded` sets the status to `paid`.
- `checkout.session.async_payment_failed` sets the status to `payment_failed`, reads the order back and sends the failed-payment alert.

`updateStatus()` throws if the order doesn't exist yet (a conditional update in `lambda/dynamo-store.ts`, an explicit error in `lambda/dev-adapters.ts`). If an async event arrives before the completed event has been stored, the handler returns 500 and Stripe tries again later. Any other event type returns `ignored` without calling Stripe.

```mermaid
stateDiagram-v2
    [*] --> paid: completed, payment_status not unpaid
    [*] --> awaiting_payment: completed, payment_status unpaid
    awaiting_payment --> paid: async_payment_succeeded
    awaiting_payment --> payment_failed: async_payment_failed (alert sent)
```

The code doesn't check the current status before updating, so these are the transitions Stripe's events produce rather than rules the store enforces.

### Retries and idempotency

Stripe delivers events at least once and retries any non-2xx response; the `cakesite-api-errors` alarm description in `infra/orders.tf` notes it keeps retrying for 3 days. A 500 from the webhook also counts towards that alarm. Each step is written so that running it again is harmless:

- The order is created with a conditional put, so a retry never overwrites it.
- `processedAt` is only written after the Stripe update and any alert succeed. If the alert fails, the next delivery finds the order without `processedAt` and resumes. `tests/webhook.test.ts` simulates SNS failing once and checks that the retry sends exactly one alert.
- The PaymentIntent update sets the same metadata and description each time.
- Status updates set a fixed value.

Repeating a step can still repeat its side effect in two narrow cases. If `markProcessed()` fails after the mismatch alert was sent, the retry sends the alert again. The failed-payment alert has no `processedAt`-style guard, so a second delivery of the same `async_payment_failed` event sends a second email. Both produce a duplicate email, not a lost or corrupted order.

### Where the baker sees orders

- **DynamoDB console.** The `cakesite-orders` table in `infra/orders.tf` is keyed on `orderId`. Its `byDeliveryDate` global secondary index has `deliveryDate` as hash key and `createdAt` as range key, with all attributes projected, so querying it for one date lists that day's orders in the order they were placed. `README.md` describes the console path (DynamoDB, Tables, cakesite-orders, Explore items).
- **Stripe dashboard.** Each payment carries `address_check` in its metadata, and mismatches stand out by their `[CHECK ADDRESS]` description. Alert emails link straight to the payment.

### Local development

`productionDeps()` in `lambda/webhook-handler.ts` uses DynamoDB and SNS only when both `ORDERS_TABLE` and `ALERT_TOPIC_ARN` are set, which Terraform does for the deployed Lambda. If they're missing and `AWS_LAMBDA_FUNCTION_NAME` is set, it throws, so a misconfigured Lambda fails loudly (500, so Stripe retries) instead of keeping orders in memory. Anywhere else it falls back to `memoryStore()` and `consoleAlerts()` from `lambda/dev-adapters.ts`: orders live in a `Map` until the process stops, a stored order logs `[dev] order stored`, and alerts print as `[dev] alert: <subject>` with the message.

To try it, run `npm run dev:api` (which serves both handlers on port 8787 through `scripts/dev-api.mjs`) and `stripe listen --forward-to localhost:8787/api/stripe/webhook`, then put the `whsec_` secret that `stripe listen` prints into `.env` as `STRIPE_WEBHOOK_SECRET` and restart `dev:api`. See [Debugging](../how-to-contribute/debugging.md) for common problems.

## Tests

| Test file | What it covers |
| --- | --- |
| `tests/webhook-handler.test.ts` | Accepts a correctly signed event and a base64-encoded body; rejects missing, forged and tampered signatures with 400; answers 200 `wrong mode` without loading deps; returns 500 when processing fails. |
| `tests/webhook.test.ts` | Stores a paid order and tags the PaymentIntent without alerting; flags a mismatch in Stripe and by email with zone names and the test dashboard link, and without contact details; treats a repeat delivery as `duplicate`; resumes after a failed alert; moves a delayed payment through `awaiting_payment`, `paid` and `payment_failed`; rejects a status update for an unknown order; ignores other event types. |
| `tests/order-record.test.ts` | `checkAddress()` for match (however it's typed), same zone, other zone, outside the area, missing and invalid postcodes; `buildOrderRecord()` fields, `awaiting_payment`, and the `'unknown'` delivery date fallback. |

The tests use `memoryStore()` and `fakeSession()` from `tests/fixtures.ts` with a fixed clock. See [Testing](../how-to-contribute/testing.md).

## Integration points

- **Basket and checkout** writes the session metadata this feature reads (`delivery_date`, `delivery_postcode`, `delivery_zone`, `customer_notes`) and the per-line product metadata. See [Basket and checkout](basket-and-checkout.md).
- **Delivery rules** from `src/data/delivery.json` drive `checkAddress()` and the zone names in alerts.
- **Infrastructure** provides the table, topic, email subscription and alarm. See [Infrastructure](../systems/infrastructure.md).
- **Endpoint contract** for `POST /api/stripe/webhook` is in [API](../api.md).

## Entry points for modification

To store a new field, add it to `OrderRecord` and `buildOrderRecord()` in `lambda/order-record.ts` and extend `tests/order-record.test.ts`; a new metadata value also needs adding in `lambda/session.ts`. To handle another Stripe event, add a `case` to `processEvent()` in `lambda/webhook.ts`, subscribe the endpoint to it in the Stripe dashboard, and make the new step safe to repeat. Alert wording lives in `mismatchAlert()` and `failedAlert()` in the same file.

## Key source files

| File | Purpose |
| --- | --- |
| `lambda/webhook-handler.ts` | Lambda entry point, signature and mode checks, production or dev dependencies. |
| `lambda/webhook.ts` | Event processing, Stripe flag, alert content, dashboard links. |
| `lambda/order-record.ts` | Order record shape, address check, status from session. |
| `lambda/stripe-client.ts` | Cached Stripe client, session and line item retrieval, webhook secret. |
| `lambda/dynamo-store.ts` | Conditional DynamoDB writes and consistent reads. |
| `lambda/sns-alerts.ts` | SNS publishing with a safe subject. |
| `lambda/dev-adapters.ts` | In-memory store and console alerts for local runs. |
| `infra/orders.tf` | Orders table and index, alerts topic, alarm, webhook Lambda and route. |
| `tests/webhook.test.ts` | Event processing and idempotency tests. |
