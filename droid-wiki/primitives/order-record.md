# Order record

Active contributors: jonathangraye

An order record is the DynamoDB item the webhook Lambda saves for each completed Stripe Checkout Session. It is built by `buildOrderRecord()` in `lambda/order-record.ts`, keyed by the Checkout Session id, and holds what is needed to bake and deliver the order, including the customer's contact details and address.

## Purpose

Stripe holds the payment, but the baker needs a list of orders by delivery date, with the address, notes and an indication of whether the address matches the postcode the customer checked on the site. The order record is that list. It is a plain object built from a Stripe session by a pure function, so it can be tested without AWS or Stripe, and stored by any `OrderStore` (DynamoDB in AWS, an in-memory map locally).

## Key abstractions

| Name | File | Description |
| --- | --- | --- |
| `OrderRecord` | `lambda/order-record.ts` | The stored order. |
| `OrderItem` | `lambda/order-record.ts` | One line item: name, item and variant ids, quantity, unit and line totals. |
| `OrderAddress` | `lambda/order-record.ts` | The delivery address collected by Stripe. |
| `OrderStatus` | `lambda/order-record.ts` | `'paid' \| 'awaiting_payment' \| 'payment_failed'`. |
| `AddressCheck` | `lambda/order-record.ts` | `'match' \| 'same_zone' \| 'mismatch'`. |
| `checkAddress()` | `lambda/order-record.ts` | Compares the checked postcode with the shipping postcode. |
| `statusFromSession()` | `lambda/order-record.ts` | Picks the initial status from the session's `payment_status`. |
| `buildOrderRecord()` | `lambda/order-record.ts` | Maps a Stripe Checkout Session to an `OrderRecord`. |
| `dynamoStore()` | `lambda/dynamo-store.ts` | The DynamoDB implementation of `OrderStore`. |
| `memoryStore()` | `lambda/dev-adapters.ts` | The in-memory `OrderStore` used for local development. |

## Fields

`session` below is the Checkout Session returned by `retrieveSessionWithItems(stripe, id, { products: true })` in `lambda/stripe-client.ts`, which lists up to 100 line items with each price's product expanded. `meta` is `session.metadata`.

| Field | Type | Source | Notes |
| --- | --- | --- | --- |
| `orderId` | string | `session.id` | Table partition key. `cs_test_...` or `cs_live_...`. |
| `status` | `OrderStatus` | `statusFromSession(session)` | Updated later by async payment events. |
| `livemode` | boolean | `session.livemode` | Used to build the Stripe dashboard link in alerts. |
| `createdAt` | string | `session.created` (seconds) as an ISO timestamp | When the customer started checkout, not when the webhook ran. Sort key of the `byDeliveryDate` index. |
| `updatedAt` | string | `now` passed to `buildOrderRecord()` | Also set by `markProcessed()` and `updateStatus()`. |
| `deliveryDate` | string | `meta.delivery_date \|\| 'unknown'` | `YYYY-MM-DD`. Partition key of the `byDeliveryDate` index, so it is never empty. |
| `deliveryZone` | string or null | `meta.delivery_zone` | Zone id such as `zone-a`, the zone the customer paid for. |
| `checkedPostcode` | string or null | `meta.delivery_postcode`, normalised | The postcode checked on the basket page. |
| `shippingPostcode` | string or null | `session.collected_information.shipping_details.address.postal_code`, normalised | `null` if missing or not a valid format. |
| `addressCheck` | `AddressCheck` | `checkAddress()` | See below. |
| `notes` | string or null | `meta.customer_notes` | Only present in metadata when the customer wrote a note. |
| `customerName` | string or null | `session.customer_details.name` | |
| `customerEmail` | string or null | `session.customer_details.email` | |
| `customerPhone` | string or null | `session.customer_details.phone` | Collected because `lambda/session.ts` enables phone number collection. |
| `shippingName` | string or null | `shipping_details.name` | |
| `shippingAddress` | `OrderAddress` or null | `shipping_details.address` | `null` if Stripe has no shipping details. |
| `items` | `OrderItem[]` | `session.line_items.data` | Empty array if there are none. |
| `currency` | string | `session.currency ?? 'gbp'` | |
| `subtotalPence` | number | `session.amount_subtotal ?? 0` | Before delivery. |
| `deliveryPence` | number | `session.shipping_cost.amount_total ?? 0` | The zone fee. |
| `totalPence` | number | `session.amount_total ?? 0` | |
| `paymentIntentId` | string or null | `session.payment_intent` (an id or an expanded object) | Used to flag the PaymentIntent in Stripe. |
| `processedAt` | string, optional | Not set by `buildOrderRecord()` | Set by `markProcessed()` once the Stripe flag and any alert have been sent. |

### `OrderItem`

| Field | Source |
| --- | --- |
| `name` | `li.description ?? 'Item'`. Checkout sets the product name to `<item name> (<variant label>)`, for example `Cake (6 inch)`. |
| `itemId` | `li.price.product.metadata.item_id`, or `null` if the product isn't expanded or the key is missing |
| `variantId` | `li.price.product.metadata.variant_id`, or `null` likewise |
| `quantity` | `li.quantity ?? 0` |
| `unitAmountPence` | `li.price.unit_amount ?? 0` |
| `totalPence` | `li.amount_total` |

The `item_id` and `variant_id` product metadata are written by `buildSessionParams()` in `lambda/session.ts` from the validated order's catalog ids.

### `OrderAddress`

`line1`, `line2`, `city`, `postalCode` and `country`, each copied from the Stripe address or `null`. `postalCode` is stored as Stripe returned it; the normalised form is in `shippingPostcode`. Checkout only allows GB addresses (`shipping_address_collection.allowed_countries: ['GB']` in `lambda/session.ts`).

## How it works

### Where the metadata comes from

When checkout creates the session, `buildSessionParams()` in `lambda/session.ts` writes this metadata to the session and copies it to the PaymentIntent:

| Metadata key | Value | Record field |
| --- | --- | --- |
| `delivery_date` | `ValidOrder.deliveryDate` | `deliveryDate` |
| `delivery_postcode` | `ValidOrder.postcode` (already normalised) | `checkedPostcode` |
| `delivery_zone` | `ValidOrder.zone.id` | `deliveryZone` |
| `customer_notes` | `ValidOrder.notes`, only if non-empty | `notes` |

Stripe can't restrict addresses by postcode, so the customer can type a different address on the Stripe page. That is why the record keeps both postcodes and an address check.

### Address check

`checkAddress(checked, shipping, rules)` normalises both postcodes with `normalisePostcode()` from `src/lib/order-rules.ts` and returns the check and both normalised values:

1. If either postcode is missing or not a valid format: `mismatch`.
2. If the normalised postcodes are equal: `match`. `XX1 1AA` and `xx11aa` match.
3. Otherwise, look up both zones with `findZone()`. If both are in a zone and the zone ids are equal: `same_zone`, because the fee paid is still right.
4. Anything else (different zones, or the shipping postcode outside every zone): `mismatch`.

On `mismatch` the webhook adds `[CHECK ADDRESS]` to the PaymentIntent description and sends an alert. Every check result is written to the PaymentIntent metadata as `address_check`. See [Order recording](../features/order-recording.md).

### Status

```mermaid
stateDiagram-v2
  [*] --> paid: completed, payment_status not unpaid
  [*] --> awaiting_payment: completed, payment_status unpaid
  awaiting_payment --> paid: async_payment_succeeded
  awaiting_payment --> payment_failed: async_payment_failed
```

`statusFromSession()` returns `awaiting_payment` when `session.payment_status` is `'unpaid'` (a delayed method such as a bank debit) and `paid` otherwise. `payment_failed` is never set by `buildOrderRecord()`; `processEvent()` in `lambda/webhook.ts` sets it through `updateStatus()` when a `checkout.session.async_payment_failed` event arrives, and sets `paid` on `checkout.session.async_payment_succeeded`.

### Lifecycle

```mermaid
sequenceDiagram
  participant W as processEvent()
  participant B as buildOrderRecord()
  participant S as OrderStore
  participant P as Stripe PaymentIntent
  W->>B: session, rules, now
  B-->>W: OrderRecord without processedAt
  W->>S: createOrder (conditional put)
  S-->>W: false if it already exists
  W->>S: getOrder to resume or return duplicate
  W->>P: address_check metadata, CHECK ADDRESS on mismatch
  W->>S: markProcessed sets processedAt
```

A record without `processedAt` means the flag or alert may not have been sent. If Stripe retries the event, `processEvent()` finds the existing record and finishes the job; if `processedAt` is set, it returns `duplicate`.

## Storage

`dynamoStore(table)` in `lambda/dynamo-store.ts` uses the DynamoDB document client with `removeUndefinedValues: true`, so the missing `processedAt` is left out rather than rejected.

| Operation | Command | Condition |
| --- | --- | --- |
| `createOrder(record)` | `PutCommand` with the whole record | `attribute_not_exists(orderId)`. Returns `false` on `ConditionalCheckFailedException`. |
| `getOrder(orderId)` | `GetCommand` with `ConsistentRead: true` | none |
| `markProcessed(orderId, at)` | `SET processedAt = :at, updatedAt = :at` | `attribute_exists(orderId)` |
| `updateStatus(orderId, status, at)` | `SET #status = :status, updatedAt = :at` | `attribute_exists(orderId)`, so a status event that arrives before the order exists fails and Stripe retries it |

The table is defined in `infra/orders.tf`:

- Name `cakesite-orders` (`${var.project}-orders`), on-demand billing, partition key `orderId` (string).
- Global secondary index `byDeliveryDate` with partition key `deliveryDate` and sort key `createdAt`, projecting all attributes. The comment says it "Lists the orders to bake for a given day". No code in the repo queries it yet.
- Point-in-time recovery, deletion protection and `prevent_destroy`.
- The webhook role may only `GetItem`, `PutItem` and `UpdateItem` on this table. The API Lambda has no access to it; the success page summary reads from Stripe instead.

Locally, `memoryStore()` in `lambda/dev-adapters.ts` keeps records in a `Map`, so they disappear when `npm run dev:api` stops. See [Webhook Lambda](../systems/webhook-lambda.md) and [Infrastructure](../systems/infrastructure.md).

## Personal data

An order record contains personal data: `customerName`, `customerEmail`, `customerPhone`, `shippingName`, `shippingAddress`, both postcodes and the free-text `notes`. Code that handles it follows these rules:

- It is never logged. Webhook logs carry event names and ids only.
- Alerts include the last eight characters of the order id, the delivery date and the customer's name (and, for address mismatches, both postcodes and their zones), but not the email, phone or address.
- The success page summary in `lambda/order-summary.ts` is built from the Stripe session, not the record, and leaves out name, email, phone and address.

See [Security](../security.md) for how personal data is handled across the system.

## Tests

`tests/order-record.test.ts` uses the real `src/data/delivery.json` and `fakeSession()` from `tests/fixtures.ts`. It covers:

- `checkAddress()`: the same postcode typed differently is `match` with both values normalised; `XX1 1AA` against `XX2 9ZZ` is `same_zone`; a different zone, a postcode outside the area, a `null` shipping postcode, an invalid one and a missing checked postcode are all `mismatch`.
- `buildOrderRecord()`: every main field for a paid session, the item mapping (`Cake (6 inch)`, `cake`, `6-inch`, quantity 2, 2800 and 5600 pence) and that `processedAt` is undefined; an `unpaid` session with a `XX3` shipping postcode gives `awaiting_payment` and `mismatch`; an empty `delivery_date` becomes `'unknown'`.

The webhook flow that stores records is tested in `tests/webhook.test.ts`. See [Testing](../how-to-contribute/testing.md).

## Integration points

- **Input:** a Checkout Session created by the [API Lambda](../systems/api-lambda.md) and retrieved by the webhook.
- **Rules:** [Delivery rules](delivery-rules.md) for `normalisePostcode()` and `findZone()`.
- **Consumers:** `lambda/webhook.ts` (flagging, alerts, idempotency), `lambda/dynamo-store.ts` and `lambda/dev-adapters.ts` (storage).
- **Reference:** compact field tables are in [Data models](../reference/data-models.md).

## Entry points for modification

To store a new field, add it to `OrderRecord` and set it in `buildOrderRecord()`, then extend `fakeSession()` in `tests/fixtures.ts` if the value comes from a part of the session the fixture lacks. Records already in the table won't have the new field, so readers must treat it as optional. If the field needs to be indexed, add an `attribute` and index in `infra/orders.tf` and make sure the value is never empty, as `deliveryDate` does.

## Key source files

| File | Purpose |
| --- | --- |
| `lambda/order-record.ts` | Types, `checkAddress()`, `statusFromSession()`, `buildOrderRecord()` |
| `lambda/session.ts` | Writes the metadata the record reads |
| `lambda/webhook.ts` | Creates, flags, resumes and updates records |
| `lambda/dynamo-store.ts` | DynamoDB storage with conditional writes |
| `lambda/dev-adapters.ts` | In-memory storage for local development |
| `infra/orders.tf` | The `cakesite-orders` table and `byDeliveryDate` index |
| `tests/order-record.test.ts` | Tests for the address check and record mapping |
| `tests/fixtures.ts` | `fakeSession()` |
