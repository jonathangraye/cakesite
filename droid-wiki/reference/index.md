# Reference

These pages collect cakesite's settings, data shapes and dependencies in table form, for looking things up rather than reading end to end. Each table links back to the page that explains the behaviour behind it.

| Page | What it covers |
| --- | --- |
| [Configuration](configuration.md) | Every setting: delivery rules, site constants, menu front matter, local `.env`, Lambda environment variables, Terraform variables and outputs, state backends, GitHub Actions variables and secrets, SSM parameters, Stripe dashboard settings, Astro and TypeScript config. |
| [Data models](data-models.md) | Field tables for each shape that crosses a boundary: menu files, `catalog.json`, the stored basket, the checkout request and response, Stripe session parameters and metadata, the DynamoDB order record, the order summary and webhook responses. |
| [Dependencies](dependencies.md) | npm packages and where they are used, Terraform and its providers, GitHub Actions, external services, package counts and the Dependabot policy. |

For explanations rather than lookups, start with [Architecture](../overview/architecture.md) or [Getting started](../overview/getting-started.md).
