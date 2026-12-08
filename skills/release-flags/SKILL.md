---
name: release-flags
description: >
  Read and act on the shop's release flags in Flagship, the platform team's flag
  service. Use whenever flags, rollouts, kill switches or "what changed on <service>"
  come up for gateway, catalog, checkout or payments.
metadata:
  incident-io-plugin-version: "1.20261208.683"
---

# Release flags

Every flag in Flagship is keyed `<service>.<capability>` and is in exactly one state:
**off**, **on**, or a **percentage rollout**. The consequence that matters: the state
is what customers get, so it is the thing to reason from, and a flag whose definition
says `enabled: true` with a 0% rollout serves nobody. Read `state`, not `enabled`.

Every mutation, by whoever and however, is one entry in a single change log with the
actor, the route it came through, the before and after states, and a reason. That log
answers "which flags changed on this service" in one call. Deploys are not in it, and
nothing in this plugin reads deploy history, so say so when a deploy is the question.

This skill covers reading and acting on flags. What each service does and who owns it is
the `storefront` architecture doc (`$PLUGIN_ROOT/architecture/storefront/README.md`);
deciding whether a flag change caused an incident is `checkout-errors`, which leans on
this skill and supplies its anchor and window.

## Vocabulary

- **Actors** are usernames (`m.reyes`), `terraform`, or `campaigns-bot on behalf of
  <user>`. The last one is the marketing team's campaign tooling switching a
  promotion on for someone in marketing: a real, intended change, made by people who
  do not watch service dashboards.
- **`via`** says the route: `console` (a person in the flags console), `terraform`
  (an infrastructure change, reviewed in a PR), `campaigns-bot`, or `incident.io`
  (an agent acting on a responder's request, through this skill).
- `from: "(created)"` is the flag being defined, usually shipped dark. It is a code
  deploy, not a behaviour change, unless `to` is anything other than `off`.
- **Owner** is the team, not a person: Platform, Storefront or Payments.

## Where things are

| Need | Where |
|---|---|
| What changed on a service, in a window | the Flagship connection's `flag_changes` with `service` and `since` |
| One flag's history | `flag_changes` with `flag`, or `flag_show` for definition plus history |
| Is a capability on, and for whom | `flag_show`: read `state` and `targeting` |
| Which flags exist for a service | `flag_list` with `service` |
| A change that went through change management | not in Flagship. ServiceNow, where the session has it, searched by the names in the `storefront` architecture doc |
| Switch a flag off | `flag_disable`, gated below |
| Switch a flag on, or change a rollout | not available here: the owning team, in the flags console |
| A team's channel | the `storefront` architecture doc; where it isn't in the session, name the team and say the channel is unlooked-up |

Service names are the deployable names: `gateway`, `catalog-service`,
`checkout-service`, `payments-service`. `since` takes an RFC3339 time or a duration
(`2h`, `7d`). A duration is measured from now, so when a caller gives you an anchor,
pass the anchor minus its window as RFC3339.

Where the session has no Flagship connection, every read here is `unchecked`: say so,
and route the question to the owning team, who have the flags console. Where
`flag_disable` is not in the session (it is off unless an administrator allowed it,
and never available to an unattended investigation), draft the switch-off, flag, reason
and since when, for the owner, and say it was not done.

## Reading results

- **An empty `changes` list is confirmed absence**: nothing changed on that service in
  the window. Say "no flag changes on checkout in the window", and mean it.
- **A tool error or an unreachable connection is not absence.** Report the flag check
  as `unchecked`. Never let "the flag service didn't answer" read as "nothing changed".
- `minutes_ago` is measured from when the call ran. Compare `changed_at` to the
  incident's anchor time, not to now.
- A change to a percentage counts as a change: widening from 5% to 25% exposes five
  times the traffic to whatever the capability does.
- A flag that is on and old is not a suspect. Recency and direction are what make a
  flag change evidence.

## Common flows

**"What changed on <service> before this started?"**:
`flag_changes(service: "<service>", since: <the caller's anchor minus its window, as
RFC3339>)`. Quote every entry with its actor, route and reason; then say which, if any,
fall in the hour before the symptom and gate the failing path. If none do, that is the
finding. The flag log is half of "what changed": where the session has the ServiceNow
connection, also call `get_recent_changes` for the service's ServiceNow CI (the name
is in the `storefront` architecture doc). If the question gives no onset and the
default window is empty, search once more with `hours_back: 720`, and report an older
change as a planned change with its date, not as a verified recent deployment.

**"Is the multi-buy discount on?"** or any "is X on": `flag_show` by key; if you only
have a description, `flag_list` for the service and match on `description`. Answer with
the state, the targeting and the last change.

**"Who owns this flag?"**: `owner` from `flag_show`, then the team's channel from the
architecture doc.

## Switching a flag off

`flag_disable` takes effect immediately for all traffic, is recorded in the change log
under the reason you give, and there is no `flag_enable`: putting it back is the
owning team's job in their console. So before calling it:

1. **Is the timing right?** The flag went on, or widened, before the errors started, not
   after. A flag that changed after the first error is a red herring.
2. **Does it gate the failing path?** Match the capability in the flag's description to
   what is failing. A search-ranking flag does not explain checkout errors.
3. **Is someone asking for it?** In an investigation, nobody is: recommend it in the
   output and name the owner. In chat, a responder asking "turn it off" is the request;
   do it, with a reason that says what was failing and since when.
4. **Tell the owner.** Whoever switched it on did so on purpose, and the campaigns
   team in particular won't see the incident. Name their channel in your reply.

The result says whether the change propagated; if `propagation` is anything other than
`applied`, say so, because the flag is recorded off while the service may still be
serving it.

## Output

End every answer with:

- **Flag changes in window:** each entry as key, actor, via, from → to, changed_at,
  reason; or `none`; or `unchecked — <why>`
- **Relevant to the symptom:** which entries, and why; or `none`
- **Owner and channel:** one line

For a switch-off, add **Action:** done (before → after, and whether it propagated) |
drafted for the owner | not warranted, naming the gate that decided it.

## What this skill doesn't do

- **Evaluate a flag for one customer or cart.** There is no evaluation tool here. Say
  what the targeting rule is and name the owning team, who can evaluate it in their
  console.
- **Explain what a capability's code does.** Read the shop's code source for that.
