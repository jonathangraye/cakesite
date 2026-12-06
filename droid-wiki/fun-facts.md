# Fun facts

## Built in one afternoon

The first commit landed at 14:28 UTC on 1 November 2026 and the latest at 19:10 UTC the same day: 4 hours 42 minutes in total. In that time the repository went from a README to a storefront, two Lambdas, two Terraform stacks with 51 resources, a CI pipeline and 50 tests. See [Lore](lore.md) for the timeline and [By the numbers](by-the-numbers.md) for the counts.

## A newline that looked like a network problem

At 16:33 UTC, commit 3f2aa62 added a single `.trim()` to `lambda/stripe-key.ts`. The commit message explains that a trailing newline on the Stripe secret key breaks the auth header, and Stripe then reports it as a connection error rather than a bad key. The fix is still there today, with the comment "A trailing newline from copy-paste or a file makes Stripe fail with a misleading connection error." The webhook secret loader added later in the same file trims its value too.

## Postcodes that do not exist

The delivery zones in `src/data/delivery.json` cover the districts `XX1`, `XX2`, `XX3` and `XX4`. There is no `XX` postcode area in the UK, so as things stand no real customer can pass the postcode check. The zone names say "(placeholder)" and the README asks for real districts before launch. See [Cleanup opportunities](cleanup-opportunities.md).

## Fourteen allergens for a plant-based menu

`src/lib/menu-options.ts` lists all 14 allergens that UK food law requires businesses to declare, including crustaceans, fish and molluscs. Five of them (crustaceans, eggs, fish, milk and molluscs) are marked as animal-derived, and the menu schema in `src/content.config.ts` refuses them in an item's `allergens` list. They can still appear under `mayContain`, for shared-kitchen warnings.

## No TODOs, no deletions

A search of every tracked file for `TODO`, `FIXME` or `HACK` finds nothing. Ignoring case turns up one match, and it isn't a comment: Zod's entry in `package-lock.json` has a funding URL ending in `colinhacks`, the GitHub username of Zod's author. No file has ever been deleted or renamed either: every file added since the first commit is still in the tree.
