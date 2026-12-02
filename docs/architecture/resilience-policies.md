# Resilience policies

## Ordering → Inventory: Reserve stock for order

| Pipeline parameter | Value |
| --- | --- |
| Outgoing port | `StockReservationPort` (`StockReservationHttpAdapter`) |
| Endpoint | `POST /api/v1/stock-reservations` |
| Idempotency | `Idempotency-Key = uuid5(RESERVE_STOCK_NAMESPACE, order_id)`, created before the Retry loop |
| 5. AttemptTimeout | 0.7 s |
| 4a. Bulkhead (permit / queue) | 30 / 15 |
| 4b. Circuit Breaker | FailureRatio 50% in 30 s, MinimumThroughput 10, BreakDuration 15 s; counts only the 3b retry errors |
| 3a. Retry | 3 retries, exponential backoff, base 0.2 s, jitter |
| 3b. ShouldHandle: retry | 502, 503, 504, 408, 429, timeout, network error, 409 `idempotency.request_in_progress` (after `Retry-After`, only if it fits in TotalRequestTimeout) |
| 3b. ShouldHandle: no retry | 400, 404, 422 `inventory.stock_reservation_failed`, 422 `idempotency.payload_mismatch` |
| 2. TotalRequestTimeout | 5.0 s (> 4 × 0.7 s + 0.2 s + 0.4 s + 0.8 s = 4.2 s) |
| 1. Fallback | Store & Forward: the `Order` stays `Placed`, the reservation step is retried later with the same key until `PaymentDeadline` (15 min) |

## Diagram 1: 5-layer resilience pipeline

```mermaid
flowchart TB
    H["Ordering saga step: Reserve stock for order<br/>on OrderPlaced<br/>Idempotency-Key K1 = uuid5(order_id)<br/>created before the port call"]

    subgraph P ["Resilience pipeline: StockReservationHttpAdapter (StockReservationPort)"]
        L1["1. Fallback<br/>BrokenCircuitException / timeout / last 5xx<br/>Store & Forward: Order stays Placed,<br/>reservation step deferred with the same K1"]
        L2["2. TotalRequestTimeout<br/>5.0 s<br/>(5.0 s > 4 x 0.7 s + 1.4 s = 4.2 s)"]
        L3["3. Retry (Backoff + Jitter)<br/>MaxRetryAttempts = 3, base 0.2 s, jitter<br/>Retry: 502, 503, 504, 408, 429, timeout, network,<br/>409 idempotency.request_in_progress<br/>No retry: 400, 404,<br/>422 inventory.stock_reservation_failed,<br/>422 idempotency.payload_mismatch"]
        L4["4. Circuit Breaker + Bulkhead<br/>CB: 50% in 30 s, min 10 calls, break 15 s<br/>counts only retryable errors, not 400/404/422<br/>Bulkhead: 30 parallel / 15 queued"]
        L5["5. AttemptTimeout<br/>0.7 s per try"]
    end

    INV["Inventory<br/>POST /api/v1/stock-reservations<br/>Header: Idempotency-Key = K1"]

    H --> L1 --> L2 --> L3 --> L4 --> L5 --> INV
```

## Diagram 2: Inventory outage, Circuit Breaker and Fallback

```mermaid
sequenceDiagram
    participant O as Ordering (saga step + Fallback)
    participant R as Layer 3: Retry (max 3)
    participant CB as Layer 4: Circuit Breaker
    participant I as Inventory

    Note over O,I: CLOSED: Inventory returns 503 or times out after 0.7 s
    O->>R: reserve(ord-101, lines, K1)
    R->>CB: try 1
    CB->>I: POST /api/v1/stock-reservations (K1)
    I-->>CB: 503 Service Unavailable
    CB-->>R: failure
    R->>CB: try 2 (backoff + jitter, K1)
    CB->>I: POST /api/v1/stock-reservations (K1)
    I-->>CB: timeout 0.7 s
    Note over CB: failures >= 50% of >= 10 calls in 30 s<br/>CLOSED -> OPEN (15 s)
    R->>CB: try 3 (K1)
    CB-->>R: BrokenCircuitException (0 ms)
    R-->>O: BrokenCircuitException, not retried
    O->>O: Fallback: Order ord-101 stays Placed,<br/>reservation step deferred with K1

    Note over O,I: OPEN: next order hits the open breaker
    O->>R: reserve(ord-102, lines, K2)
    R->>CB: try 1
    CB-->>R: BrokenCircuitException (0 ms, no call to Inventory)
    R-->>O: BrokenCircuitException
    O->>O: Fallback: Order ord-102 stays Placed, step deferred with K2

    Note over O,I: after 15 s: HALF-OPEN, one probe call
    O->>R: deferred reserve(ord-101, lines, K1)
    R->>CB: try 1
    CB->>I: probe POST /api/v1/stock-reservations (K1)
    alt Inventory is healthy
        I-->>CB: 201 Created (StockReserved)
        Note over CB: HALF-OPEN -> CLOSED
        CB-->>R: 201 Created
        R-->>O: reservation created
    else Inventory still fails
        I-->>CB: 503 or timeout 0.7 s
        Note over CB: HALF-OPEN -> OPEN (15 s again)
        CB-->>R: failure
        R->>CB: try 2 (K1)
        CB-->>R: BrokenCircuitException (0 ms)
        R-->>O: BrokenCircuitException, not retried
        O->>O: Fallback: step deferred again with K1
    end
```
