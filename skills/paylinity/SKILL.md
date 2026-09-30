---
name: paylinity
description: >
  How the shop depends on Paylinity, the third-party card payment provider behind
  payments-service, and how to tell a Paylinity problem from one of ours. Use whenever
  payments are failing or slow, the PaylinityRequestLatency or CheckoutPaymentsLatency
  alerts fire, or charges time out. Not for refunds, disputes or looking up a specific
  charge: there is no merchant-dashboard access from here.
---

# Paylinity

Every card payment on the shop is a call from payments-service to Paylinity's charges
API, with a timeout of a few seconds (the exact value is a constant in
payments-service's source; read it there rather than quoting one from memory). The
consequence: **when Paylinity slows past that timeout, the failure surfaces three hops
away.** payments-service returns errors to checkout-service, checkout returns 5xx to
customers, and the gateway's error rate climbs, so the first thing a responder sees is
"checkout is failing", not "the provider is slow".

This skill covers recognising provider degradation and responding to it. Triage of
checkout errors in general is the `checkout-errors` skill, which calls this one when the
provider hop is the lead. The Payments team owns payments-service and the Paylinity
relationship; their channel is in `architecture/storefront/README.md`.

## What provider degradation looks like

The direct measurement is the hop from payments-service to the provider. Ask the
**storefront metrics** datasource (Prometheus, behind Grafana):

> p95 and p99 of `upstream_request_duration_seconds` where `service` is
> payments-service and `upstream` is paylinity-provider, over the last 30 minutes
> against the previous hour.

Read it like this:

- **Provider hop p95 over three seconds, sustained**, with payments-service's own
  handler time flat apart from that wait: the provider. This is what
  `PaylinityRequestLatency` measures, and it fires before the checkout symptoms.
- **Provider hop normal, checkout to payments slow**: the problem is in
  payments-service itself, not the provider. Look at its logs and recent changes.
- **Everything normal but charges failing with declines**: not degradation. Declines
  are the provider working; the question is why that card or cohort is declining, and
  it belongs to the Payments team.

Corroborate, don't rely on, Paylinity's public status page (linked from the External
Provider entry in the catalog). Provider status pages lag real degradation by minutes to
an hour; our upstream latency is the earlier signal. Quote both, and say which one you
saw first.

## Reading results

- Latency histograms are per hop. `upstream="payments-service"` measured from
  checkout-service is our service; `upstream="paylinity-provider"` measured from
  payments-service is theirs. Confusing the two attributes the outage to the wrong side.
- A retry doubles the load on a slow provider. The `payments.paylinity_retry_v2` flag
  (read it with the `release-flags` skill) retries a failed charge once; under provider
  latency that means two slow calls per checkout. It is not the cause, and switching it
  off is not a fix, but it explains why checkout latency is roughly double the provider's.
- No data for the provider hop is not "provider fine". It means payments-service isn't
  reporting; say so.

## What to do when it is them

- **Don't look for a fix in our code, and don't roll anything back.** Nothing in the
  shop changed; a deploy or flag flip now only adds noise to the timeline.
- **Say plainly that it is the provider, with the two numbers**: our hop latency and
  when it crossed the threshold, and what their status page said at that time.
- **Recommend customer-facing steps to the Payments team**: whether to show a payments
  banner (the `gateway.maintenance_banner` flag exists for planned work and is the
  wrong tool for this; say so if someone suggests it), and whether to raise it with the
  provider.
- **Watch for recovery on the same metric.** Two consecutive readings back under the
  threshold, and the checkout error rate following, is recovery. One reading is not.

## What this skill doesn't do

- **Look up a charge, a refund or a dispute.** There is no connection to Paylinity's
  merchant tools from here; the Payments team has it.
- **Decide whether checkout errors are the provider's at all.** That is
  `checkout-errors`, which compares the provider hop against flag changes and the
  database before landing here.
