---
name: paylinity
description: >
  How the shop depends on Paylinity, the third-party card payment provider behind
  payments-service, and how to tell a Paylinity problem from one of ours. Use whenever
  payments are failing or slow, the PaylinityRequestLatency or CheckoutPaymentsLatency
  alerts fire, or charges time out. Not for refunds, disputes or looking up a specific
  charge.
metadata:
  incident-io-plugin-version: "1.20261208.683"
---

# Paylinity

Every card payment on the shop is a call from payments-service to Paylinity's charges
API, with a timeout (a constant in payments-service's source; read it there rather than
quoting one from memory). The consequence: **when Paylinity slows past that timeout, the
failure surfaces three hops away**, as checkout 5xx and a rising gateway error rate, so
the first thing a responder sees is "checkout is failing", not "the provider is slow".

This skill covers recognising provider degradation and responding to it. Deciding
whether checkout errors are the provider's at all is `checkout-errors`, which hands here
when the provider hop is the lead. It has read the hop's p95 by then and nothing else:
take the p99 and the status page here, and finish with this skill's Output block. The
Payments team owns payments-service and the Paylinity relationship; the `storefront`
architecture doc (`$PLUGIN_ROOT/architecture/storefront/README.md`) has their channel.

## What provider degradation looks like

The direct measurement is the hop from payments-service to the provider. Ask the
**storefront metrics** datasource (Prometheus, behind Grafana):

> p95 and p99 of `upstream_request_duration_seconds` where `service` is
> payments-service and `upstream` is paylinity-provider, from 30 minutes before the
> incident's anchor to now, against the hour before that.

Read it like this:

- **Provider hop over the `PaylinityRequestLatency` threshold, sustained** (the alert
  rules own the number), with payments-service's own handler time flat apart from that
  wait: the failure is on the outbound Paylinity hop. That says where it is, not yet
  whose it is. The hop is measured from payments-service, so it includes our own egress
  to the provider as well as the provider. Call it a provider outage only when something
  outside our measurement agrees, which from here is the status page (below). Until
  then report "outbound Paylinity hop, provider unconfirmed" and keep our egress path
  as the alternative.
- **Provider hop normal, checkout to payments slow**: payments-service itself. Look at
  its recent changes and, where the session has the **storefront logs** datasource
  (Loki, via Grafana), its logs around the anchor.

Where the session can fetch a web page, read Paylinity's public status page (its URL is
on the External Provider entry for Paylinity in the incident.io catalog) and quote it
with its timestamp. Status pages lag; our hop latency is the earlier signal, so say which
you saw first. Where nothing in the session can fetch it, say the status page is
unchecked.

## Reading results

- Latency histograms are per hop. `upstream="payments-service"` measured from
  checkout-service is our service; `upstream="paylinity-provider"` measured from
  payments-service is theirs. Confusing the two attributes the outage to the wrong side.
- An empty series with the datasource answering means payments-service isn't reporting.
  A failed query means the hop is `unchecked`. Neither means the provider is fine.
- Where the session has no metrics surface, judge from `PaylinityRequestLatency` firing
  or not, and say that is all you had.
- The retry flag (table below) retries a failed charge, so under provider latency each
  checkout makes more slow calls. It is not the cause and switching it off is not a fix,
  but it explains checkout latency running above the provider's. Read its state with
  `flag_show`; where Flagship isn't in the session, say the retry state is unknown.

## Flags this skill names

Last verified 2026-09-30. Re-resolve with `flag_list(service: "payments-service")` or
`flag_list(service: "gateway")` and write the corrected key back here.

| Flag | What it does |
|---|---|
| `payments.paylinity_retry_v2` | retries an idempotent charge on a provider 5xx or timeout |
| `gateway.maintenance_banner` | the banner for planned work; the wrong tool for a provider outage |

## What to do when it is them

- **Once the provider hop is the finding, don't reach for a rollback or a flag flip.**
  It adds a change to the timeline without touching the cause. Say so if one is proposed.
- **Say plainly where the failure is, with the numbers**: the hop latency, when it
  crossed the threshold, and what the status page said at that time, or that it was
  unchecked. "The provider" when the status page agrees; "the outbound Paylinity hop,
  provider unconfirmed" when it doesn't or couldn't be read.
- **Recommend customer-facing steps to the Payments team**, and whether to raise it with
  the provider. Unconfirmed, the recommendation is to confirm with the provider and
  check our egress, not to announce a provider outage.
- **Check for a known error before recommending anything about the provider.** Where
  the session has the ServiceNow connection, call `get_open_problems` for the provider
  and for the payment path's CI (its ServiceNow name is in the `storefront`
  architecture doc, under "ServiceNow records"). A known error's workaround, and
  anything it warns against, goes in the recommendation, quoted with its number. Where
  the session has no ServiceNow connection, say known errors are unchecked.
- **Watch for recovery on the same metric.** Two consecutive readings back under the
  threshold, with the checkout error rate following, is recovery. One reading is not.

## Output

End every answer with this block as the last lines of the reply, after any
`checkout-errors` or flag findings:

- **Provider state:** degraded | recovering | normal | unreadable
- **Attribution:** provider, confirmed by `<what>` | outbound Paylinity hop, provider
  unconfirmed | ours (payments-service) | not applicable
- **Evidence:** the hop p95 and p99 and when they crossed the threshold, and the status
  page reading, each with where it came from, or `unchecked — <why>`
- **Recommendation to Payments:** one line

## What this skill doesn't do

- **Look up a charge, a refund, a dispute, or why a card declined.** There is no
  connection to Paylinity's merchant tools from here; the Payments team has them.
- **Decide whether checkout errors are the provider's at all.** That is
  `checkout-errors`, which compares the provider hop against flag changes and the
  database before landing here.
