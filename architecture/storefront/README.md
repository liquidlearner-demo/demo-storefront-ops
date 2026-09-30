# Storefront

The shop is four Go services behind one API gateway, one PostgreSQL database shared by
two of them, and one external dependency, the Paylinity card payment provider. The
boundary: everything a customer's browse, add-to-cart and checkout request touches, up
to and including the call to Paylinity. Paylinity itself, and the systems that watch the
shop (Prometheus, Grafana, Loki), are outside it. Code for the four services lives in the
`storefront` repository; there is one environment, production.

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
customer -> gateway -> catalog-service -----> postgres (storefront_db)
                    \-> checkout-service --/      ^
                              \-> payments-service -> Paylinity (external)
```

- `checkout-service` calls `catalog-service` for product data and `payments-service`
  to take payment, and reads and writes `storefront_db` directly for carts and orders.
- `catalog-service` and `checkout-service` share the one database, so a lock or
  connection-pool problem on `storefront_db` surfaces in both at once, and a customer
  sees it as failed checkouts and slow browsing together.
- `payments-service` is the only caller of Paylinity. It times out slow provider calls
  (the value is a constant in payments-service's source) and returns an error to
  checkout, so a slow provider shows up as checkout 5xx three hops from the cause. The
  `paylinity` skill covers reading that.

### Database

`storefront_db` on PostgreSQL 16, host `postgres`, port 5432, application role
`storefront`. Products and inventory belong to catalog; carts and orders to checkout.
Both services keep their own connection pools, reported per service as
`db_connections_open`.

### Paylinity

Third-party payment provider handling charge authorisation and settlement. The catalog's
External Provider entry carries its API endpoint and status page. The shop has no
merchant-dashboard access from incident.io; the Payments team has it.

## Observability

- **Metrics**: every service exposes Prometheus metrics. The ones responders read most:
  `http_request_duration_seconds` (per service, with `status_code`),
  `upstream_request_duration_seconds` (per hop, labelled `service` and `upstream`),
  `db_connections_open` (per service, with `state`), and from the Postgres exporter
  `pg_blocked_waiting_on_lock` and `pg_long_running_txn_oldest_seconds`.
- **Dashboards**: Grafana, folder "Storefront", with Prometheus and Loki as data sources.
- **Logs**: container stdout shipped to Loki by Promtail, labelled by service.
- **Alerts**: defined in Prometheus and routed through Alertmanager. The root-cause
  alert for each failure fires before the symptom alerts do, and the pairing is what
  the `checkout-errors` skill starts from:

| Alert | Fires when | Names |
|---|---|---|
| `GatewayHighErrorRate` | gateway 5xx over 5%, delayed so a cause leads it | customer impact |
| `GatewayHighLatency` | gateway p95 elevated (warning) | general slowness |
| `CheckoutServerErrors` | checkout-service 5xx over 5% | failure inside checkout, or downstream |
| `CheckoutPaymentsLatency` | checkout to payments-service p95 over threshold | the payment path |
| `CheckoutDBPoolSaturation`, `CatalogDBPoolSaturation` | a service's pool mostly in use | database contention |
| `PaylinityRequestLatency` | payments-service to Paylinity p95 over threshold | the provider |
| `PostgresBlockedQueries`, `PostgresLongRunningTransaction` | sessions blocked on a lock, or a transaction open past a minute | a held lock |

Thresholds and `for` durations are in the alert rules, not here.

## Release flags

Capabilities in all four services are gated by release flags in **Flagship**, the
platform team's flag service, keyed `<service>.<capability>`. Flags are changed from its
console by the owning team, by Terraform for infrastructure-managed ones, and by the
marketing team's campaign tooling for promotions. Every change is in one log. The
`release-flags` skill owns reading it; Flagship is reachable to agents as an MCP
connection.
