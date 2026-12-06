# Features

Active contributors: jonathangraye

The cakesite features a customer or the baker can see, from the menu through to a recorded order. Each page below follows one capability across the browser, the Lambdas and Stripe.

## Purpose

These pages describe what the site does from the outside in. They link down to the [systems](../systems/index.md) that run each step and the [primitives](../primitives/index.md) they share, such as the catalog and the delivery rules.

## Capabilities

| Feature | Summary |
| --- | --- |
| [Menu management](menu-management.md) | The baker adds, edits or hides bakes by editing Markdown files in `src/content/menu/`. The build checks them against a schema and generates the menu pages and the `/catalog.json` price list. |
| [Basket and checkout](basket-and-checkout.md) | Customers add items to a basket kept in `localStorage`, check their postcode and delivery date on the basket page, and pay on Stripe Checkout. The API Lambda re-validates and re-prices the order before creating the Stripe session. |
| [Order recording](order-recording.md) | After payment, Stripe calls the webhook Lambda, which checks the delivery address against the postcode the customer entered, saves the order to DynamoDB and emails the baker an alert when something needs attention. |
| [Order summary](order-summary.md) | The success page calls `GET /api/order` to show the items, totals, delivery date and postcode district for the order just paid, without any personal details. |

## Customer journey

The customer moves left to right through the site and Stripe. The baker's side starts when Stripe reports the payment to the webhook.

```mermaid
graph LR
    Menu["Menu pages (/menu/)"] -->|"add to basket"| Basket["Basket page (/basket/)"]
    Basket -->|"POST /api/checkout"| Api["API Lambda"]
    Api -->|"creates Checkout Session"| Stripe["Stripe Checkout"]
    Stripe -->|"paid"| Success["Success page (/order/success/)"]
    Stripe -->|"cancelled"| Cancelled["Cancelled page (/order/cancelled/)"]
    Success -->|"GET /api/order"| Api
    Stripe -->|"checkout.session.completed"| Webhook["Webhook Lambda"]
    Webhook -->|"saves order"| Table["DynamoDB cakesite-orders"]
    Webhook -->|"address or payment problems"| Alerts["SNS cakesite-alerts email"]
```

The menu pages and the basket page are static HTML built from `src/content/menu/` and `src/data/delivery.json`. Everything that touches money or customer details goes through the two Lambdas described in [API Lambda](../systems/api-lambda.md) and [Webhook Lambda](../systems/webhook-lambda.md).

## Related pages

- [Architecture](../overview/architecture.md) for the components and build pipeline.
- [API](../api.md) for the endpoint contracts.
- [Security](../security.md) for trust boundaries and how customer data is handled.
