---
name: checkout-errors
description: >
  Triage for checkout failures on the shop. Use whenever customers can't complete
  checkout in any way: checkout-service or gateway 5xx, the CheckoutServerErrors or
  GatewayHighErrorRate alerts, "orders are failing" reports. Not for slow but succeeding
  checkouts.
metadata:
  incident-io-plugin-version: "1.20261208.683"
---

# Checkout errors

checkout-service sits between the gateway and its dependencies: payments-service, which
calls Paylinity for every card payment; catalog-service, for product data; and the
storefront database, which it shares with catalog. The consequence that shapes this
procedure: **a checkout 5xx looks the same to a customer whether the cause is a change
inside checkout, a slow payment provider or a locked table.** This skill separates those
three, and names what it has not ruled out.

How the shop fits together is the `storefront` architecture doc
(`$PLUGIN_ROOT/architecture/storefront/README.md`); reading the flag service is the
`release-flags` skill; what Paylinity degradation looks like is the `paylinity` skill.
Lean on those rather than repeating them.

## Start from what the incident carries

The alert rules are tuned so a cause alert leads its symptom alerts, so the order they
fired in usually says which failure this is before you query anything:

| First alert to fire | Points at |
|---|---|
| `PaylinityRequestLatency`, then `CheckoutServerErrors` or `CheckoutPaymentsLatency` | the payment provider |
| `PostgresBlockedQueries`, then `CheckoutServerErrors`, `CatalogDBPoolSaturation` or `CheckoutDBPoolSaturation` | the database |
| `CheckoutServerErrors` alone, later `GatewayHighErrorRate` | a change inside checkout |

Two inputs come from the incident. Label either one inferred when the incident does not
carry it:

- **The anchor**: the time of the first alert. From a person, the time of the first failed
  order they saw; failing that, the incident's opening time.
- **The failing path**: what customers were doing when it failed, from the report's wording
  or the alert's labels (promo-code checkouts, address entry, payment). Where nothing
  names it, say the path is inferred from the evidence below.

## The three reads, together

Run these at the same time. Each is one call, and the answer is in how they compare. The
window is the two hours before the anchor. It is set here once; `release-flags` takes it
from this skill.

1. **What changed on checkout?** The Flagship connection's

   ```
   flag_changes(service: "checkout-service", since: <anchor minus two hours, as RFC3339>)
   ```

   Pass an RFC3339 time, not a duration: a duration is measured from now, which in a long
   incident misses the onset. Read the entries with `release-flags`: a flag that went from
   off to on, or widened its rollout, in the hour before the anchor is the lead candidate.

2. **Is the payment path slow?** Ask the **storefront metrics** datasource (Prometheus,
   behind Grafana):

   > p95 of `upstream_request_duration_seconds` from payments-service to
   > paylinity-provider, and from checkout-service to payments-service, from 30 minutes
   > before the anchor to now, against the hour before that.

   The provider hop over the `PaylinityRequestLatency` threshold (the alert rules own the
   number), sustained, puts the failure on the outbound Paylinity hop. Whether that is
   the provider itself or our path to it is `paylinity`'s call.

3. **Is the database blocked?**

   ```promql
   # Datasource: storefront metrics
   max(pg_blocked_waiting_on_lock)
   ```

   Above zero for longer than `PostgresBlockedQueries`'s `for` duration, with
   `db_connections_open` rising on catalog-service or checkout-service, is a held lock.
   Then, where the session has the **storefront database** datasource (Postgres):

   > Which session holds the lock the blocked sessions are waiting on, on which relation,
   > and since when?

Done when each read has a value or an explicit `unchecked`.

## What ServiceNow records

Changes that went through change management, and known errors with their workarounds,
are in ServiceNow. Neither Flagship nor the metrics show them, so a checkout question
answered from the three reads alone can miss a recorded change or a documented
workaround. Where the session has the ServiceNow connection, make these two calls
alongside the three reads:

- `get_recent_changes` for the CI behind each service on the failing path, with
  `hours_back` large enough to reach two hours before the anchor (it counts back from
  now, not from the anchor). When the question gives no onset ("what changed
  recently?") and that search is empty, search once more with `hours_back: 720` before
  answering, and report an older change as a planned change with its date, not as a
  verified recent deployment.
- `get_open_problems` with the failing service's name, and the provider's when the
  payment path is involved.

ServiceNow names our systems differently. The names to pass are in the `storefront`
architecture doc, under "ServiceNow records"; our service name where the two differ
returns nothing. Reading the results, including ServiceNow's timestamps, which are not
UTC, is the `servicenow-context` skill's where it is installed.

- **A change on the failing path whose window overlaps the anchor or ended shortly
  before it** is a candidate beside any flag change. Quote its number and window.
- **A known error whose description matches the symptom**: quote its number and its
  workaround as ServiceNow records it. Where the workaround names something this
  plugin has no route to (an endpoint, a restart), say in those words that nothing in
  this plugin can call it, so it cannot be applied or checked from here ("I have not
  called it" does not say that), and give this skill's own suggested action beside it.
- **No ServiceNow connection**: `unchecked — ServiceNow not connected`, never "no
  changes" or "no known error".

Done when both calls have a result or an explicit `unchecked`.

## Decide

Apply in order; the first rule that matches is the lead hypothesis. Keep the others as
ruled out, with the evidence that ruled them out. An `unchecked` read rules nothing out:
a rule that needs "no flag change" or "no lock" still matches when that read is
unchecked, but the lead then carries it, as in "payment provider; flag changes
unchecked", and the hypothesis stays under Not checked instead of Ruled out.
A ServiceNow change or known error that matches supports whichever rule it fits. When
none of the rules match and ServiceNow has one, name it as the open lead.

- **A checkout flag changed in the hour before the anchor and gates the failing path**:
  lead is *change-induced*. When the anchor is inferred from a phrase like "a few
  minutes ago" rather than read from an alert, a change within five minutes either side
  of it counts as before it; say the ordering is uncertain rather than ruling the
  change out on a minute's difference. Name the flag, who changed it, when, and the owning team from
  `flag_show`. Then the one slow step, bounded: two searches of the shop's code source, for
  the flag key and for the capability in its description, and, where the session has the
  **storefront logs** datasource (Loki, via Grafana), one search of checkout-service's logs
  around the anchor for the failing requests. Quote the code path if found; otherwise
  report the flag and stop. This step only sharpens the finding.
- **Provider hop over its threshold, no flag change, no lock**: lead is *the payment
  provider*. Hand to `paylinity`, which confirms whether it is the provider or our path
  to it; follow it through to its own Output block, which goes last in the reply, after
  this skill's.
- **Blocked sessions above zero with pool saturation**: lead is *a held lock on the
  storefront database*. Name the blocking session and how long it has held the lock, or
  say the session is unknown.
- **Two match at once**: report both, lead with whichever started first, and give the
  timings.
- **None match**: say so. Do not pick the most recent flag change because it is there.
  Name what this skill did not check, a code deploy without a flag (deploy history is not
  reachable from here) and a catalog-service failure, and hand back an open question.

## When a read can't be made

- No Flagship: the flag read is `unchecked — flag service unreachable`, never "no
  changes". Where the shop's code source is in the session, read recent commits to
  checkout-service and say that sees code, not flags.
- No metrics surface: judge the provider hop from `PaylinityRequestLatency` and
  `CheckoutPaymentsLatency` firing or not, and say that is all you had.
- No database surface: use the Postgres alerts alone, and mark the blocking session
  unknown.
- No logs surface: skip the log search and say so.
- No ServiceNow connection: the ServiceNow line is `unchecked`; the three reads stand
  on their own.

## Output

End with this block, in the reply itself:

- **Lead hypothesis:** change-induced | payment provider | database lock | undetermined
- **Evidence:** the flag entry, latency figures and lock reading you got, each with where
  it came from, or `unchecked — <why>`
- **ServiceNow:** the change and known-error records that bear on this, by number;
  `none found`, with the window searched; or `unchecked — <why>`
- **Ruled out:** the hypotheses the reads excluded, one line each; `none` when the lead
  is undetermined
- **Not checked:** deploys without a flag, catalog-service, and anything above that was
  `unchecked`
- **Suggested action and owner:** one line, naming the team; for a flag, whether to ask
  the owner to switch it off (`release-flags` has the gate)

Every field survives a skipped read: an unreadable source is Evidence, never silence.
