# Delivery rules

Active contributors: jonathangraye

The delivery rules are the settings in `src/data/delivery.json` and the functions in `src/lib/order-rules.ts` that apply them: postcode checks, delivery dates, lead times, limits and the full order validation. The same module runs at build time in Astro pages, in the browser on the basket page, and in both Lambdas, so every part of the site applies the same rules.

## Purpose

Delivery settings are data, so changing a fee, a zone or a delivery day is a JSON edit rather than a code change. The functions in `src/lib/order-rules.ts` turn that data into answers ("is this postcode in a zone?", "can we deliver on this date?") and into site copy ("Tuesday to Saturday"). `validateOrder()` combines all of the checks and is the single source of truth for whether an order can be placed.

## Key abstractions

| Name | File | Description |
| --- | --- | --- |
| Delivery settings | `src/data/delivery.json` | The current settings: zones, weekdays, lead time, booking window, blackout dates and limits. |
| `DeliveryRules` | `src/lib/order-rules.ts` | Type for the whole settings object. |
| `DeliveryZone` | `src/lib/order-rules.ts` | One zone: `id`, `name`, `feePence`, `districts`. |
| `OrderLine` | `src/lib/order-rules.ts` | A priced basket line: `id`, `variantId`, `name`, `variantLabel`, `unitPence`, `qty`. |
| `ValidOrder` | `src/lib/order-rules.ts` | A passed order: `lines`, `subtotalPence`, `zone`, `postcode`, `deliveryDate`, `notes`. |
| `OrderResult` | `src/lib/order-rules.ts` | `{ ok: true, order }` or `{ ok: false, errors }`. |
| `validateOrder()` | `src/lib/order-rules.ts` | Checks a raw order against the catalog and rules and returns an `OrderResult`. |

## Settings in `src/data/delivery.json`

| Field | Type | Current value | Meaning |
| --- | --- | --- | --- |
| `minLeadDays` | number | `2` | Minimum days between today and delivery, whatever is in the basket. |
| `maxAdvanceDays` | number | `60` | How far ahead a customer can book, counted from today. |
| `deliveryWeekdays` | number[] | `[2, 3, 4, 5, 6]` | ISO weekdays (1 = Monday, 7 = Sunday). Currently Tuesday to Saturday. |
| `blackoutDates` | string[] | `["2026-12-25", "2026-12-26"]` | `YYYY-MM-DD` dates with no deliveries. |
| `minOrderPence` | number | `1500` | Minimum subtotal before the delivery fee (£15.00). |
| `maxQuantityPerLine` | number | `20` | Largest quantity for one basket line. |
| `maxNotesLength` | number | `450` | Longest delivery note, after trimming. |
| `zones` | `DeliveryZone[]` | see below | Delivery areas. |

| Zone `id` | `name` | `feePence` | `districts` |
| --- | --- | --- | --- |
| `zone-a` | Zone A (placeholder) | `400` | `XX1`, `XX2` |
| `zone-b` | Zone B (placeholder) | `700` | `XX3`, `XX4` |

The zones are placeholders. `XX` is not a real UK postcode area, but `XX1 1AA` passes the format check, which makes it handy for testing. Replacing them is on the going-live checklist in `README.md`. See [Configuration](../reference/configuration.md).

Code reads the file by importing it as JSON and assigning it to the `DeliveryRules` type, for example `const rules: DeliveryRules = deliveryJson;` in `lambda/checkout.ts`, `lambda/webhook-handler.ts` and `src/scripts/basket-page.ts`. TypeScript checks the shape at compile time; there is no runtime validation of the file.

## The date model

All dates are `YYYY-MM-DD` strings. Two internal helpers do the arithmetic:

- `toDayNumber(iso)` checks the format against `ISO_DATE_RE`, builds `Date.UTC(y, m - 1, d)`, rejects impossible dates such as `2026-02-30` by checking the result round-trips, and returns whole days since 1 January 1970. It returns `null` for anything invalid.
- `fromDayNumber(day)` turns a day number back into `YYYY-MM-DD`.

Because day numbers are UTC midnights, adding days never crosses a daylight-saving change. "Today" is the one place real time zones matter, and `ukToday()` takes it from Europe/London. A Lambda running in UTC and a customer's browser abroad both see the UK date. Strings are compared directly (`date < earliest`), which works because the format sorts in date order.

Functions that depend on today take `now: Date = new Date()` as their last parameter, so tests can fix the clock.

## Functions

| Function | Returns | Behaviour and edge cases |
| --- | --- | --- |
| `normalisePostcode(raw)` | `string \| null` | Uppercases, removes all whitespace, tests against `POSTCODE_RE` (`/^[A-Z]{1,2}\d[A-Z\d]?\d[A-Z]{2}$/`), then puts one space before the last three characters. `'bs14dj'` becomes `'BS1 4DJ'`, `' sw1a  1aa '` becomes `'SW1A 1AA'`. This checks the format only, not whether the postcode exists. `'BS1'` alone returns `null`. |
| `findZone(postcode, rules)` | `DeliveryZone \| null` | Takes the text before the first space as the district and returns the first zone whose `districts` contain it. Zone districts are uppercased before comparing, so `"bs2"` in the JSON still matches. Matching is on the whole district: `BS10 1AA` does not match `BS1`. Expects a normalised postcode. |
| `weekdayName(isoWeekday)` | `string` | `'Monday'` for 1 up to `'Sunday'` for 7, or `''` outside that range. |
| `ukToday(now?)` | `string` | Today's date in Europe/London as `YYYY-MM-DD`, from `Intl.DateTimeFormat(...).formatToParts()`. At 23:30 UTC on 30 June it returns 1 July, because the UK is on BST. |
| `isoWeekday(iso)` | `number` | 1 (Monday) to 7 (Sunday), or `0` for an invalid date. |
| `formatDeliveryDate(iso)` | `string` | A long English date with weekday, day, month and year, such as "Friday, 6 November 2026" (the exact punctuation comes from the runtime's ICU data), formatted in UTC so the day can't shift. Returns the input unchanged if it isn't a valid date. |
| `deliveryDaysSentence(rules)` | `string` | "We deliver on Tuesdays, Wednesdays, Thursdays, Fridays and Saturdays." Sorts the weekdays and joins them with `Intl.ListFormat`. It does not remove duplicates. |
| `deliveryDaysRange(rules)` | `string` | A short form for headings. Removes duplicates and sorts. Seven days gives `'every day'`; three or more consecutive days give `'Tuesday to Saturday'`; anything else is a list such as `'Fridays and Saturdays'`. |
| `basketLeadTime(itemIds, catalog)` | `number` | The largest `leadTimeDays` among the items, `0` for unknown ids and `0` for an empty list. It does not apply `minLeadDays`; `deliveryWindow()` does. |
| `deliveryWindow(leadTimeDays, rules, now?)` | `{ earliest, latest }` | `earliest` is UK today plus `max(minLeadDays, leadTimeDays)`. `latest` is today plus `maxAdvanceDays`, or `earliest` if that is later. It does not skip non-delivery weekdays or blackout dates, so `earliest` can be a day with no deliveries. The basket page uses it for the date input's `min` and `max`. |
| `checkDeliveryDate(date, leadTimeDays, rules, now?)` | `string \| null` | A customer-facing error or `null`. Checks in this order: valid date, not before `earliest`, not after `latest`, a delivery weekday, not a blackout date. Only the first failure is returned. |
| `validateOrder(input, catalog, rules, now?)` | `OrderResult` | Runs every check and either returns a `ValidOrder` priced from the catalog or a list of every error found. See below. |

`POSTCODE_RE`, `ISO_DATE_RE`, `DAY_MS`, `MAX_LINES` and `WEEKDAYS` are module constants and are not exported.

## How `validateOrder()` works

`validateOrder()` accepts `unknown` input because it receives the parsed JSON body of a public API request. It reads `items`, `postcode`, `deliveryDate` and `notes`, and ignores any other field, including any price the browser sends.

```mermaid
graph TD
  Start["validateOrder(input)"] -->|not an object| Invalid["errors: Invalid order."]
  Start -->|object| Items{"items array?"}
  Items -->|missing or empty| Empty["Your basket is empty."]
  Items -->|more than 30| TooMany["Up to 30 different items"]
  Items -->|1 to 30| Lines["parseLine() for each, reject duplicates"]
  Empty --> Postcode
  TooMany --> Postcode
  Lines -->|valid lines| Postcode["normalisePostcode() then findZone()"]
  Postcode --> DateCheck["checkDeliveryDate() with basketLeadTime() of valid lines"]
  DateCheck --> Notes["notes: string or null, trimmed, length limit"]
  Notes --> MinOrder["subtotal of valid lines at least minOrderPence"]
  MinOrder -->|any errors| Fail["ok: false, errors"]
  MinOrder -->|no errors| Pass["ok: true, ValidOrder"]
```

Apart from the first shape check, every check runs even when an earlier one fails, so the customer sees all of the problems at once. Some details:

- **Lines.** `parseLine()` requires an object with string `id` and `variant`. It looks the item up with `Object.hasOwn(catalog.items, id)` so keys like `__proto__` are treated as unknown. The item must exist and be `available`, the variant must exist, and `qty` must be an integer from 1 to `maxQuantityPerLine`. The string `'2'` is rejected. Two lines with the same item and variant are rejected as a duplicate, since the basket stores one line per variant.
- **Lead time.** The date check uses the longest lead time among the lines that passed. If no line passed, it falls back to `minLeadDays`.
- **Notes.** `null` and missing notes are fine. Any other non-string is an error. The trimmed text is what gets measured and returned.
- **Minimum order.** Checked against the subtotal of the valid lines, before the delivery fee, and only when at least one line is valid. An empty basket gets "Your basket is empty." instead.
- **Result.** On success the order holds the normalised postcode, the matched zone, the trimmed notes and the date as sent. `subtotalPence` is the sum of `unitPence * qty`.

### Validation errors

These are the exact strings `validateOrder()` can return, with the current settings filled in. Customers see them as-is, in the basket page error list or in the API's `{ "errors": [...] }` response.

| Check | Error |
| --- | --- |
| Input is not an object | `Invalid order.` (returned alone) |
| `items` missing, not an array or empty | `Your basket is empty.` |
| More than 30 lines (`MAX_LINES`) | `Orders can have up to 30 different items.` |
| Line is not an object, or `id`/`variant` not strings | `Invalid basket item.` |
| Unknown or unavailable item | `An item in your basket is no longer available. Please remove it and try again.` |
| Unknown variant | `<item name>: that option is no longer available.` |
| Quantity not an integer from 1 to `maxQuantityPerLine` | `<item name>: quantity must be between 1 and 20.` |
| Same item and variant twice | `<item name> (<variant label>) is in your basket twice.` |
| Postcode missing or wrong format | `Enter a valid UK postcode.` |
| Postcode not in any zone | `Sorry, we don't deliver to <postcode> yet.` |
| Date missing, not a string, malformed or impossible | `Choose a delivery date.` |
| Date before the earliest date | `The earliest we can deliver this order is <formatted date>.` |
| Date after the latest date | `We take orders up to 60 days ahead. Choose a date on or before <formatted date>.` |
| Not a delivery weekday | `We don't deliver on <Weekday>s. We deliver on Tuesdays, Wednesdays, Thursdays, Fridays and Saturdays.` |
| Blackout date | `We aren't delivering on <formatted date>. Please choose another date.` |
| Notes present but not a string | `Invalid notes.` |
| Notes too long after trimming | `Notes can be up to 450 characters.` |
| Subtotal below `minOrderPence` | `The minimum order is £15.00 before delivery.` |

`lambda/checkout.ts` adds its own errors before validation runs (`Order is too large.` for bodies over 20,000 bytes, `Invalid request.` for bad JSON). See [API](../api.md).

## Where each function is used

| Function or data | Used in |
| --- | --- |
| `src/data/delivery.json` | `src/layouts/Base.astro`, `src/components/TrustStrip.astro`, `src/pages/index.astro`, `src/pages/basket.astro`, `src/pages/delivery.astro`, `src/pages/menu/[id].astro`, `src/scripts/basket-page.ts`, `lambda/checkout.ts`, `lambda/webhook-handler.ts`, `tests/order-record.test.ts`, `tests/webhook.test.ts` |
| `normalisePostcode()` | `src/scripts/basket-page.ts` (live postcode message), `lambda/order-record.ts` (`checkAddress()`), `lambda/order-summary.ts` (postcode district for the success page), `validateOrder()` |
| `findZone()` | `src/scripts/basket-page.ts` (delivery fee and postcode message), `lambda/order-record.ts` (`checkAddress()`), `lambda/webhook.ts` (zone names in alerts), `validateOrder()` |
| `weekdayName()`, `isoWeekday()` | Only inside `src/lib/order-rules.ts` |
| `ukToday()` | Inside `deliveryWindow()`; tested directly |
| `formatDeliveryDate()` | `src/pages/delivery.astro` (closed dates), `src/scripts/order-summary.ts`, `lambda/session.ts` (Stripe custom text and payment description), `lambda/webhook.ts` (alerts and the `[CHECK ADDRESS]` description), `checkDeliveryDate()` |
| `deliveryDaysSentence()` | `src/pages/index.astro`, `src/pages/basket.astro`, `checkDeliveryDate()` |
| `deliveryDaysRange()` | `src/layouts/Base.astro` (announcement bar), `src/components/TrustStrip.astro`, `src/pages/delivery.astro`, `src/pages/menu/[id].astro` |
| `basketLeadTime()` | `src/scripts/basket-page.ts`, `validateOrder()` |
| `deliveryWindow()` | `src/scripts/basket-page.ts` (date input limits), `checkDeliveryDate()` |
| `checkDeliveryDate()` | `src/scripts/basket-page.ts` (live date message), `validateOrder()` |
| `validateOrder()` | `src/scripts/basket-page.ts` (before calling the API), `lambda/checkout.ts` (before creating the Stripe session) |
| `ValidOrder` type | `lambda/session.ts`, `tests/session.test.ts` |

## Tests

`tests/order-rules.test.ts` uses its own rules (30-day window, blackout on 12 November 2026, quantity limit 10, notes limit 50, one zone with districts `BS1` and `bs2`), a three-item catalog including an unavailable item, and a fixed clock of Monday 2 November 2026, 10:00 UTC. It covers:

- `normalisePostcode()`: formatting with and without spaces, and rejecting `hello`, `BS1` and an empty string.
- `findZone()`: case-insensitive district match, and no match for `BS10` or `BS3`.
- `ukToday()`: BST at the end of June moves to the next day; 31 December at 23:30 UTC stays on 31 December.
- `checkDeliveryDate()`: accepting a date after the lead time, rejecting dates inside it, Sundays, blackout dates, dates beyond the window, `06/11/2026` and `2026-02-30`.
- `validateOrder()`: a valid order priced from the catalog with trimmed notes; ignoring a `pricePence` sent by the browser; bad shapes (`null`, a string, empty items, numeric notes); unknown, unavailable, `__proto__` and `constructor` ids and unknown variants; quantities `0`, `-1`, `1.5`, `11` and `'2'`; duplicate lines; postcodes outside the area and invalid ones; the longest lead time in a mixed basket; the minimum order and notes length.
- `deliveryDaysRange()`: consecutive runs (including unsorted input), non-consecutive lists and every day.

See [Testing](../how-to-contribute/testing.md).

## Integration points

- **Catalog.** `validateOrder()` and `basketLeadTime()` read prices, availability and lead times from the [Catalog](catalog.md).
- **Checkout.** A `ValidOrder` is the input to `buildSessionParams()` in `lambda/session.ts`, which copies the date, postcode and zone id into Stripe metadata. See [Basket and checkout](../features/basket-and-checkout.md).
- **Order recording.** The webhook uses `normalisePostcode()` and `findZone()` to compare the checked postcode with the Stripe delivery address. See [Order record](order-record.md).
- **Site copy.** Pages generate delivery text from the same data, so the announcement bar and the delivery page can't disagree with what validation enforces. See [Storefront](../systems/storefront.md).

## Entry points for modification

To change zones, fees, days or limits, edit `src/data/delivery.json` and deploy; the pages, basket and Lambdas all pick up the change from the same build. To add a new rule, add the field to `DeliveryRules`, the value to `src/data/delivery.json`, and the check to `validateOrder()` (or `checkDeliveryDate()` for dates), then add a case to `tests/order-rules.test.ts`, which builds its own `DeliveryRules` object and will need the new field.

## Key source files

| File | Purpose |
| --- | --- |
| `src/data/delivery.json` | Current delivery settings and zones |
| `src/lib/order-rules.ts` | Types, date helpers, postcode and zone checks, `validateOrder()` |
| `src/scripts/basket-page.ts` | Runs the checks live in the browser |
| `lambda/checkout.ts` | Runs `validateOrder()` on the server |
| `tests/order-rules.test.ts` | Tests for postcodes, zones, dates and validation |
