# Storefront

The shop is four Go services behind one API gateway, one PostgreSQL database shared by
two of them, and one external dependency, the Paylinity card payment provider. The
boundary: everything a customer's browse, add-to-cart and checkout request touches, up
to and including the call to Paylinity. Paylinity itself, and the systems that watch the
shop (Prometheus, Grafana, Loki), are outside it. Code for the four services lives in the
`storefront` repository. Environments: `production`.

## Services and owners

| Service | Port | Does | Owner | Channel |
|---|---|---|---|---|
| `gateway` | 8080 | Reverse proxy in front of the other three; every customer request enters here | Platform | `#team-platform` |
| `catalog-service` | 8081 | Product catalog: listings, categories, search | Storefront | `#team-storefront` |
| `checkout-service` | 8082 | Carts, promotions and order placement | Storefront | `#team-storefront` |
| `payments-service` | 8083 | Charges cards through Paylinity | Payments | `#team-payments` |

Platform also owns networking and shared infrastructure, including the database and
the release-flag service. Payments owns the Paylinity relationship.

## Dependencies

```
customer -> gateway -+-> catalog-service --------------> postgres (storefront_db)
                     \-> checkout-service -+-> catalog-service
                                           +-> postgres (storefront_db)
                                           \-> payments-service -> Paylinity (external)
```

- `checkout-service` calls `catalog-service` for product data and `payments-service`
  to take payment, and reads and writes `storefront_db` directly for carts and orders.
- `catalog-service` and `checkout-service` share the one database, so a lock or
  connection-pool problem on `storefront_db` surfaces in both at once, and a customer
  sees it as failed checkouts and slow browsing together.
- `payments-service` is the only caller of Paylinity, and times out slow provider calls
  (the value is a constant in its source). The `paylinity` skill covers what a slow
  provider looks like from inside the shop.

### Database

`storefront_db` on PostgreSQL, host `postgres`, port 5432, application role
`storefront`. Products and inventory belong to catalog; carts and orders to checkout.
Both services keep their own connection pools, reported per service as
`db_connections_open`.

### Paylinity

Third-party payment provider handling charge authorisation and settlement. The
incident.io catalog's External Provider entry for Paylinity carries its API endpoint and
status page. The shop has no merchant-dashboard access from incident.io; the Payments
team has it.

## Observability

- **Metrics**: every service exposes Prometheus metrics. The ones responders read most:
  `http_request_duration_seconds` (per service, with `status_code`),
  `upstream_request_duration_seconds` (per hop, labelled `service` and `upstream`),
  `db_connections_open` (per service, with `state`), and from the Postgres exporter
  `pg_blocked_waiting_on_lock` and `pg_long_running_txn_oldest_seconds`.
- **Dashboards**: Grafana, folder "Storefront", with Prometheus and Loki as data sources.
- **Logs**: container stdout shipped to Loki by Promtail, labelled by service.
- **Alerts**: defined in the Prometheus alert rules, maintained by Platform, and routed
  through Alertmanager. Thresholds and `for` durations live in those rules, not here.
  The `for` durations are tuned so a cause alert leads its symptom alerts; the
  `checkout-errors` skill relies on that ordering, so a change to the rules should keep
  it.

| Alert | Fires when | Names |
|---|---|---|
| `GatewayHighErrorRate` | gateway 5xx rate over threshold, with a `for` long enough that a cause leads it | customer impact |
| `GatewayHighLatency` | gateway p95 over threshold (warning) | general slowness |
| `CheckoutServerErrors` | checkout-service 5xx rate over threshold | failure inside checkout, or downstream |
| `CheckoutPaymentsLatency` | checkout to payments-service p95 over threshold | the payment path |
| `CheckoutDBPoolSaturation`, `CatalogDBPoolSaturation` | a service's pool mostly in use | database contention |
| `PaylinityRequestLatency` | payments-service to Paylinity p95 over threshold | the provider |
| `PostgresBlockedQueries`, `PostgresLongRunningTransaction` | sessions blocked on a lock, or a transaction open past its threshold | a held lock |

## ServiceNow records

Change records, known errors and knowledge articles for the shop are kept in ServiceNow,
under ServiceNow's own names for our systems. Search by the middle column: searching by
our name where the two differ returns nothing, and that is not "no changes".

Last verified 2026-12-08 with the ServiceNow connection's `get_ci`. Re-check there and
correct this table when a name stops resolving.

| Ours | ServiceNow CI | ServiceNow support group |
|---|---|---|
| `checkout-service` | `checkout-service` | Storefront Engineering |
| `payments-service` | `payment-gateway` (the closest record; there is no `payments-service` CI) | Platform Ops |
| `storefront_db` | `storefront-db` | Platform Ops |
| `catalog-service` | none | |
| `gateway` | none; the CI named `GATEWAY` is an unrelated computer | |

The support group is who ServiceNow routes a record to. Ownership is the table under
"Services and owners" above, and the two can differ. The business services are
`Storefront` and `Payments`.

## Release flags

Capabilities in all four services are gated by release flags in **Flagship**, the
platform team's flag service, keyed `<service>.<capability>`. Changes come from the
owning team in its console, from Terraform for infrastructure-managed flags, and from
the marketing team's campaign tooling for promotions; every change is in one log.
Flagship is reachable to agents as an MCP connection, and the `release-flags` skill owns
reading it.
