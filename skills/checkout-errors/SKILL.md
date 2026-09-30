---
name: checkout-errors
description: >
  Triage for customers failing to complete checkout on the shop: 5xx from
  checkout-service or the gateway, the CheckoutServerErrors and GatewayHighErrorRate
  alerts, "checkout is broken" or "orders are failing" reports. Run at the start of any
  such incident: it works out whether a release-flag change, the payment provider, or
  the database is behind the errors, and hands back evidence for each. Not for slow but
  succeeding checkouts with no errors.
---

# Checkout errors

checkout-service sits between the gateway and two dependencies: payments-service, which
calls Paylinity for every card payment, and the storefront database, which it shares with
catalog-service. The consequence that shapes this procedure: **a checkout 5xx is the
symptom of three unrelated failures**, and only one of them is checkout's own fault. A
change inside checkout, a slow payment provider, and a locked table all surface to
customers as the same failed order.

This skill decides which of the three it is. How the shop fits together is owned by
`architecture/storefront/README.md`; reading the flag service well is the `release-flags`
skill; what Paylinity degradation looks like and what to do about it is the `paylinity`
skill. Lean on those rather than repeating them.

## Start from what the incident carries

The alerts usually say which failure this is before you query anything, because the
root-cause alert fires before the symptom alerts:

| First alert to fire | Points at |
|---|---|
| `PaylinityRequestLatency`, then `CheckoutServerErrors` | the payment provider |
| `PostgresBlockedQueries`, then `CheckoutServerErrors` | the database |
| `CheckoutServerErrors` alone, later `GatewayHighErrorRate` | a change inside checkout |

Take the order of alerts and the time of the first one as inputs. Don't re-derive them.
If the incident came from a person rather than an alert, the time of the first failed
order they saw is the anchor; if there is none, use the incident's opening time and say
the window is inferred.

## The three reads, together

Run these at the same time. Each is cheap, and the answer is in how they compare.

1. **What changed on checkout?** The Flagship connection's `flag_changes` with
   `service: "checkout-service"` and `since` two hours before the anchor. Read the
   entries with the `release-flags` skill's rules: a flag that went from off to on, or
   widened its rollout, in the hour before the first error is the lead candidate.
2. **Is the payment path slow?** Ask the **storefront metrics** datasource (Prometheus,
   behind Grafana):

   > p95 of `upstream_request_duration_seconds` from payments-service to
   > paylinity-provider, and from checkout-service to payments-service, over the last
   > 30 minutes, compared with the hour before.

   Over three seconds at the provider hop, sustained, is the provider; see `paylinity`.
3. **Is the database blocked?**

   ```promql
   # Datasource: storefront metrics
   max(pg_blocked_waiting_on_lock)
   ```

   Anything above zero for more than a few seconds, alongside `db_connections_open`
   climbing on catalog-service or checkout-service, is a held lock. Say which table if
   the **storefront database** datasource (Postgres) can show the blocking session.

Done when you have a value or an explicit "unchecked" for all three.

## Decide

Apply in order; the first rule that matches is the lead hypothesis. Keep the others as
"ruled out" with the evidence that ruled them out.

- **A checkout flag changed within the hour before the anchor, and the errors are on the
  path that flag gates** (a promotion flag with promo-code checkouts failing, an address
  flag with address entry failing): lead is *change-induced*. Then read the code behind
  that capability in checkout-service (the shop's code source) and the service's logs
  for the failing requests, and quote the failing code path if you can find it. Name the
  flag, who changed it and when, and the owning team from `flag_show`.
- **Provider hop p95 over three seconds, no flag change, no lock**: lead is *the payment
  provider*. Hand to the `paylinity` skill's reading; the fix is not in our code.
- **Blocked queries above zero and pool saturation**: lead is *a held lock on the
  storefront database*. Name the blocking session and how long it has held the lock.
- **Two match at once** (a flag changed and the provider is slow): report both, lead
  with whichever started first, and say the timings.
- **None match**: say so. Do not pick the most recent flag change because it is there.
  Report the three reads and hand back an open question; the next step is the service's
  own logs around the anchor.

## When a read can't be made

- Flagship absent or failing: report the flag check as `unchecked — flag service
  unreachable`, never as "no changes". Fall back to the shop's change events and recent
  merges to checkout-service, which see code but not flags, and say that.
- No metrics surface: judge the provider hop from `CheckoutPaymentsLatency` and
  `PaylinityRequestLatency` firing or not, and say that is all you had.
- No database surface: use the Postgres alerts alone, and mark the blocking session
  unknown.

## Output

End with this block, in the reply itself:

- **Lead hypothesis:** change-induced | payment provider | database lock | undetermined
- **Evidence:** the flag entry, latency figures and lock reading you got, each with where
  it came from — or `unchecked — <why>`
- **Ruled out:** the other two, one line each
- **Suggested action and owner:** one line, naming the team; for a flag, whether to ask
  the owner to switch it off (see `release-flags` for the gate)

Every field survives a skipped read: an unreadable source is Evidence, never silence.
