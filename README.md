# storefront-ops

The platform team's operational knowledge for the shop, as an incident.io plugin: skills
our agents follow when something breaks, and the architecture reference they lean on.
It syncs into incident.io from this repository and also installs into a coding agent,
so the procedure an agent follows at 3am is the one you can read here.

Register it in incident.io under the name `storefront-ops`. The repository name carries
`demo-` so nobody mistakes it for a product repo; the plugin name is what agents and the
Extensions page show, and it must not.

## Skills

| Skill | What it does |
|---|---|
| [`checkout-errors`](./skills/checkout-errors/SKILL.md) | Triage for customers failing to complete checkout: decides between a release-flag change, the payment provider and a database lock, with evidence for each. Runs at the start of checkout incidents. |
| [`release-flags`](./skills/release-flags/SKILL.md) | Read and act on release flags in Flagship: what changed on a service, whether a capability is on, who owns a flag, and switching one off. |
| [`paylinity`](./skills/paylinity/SKILL.md) | How the shop depends on Paylinity, how to tell a provider problem from one of ours, and what to do when it is them. |

## Architecture

[`architecture/storefront/README.md`](./architecture/storefront/README.md): the four services, the
teams that own them, the shared database and the external payment provider. Skills
reference it for names and owners rather than carrying their own copies.

## Connections

Every connection the skills call, and where it comes from in each place they run.

| Connection | Tools used | In incident.io | In a coding agent |
|---|---|---|---|
| **Flagship** (release flags) | `flag_list`, `flag_show`, `flag_changes`, `flag_disable` | An MCP connector under Nexus → Extensions, reached through the environment's proxy at `http://flags:8087/mcp` with a bearer token. `flag_disable` writes, so it arrives disabled; allow it for chat only. | Not wired up. The service only listens inside the environment's network. |
| **storefront metrics** (Prometheus, behind Grafana) | ask-style telemetry queries, PromQL | The Grafana telemetry source under Nexus → Telemetry, with its Prometheus data source selected | Not wired up |
| **storefront database** (Postgres) | blocking-session lookups | The Postgres telemetry source under Nexus → Telemetry (`storefront_db`) | Not wired up |
| The shop's code | reading checkout-service | The `storefront` repository as a code source | A checkout of the `storefront` repository |

When a connection is missing, the skills say what they could not check rather than
guess, so a partial setup degrades to stated gaps.

## Working in this repository

Read [`AGENTS.md`](./AGENTS.md) before editing. Skills follow the official incident.io
plugin's authoring conventions; the `skill-authoring` skill in that plugin owns them.
