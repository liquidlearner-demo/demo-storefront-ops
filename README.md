# storefront-ops

The platform team's operational knowledge for the shop, as an incident.io plugin: skills
our agents follow when something breaks, and the architecture reference they lean on.
It syncs into incident.io from this repository and also installs into a coding agent.

Register it in incident.io under the name `storefront-ops`.

## Skills

| Skill | What it does |
|---|---|
| [`checkout-errors`](./skills/checkout-errors/SKILL.md) | Triage for checkout failures: decides between a release-flag change, the payment provider and a database lock, with evidence for each, and names what it did not check. |
| [`release-flags`](./skills/release-flags/SKILL.md) | Read and act on release flags in Flagship: what changed on a service, whether a capability is on, who owns a flag, and switching one off. |
| [`paylinity`](./skills/paylinity/SKILL.md) | How the shop depends on Paylinity, how to tell a provider problem from one of ours, and what to do when it is them. |

## Architecture

[`architecture/storefront/README.md`](./architecture/storefront/README.md): the four
services, the teams that own them, the shared database and the external payment
provider. Skills reference it for names and owners rather than carrying their own copies.

## Connections

Every connection the skills reach for, and where it comes from in each place they run.

| Connection | Used by | In incident.io | In a coding agent |
|---|---|---|---|
| **Flagship** (release flags): `flag_list`, `flag_show`, `flag_changes`, `flag_disable` | all three skills | An MCP connector under Nexus → Extensions, reached through a proxy at the flag service's internal address, `http://flags:8087/mcp`, with its bearer token. `flag_disable` writes, so it arrives disabled; allow it for chat only. | Not wired up: the flag service is reachable only from inside the production network. |
| **storefront metrics** (Prometheus, behind Grafana): ask-style queries and PromQL | `checkout-errors`, `paylinity` | The Grafana telemetry source under Nexus → Telemetry, with its Prometheus data source selected | Not wired up |
| **storefront logs** (Loki, behind Grafana) | `checkout-errors`, `paylinity` | The same Grafana telemetry source, with its Loki data source selected | Not wired up |
| **storefront database** (Postgres): the blocking-session question in `checkout-errors` | `checkout-errors` | The Postgres telemetry source under Nexus → Telemetry (`storefront_db`) | Not wired up |
| **ServiceNow** (change records and known errors): `get_recent_changes`, `get_open_problems` | `checkout-errors`, `paylinity` | The ServiceNow MCP connector under Nexus → Extensions. Optional: the skills report it unchecked when it is absent. | Not recorded in this repository |
| The shop's code source: recent commits and the code behind a flag | `checkout-errors` | The `storefront` repository as a code source | A checkout of the `storefront` repository |
| A web fetch, for Paylinity's status page | `paylinity` | Whatever the session provides; the skill says the page is unchecked otherwise | Same |

When a connection is missing, the skills say what they could not check rather than
guess, so a partial setup degrades to stated gaps.

## Working in this repository

Read [`AGENTS.md`](./AGENTS.md) before editing. Skills follow the official incident.io
plugin's authoring conventions; the `skill-authoring` skill in that plugin owns them.
