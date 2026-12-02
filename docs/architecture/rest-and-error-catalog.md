# REST and error catalog

## 1. REST endpoint catalog

| Microservice | HTTP method and URI path | CQRS command / query | Initial state → target state | Success code | Safe? | Idempotent? |
| --- | --- | --- | --- | --- | --- | --- |
| Ordering | `POST /api/v1/carts/{cartId}/items` | `AddItemToCart` | `Cart` → `Cart` (item added) | 200 OK | No | Through Idempotency-Key |
| Ordering | `DELETE /api/v1/carts/{cartId}/items/{sku}` | `RemoveItemFromCart` | `Cart` → `Cart` (item removed) | 204 No Content | No | By definition |
| Ordering | `PUT /api/v1/carts/{cartId}/delivery` | `ChooseDeliveryAddressAndOption` | `Cart` → `Cart` (delivery details chosen) | 204 No Content | No | By definition |
| Ordering | `POST /api/v1/orders` | `PlaceOrder` | [*] → `Placed` | 201 Created + `Location: /api/v1/orders/{orderId}` | No | Through Idempotency-Key |
| Ordering | `POST /api/v1/orders/{orderId}/cancellation` | `CancelOrder` | `Placed` / `Confirmed` → `Cancelled` | 200 OK | No | Through Idempotency-Key |
| Ordering | `GET /api/v1/orders/{orderId}` | `GetOrderStatus` | — | 200 OK | Yes | By definition |
| Ordering | `GET /api/v1/orders` | `ListOrders` | — | 200 OK | Yes | By definition |
| Inventory | `POST /api/v1/stock-reservations` | `ReserveStockForOrder` | [*] → `Reserved` | 201 Created + `Location: /api/v1/stock-reservations/{stockReservationId}` | No | Through Idempotency-Key |
| Inventory | `POST /api/v1/stock-reservations/{stockReservationId}/releases` | `ReleaseReservation` | `Reserved` → `Released` | 200 OK | No | Through Idempotency-Key |
| Inventory | `GET /api/v1/stock-reservations/{stockReservationId}` | `GetStockReservation` | — | 200 OK | Yes | By definition |

`Placed → Confirmed` (`ConfirmOrder`) and `Placed → Rejected` (`RejectOrder`) have no endpoint: they are run by Ordering policies on the events `PaymentAuthorised`, `StockReservationFailed` and `PaymentAuthorisationRejected`.

### HATEOAS links in `GET /api/v1/orders/{orderId}`

| Order state | `_links` |
| --- | --- |
| `Placed` | `self`, `cancel` |
| `Confirmed` | `self`, `cancel` |
| `Dispatched`, `Completed`, `Cancelled`, `Rejected` | `self` |

### Collection: `GET /api/v1/orders`

| Item | Specification |
| --- | --- |
| Paging strategy | Keyset (cursor) pagination on `(placedAt DESC, orderId DESC)` |
| Parameters | `cursor` (opaque, Base64 of the last `placedAt` and `orderId`), `pageSize` (default 20, `maxPageSize` = 100) |
| Filtering | `status` (`Placed`, `Confirmed`, `Dispatched`, `Completed`, `Cancelled`, `Rejected`), `placedFrom`, `placedTo` (ISO-8601 UTC) |
| Sorting | `sort=placedAt` or `sort=-placedAt` (default `-placedAt`) |

```json
{
  "items": [
    {
      "orderId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "status": "Placed",
      "placedAt": "2026-11-26T10:00:00Z",
      "total": { "amount": "349.00", "currency": "PLN" }
    }
  ],
  "pageSize": 20,
  "hasNextPage": true,
  "nextCursor": "MjAyNi0xMS0yNlQxMDowMDowMFp8N2M5ZTY2Nzk"
}
```

### API style

| Style | Where we would consider it |
| --- | --- |
| REST | All public endpoints behind the gateway and the Ordering → Inventory saga calls |
| gRPC | Ordering → Inventory `ReserveStockForOrder` if the internal call becomes high-volume and latency-critical |
| GraphQL | The web app's "Product page with sizes in stock", which combines catalogue data from Ordering with stock per size from Inventory in one query |

## 2. Idempotency-Key: `POST /api/v1/stock-reservations`

### Execution paths

```mermaid
sequenceDiagram
    participant O as Ordering (StockReservationHttpAdapter)
    participant F as IdempotencyMiddleware (Inventory)
    participant DB as Inventory database
    participant H as ReserveStockForOrder handler

    O->>F: POST /api/v1/stock-reservations<br/>Idempotency-Key: K1, body (orderId, lines)
    F->>F: RequestPayloadHash = SHA-256(body) = HashA
    F->>DB: SELECT idempotent_requests WHERE key = K1 AND path

    alt Path 1: new key
        F->>DB: INSERT idempotent_requests (K1, HashA, InProgress)
        F->>H: execute ReserveStockForOrder
        H->>DB: BEGIN
        H->>DB: INSERT stock_reservations (Reserved)
        H->>DB: INSERT outbox (StockReserved)
        H->>DB: UPDATE idempotent_requests SET status = Completed, response_status_code = 201, response_body
        H->>DB: COMMIT
        F-->>O: 201 Created, Location, body
    else Path 2: Completed and hash = HashA
        F-->>O: saved 201 Created, saved body<br/>Idempotent-Replayed: true
    else Path 3: InProgress
        F-->>O: 409 Conflict (idempotency.request_in_progress)<br/>Retry-After: 2
    else Path 4: hash != HashA
        F-->>O: 422 Unprocessable Entity (idempotency.payload_mismatch)
    end
```

### `idempotent_requests` table (Inventory database)

| Column | Type | Constraint |
| --- | --- | --- |
| `idempotency_key` | `uuid` | Primary key (with `request_path`) |
| `request_path` | `varchar(200)` | Primary key (with `idempotency_key`) |
| `request_payload_hash` | `char(64)` | Not null |
| `status` | `varchar(20)` | Not null, `InProgress` or `Completed` |
| `response_status_code` | `smallint` | Null while `InProgress` |
| `response_body` | `jsonb` | Null while `InProgress` |
| `created_at` | `timestamptz` | Not null |
| `expires_at` | `timestamptz` | Not null, `created_at + 24 hours` (TTL) |

The table is in the Inventory database next to `stock_reservations` and `outbox`; the `Completed` update is committed in the same transaction as the `StockReservation` and the `StockReserved` outbox row.

### Client-side key rule

- Ordering creates the Idempotency-Key for "Reserve stock for order" once, before the Retry loop: `uuid5(RESERVE_STOCK_NAMESPACE, str(order_id))`.
- The key is passed to `StockReservationPort.reserve(order_id, lines, idempotency_key)`; the adapter only copies it into the header.
- Every retry of the same reservation sends the same key and the same body.
- Never call `uuid4()` inside a method that the Retry loop calls: each retry would get a new key, Inventory would treat it as a new reservation and reserve the same stock twice.
