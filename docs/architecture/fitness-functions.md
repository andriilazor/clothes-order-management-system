# Architectural fitness functions

Automatic guards for the service boundaries designed in [aggregates-and-invariants.md](aggregates-and-invariants.md), [stateDiagram-order-lifecycle.md](stateDiagram-order-lifecycle.md) and [context-map.md](context-map.md).

Each service is one Python package under `services/<name>/src/<name>/` with the layers `domain`, `application`, `adapters.inbound`, `adapters.outbound` and `bootstrap`.

## 1. Static guards inside a service (FF-01..FF-04)

| ID | Guard name | Scope (layer / package) | Verifiable rule (technical predicate) | What AI / developer mistake does it stop? | Verification tool |
| --- | --- | --- | --- | --- | --- |
| FF-01 | Technology purity of the Domain layer | `ordering.domain`, `inventory.domain`, `payments.domain` | No module in `<service>.domain` imports `<service>.application`, `<service>.adapters`, `<service>.bootstrap`, `fastapi`, `starlette`, `pydantic`, `sqlalchemy`, `alembic`, `asyncpg`, `httpx` or `aiokafka`. | SQLAlchemy `Column` or Pydantic `BaseModel` added to `Order`, `Cart` or `StockReservation` "to save mapping code". | import-linter: `layers` and `forbidden` contracts in `pyproject.toml` (`uv run lint-imports`) |
| FF-02 | Encapsulation of invariants in aggregates and Value Objects | `ordering.domain`, `inventory.domain` | (a) Every `@dataclass` in `<service>.domain` (`Sku`, `Quantity`, `CartItem`, `Money`, `DeliveryAddress`, `StockLevel`, `PaymentDeadline`) has `__dataclass_params__.frozen is True`. (b) In the aggregates `Cart`, `Order`, `StockItem` and `StockReservation` every public attribute is a `property` with `fset is None`, and every key of an instance's `__dict__` starts with `_`. Protects invariant 1 (`Cart`: max 5 units per `Sku`), invariants 3–5 (`Order` changes state only through `place()`, `confirm()`, `complete()`) and invariant 6 (`StockItem`: reserved ≤ on hand − safety buffer). | A router sets `order.status = OrderStatus.CONFIRMED` and skips `InvalidOrderTransition`; a mutable `Quantity` lets `quantity.value = 7` bypass `QuantityLimitExceeded`. | pytest: `test_ff02_domain_value_objects_are_frozen`, `test_ff02_aggregates_have_no_public_setters` (`inspect`, `dataclasses`) |
| FF-03 | Isolation of the Application layer and use case encapsulation | `ordering.application`, `inventory.application` | (a) No module in `<service>.application` imports `<service>.adapters`, `<service>.bootstrap`, `fastapi`, `sqlalchemy`, `httpx` or `aiokafka`. (b) Every use case class in `<service>.application` (`AddItemToCart`, `RemoveItemFromCart`, `PlaceOrder`, `GetCart`, `ListOrders`; in Inventory `ReserveStockForOrder`, `ReleaseReservation`, `GetStockReservation`) is decorated with `typing.final` (`cls.__final__ is True`). | `PlaceOrder` imports `SqlOrderRepository` from `ordering.adapters.outbound.sql.repositories` instead of depending on the `OrderRepository` port; a use case is subclassed to "tweak" a rule. | import-linter (a); pytest `test_ff03_use_cases_are_final` (b) |
| FF-04 | Tightness of the Anti-Corruption Layer boundary (Lab 3) | `shipping.adapters.outbound.carrier` (Carrier → Shipping), `inventory.adapters.inbound.store_till` (Store till → Inventory) | (a) `shipping.domain`, `shipping.application` and `shipping.adapters.inbound` never import `shipping.adapters.outbound.carrier`; only `shipping.bootstrap` does. (b) `CarrierTranslator`, `CarrierHttpAdapter` and the carrier request/response types live in the private modules `_translator.py` and `_http_adapter.py` of that package; no module outside `shipping.adapters.outbound.carrier` imports them. (c) Every type in the signatures of `CarrierPort` (`typing.get_type_hints`) comes from `shipping.domain` (`Shipment`, `TrackingNumber`, `DeliveryStatus`). The same rules (a–c) apply to `inventory.adapters.inbound.store_till`. | `CarrierPort.hand_over()` returns the raw carrier response dict, so `awb` and `err: 104` spread into `Shipment` and its tests. | import-linter `forbidden` contracts (a, b); pytest `test_ff04_port_uses_domain_types` (c) |

## 2. Guards between services (FF-05)

| ID | Guard name | Scope (layer / package) | Verifiable rule (technical predicate) | What AI / developer mistake does it stop? | Verification tool |
| --- | --- | --- | --- | --- | --- |
| FF-05 | Isolation between microservices in code and in the database | All services in `services/*`: `ordering`, `inventory`, `payments` (and `shipping`, `billing`, `user` when added); shared library `coms_platform` | Code: (a) the packages `ordering`, `inventory`, `payments` are independent: no module of one imports any module of another; (b) `coms_platform` imports no service. Database: (c) every `ForeignKey` in `<service>.adapters.outbound.sql.tables.metadata` targets a table of the same `metadata`; (d) the service's database URL points to its own database (`ordering_db`, `inventory_db`, `payments_db`, `billing_db` from `deploy/postgres/init-databases.sql`); (e) in every database `SELECT count(*) FROM pg_extension WHERE extname IN ('dblink', 'postgres_fdw')` returns 0, so no query can JOIN across databases. | `inventory` imports `ordering.domain.order.Order` to read order lines instead of receiving them in `ReserveStockRequest`; Ordering JOINs `orders` with Inventory's stock table to show "sizes in stock". | import-linter `independence` and `forbidden` contracts (a, b); pytest `test_ff05_foreign_keys_stay_inside_service` (c); integration tests with Testcontainers PostgreSQL `test_ff05_service_uses_own_database`, `test_ff05_no_cross_database_extensions` (d, e) |

## 3. Dynamic and contract guards (FF-06..FF-07)

| ID | Guard name and type | Verifiable condition and threshold (SLO) | When it runs and what happens on a violation | Verification tool |
| --- | --- | --- | --- | --- |
| FF-06 | HTTP contract compliance with OpenAPI 3.1 (atomic, dynamic, triggered) | 100% of requests and responses of `/api/v1/stock-reservations*` match [`docs/contracts/openapi-inventory.yaml`](../contracts/openapi-inventory.yaml): HTTP status codes, required fields, JSON Schema limits (`Sku` pattern, `Quantity` 1–5, status `enum`) and `application/problem+json` matching the `ProblemDetails` schema for every error. | In CI during contract tests, before the Docker image is built; any mismatch fails the build. | Schemathesis (property-based requests generated from the contract) against the FastAPI app |
| FF-07 | Performance, reliability and idempotency of Ordering → Inventory (holistic, dynamic, continuous) | For `POST /api/v1/stock-reservations`: p95 < 400 ms; HTTP 5xx < 0.5% in a 5-minute rolling window; 0 duplicate reservations for a repeated request with the same `Idempotency-Key` (one `StockReservation` per `orderId`, reserved units unchanged). | Integration test in CI (duplicates); continuously in production through metrics. A breach raises an SLO alert and opens the circuit breaker in Ordering's Inventory client. | pytest with Testcontainers; OpenTelemetry metrics + Prometheus alert rule |

## 4. Guard placement: Ordering and Inventory

```mermaid
flowchart TB
    subgraph ORD["ordering service"]
        O_IN["ordering.adapters.inbound.http<br/>FastAPI router /api/v1/carts, /api/v1/orders"]
        O_APP["ordering.application<br/>PlaceOrder, AddItemToCart, ports<br/>FF-03: no adapters or frameworks, use cases final"]
        O_DOM["ordering.domain<br/>Cart, Order, Sku, Quantity<br/>FF-01: standard library only<br/>FF-02: frozen VOs, no setters"]
        O_OUT["ordering.adapters.outbound<br/>SQL repositories, InventoryHttpClient"]
        O_DB[("ordering_db")]
        O_IN --> O_APP --> O_DOM
        O_OUT --> O_APP
        O_OUT --> O_DB
    end

    subgraph INV["inventory service"]
        I_IN["inventory.adapters.inbound.http<br/>FastAPI router /api/v1/stock-reservations"]
        I_ACL["inventory.adapters.inbound.store_till<br/>FF-04: ACL types private, not in ports"]
        I_APP["inventory.application<br/>ReserveStockForOrder, ReleaseReservation<br/>FF-03"]
        I_DOM["inventory.domain<br/>StockItem, StockReservation, StockLevel<br/>FF-01, FF-02"]
        I_OUT["inventory.adapters.outbound<br/>SQL repositories"]
        I_DB[("inventory_db")]
        I_IN --> I_APP --> I_DOM
        I_ACL --> I_APP
        I_OUT --> I_APP
        I_OUT --> I_DB
    end

    TILL["Store till"] --> I_ACL

    O_OUT ==>|"ALLOWED: HTTP per openapi-inventory.yaml<br/>FF-06 contract, FF-07 SLO + Idempotency-Key"| I_IN
    O_DOM -.-x|"FORBIDDEN (FF-05): import between services"| I_DOM
    O_DB -.-x|"FORBIDDEN (FF-05): FOREIGN KEY or JOIN across databases"| I_DB
```
