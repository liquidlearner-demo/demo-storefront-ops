# Architecture

Facts about what runs where, for a responder mid-incident and an agent grounding itself
before it debugs. Procedures live in the skills; this corpus owns names, owners and
dependencies.

| System | What it is | Doc |
|---|---|---|
| storefront | The shop: gateway, catalog, checkout and payments services, their shared Postgres database, and the Paylinity payment provider behind them | [storefront/](./storefront/README.md) |

## Where do I look?

| Question | Owning file |
|---|---|
| Which service does what, and which team owns it | [storefront](./storefront/README.md#services-and-owners) |
| Where the code lives | [storefront](./storefront/README.md) (opening paragraph) |
| What depends on what, and what a failure in one looks like from the others | [storefront](./storefront/README.md#dependencies) |
| Database host, role, and which service owns which tables | [storefront](./storefront/README.md#database) |
| Where metrics, logs and alerts come from | [storefront](./storefront/README.md#observability) |
| What the release flags are and who changes them | [storefront](./storefront/README.md#release-flags), and the `release-flags` skill for reading them |
