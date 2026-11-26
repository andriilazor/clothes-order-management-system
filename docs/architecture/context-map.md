# Context map

Contexts, aggregates, commands, events and external systems come from the Event Storming board in docs/. Value Objects and invariants come from [aggregates-and-invariants.md](aggregates-and-invariants.md) and [stateDiagram-order-lifecycle.md](stateDiagram-order-lifecycle.md).

## 1. Subdomain classification

| Context | Classification | Main aggregates | Business justification | Module microarchitecture |
| --- | --- | --- | --- | --- |
| Ordering | Core | `Cart`, `Order` (also `Product`, `Category`, `Return`) | The customer sees one order even when it is split into parcels from several locations, can cancel until the first parcel leaves, and is limited to 5 units per size and colour. Ordering orchestrates the saga *Order placed → Stock reserved → Payment authorised → Order confirmed*. These rules change with campaigns and returns policy. | Rich Domain Model + Hexagonal: the `Order` state machine and the `Cart` invariants must be unit-tested without a database. |
| Inventory | Core | `StockItem`, `StockReservation`, `Location` (forecasting module: `Demand forecast`, `Forecast model`) | The market advantage: "Available online = on hand minus reserved minus the store safety buffer", the cheapest allocation plan across warehouses and stores, and forecasts that keep a store from losing its last unit. A competitor shipping only from one warehouse cannot do this. The hot spot "Who gets the last unit when two orders arrive at once?" lives here. | Rich Domain Model + Hexagonal: the `StockLevel` invariant and the `AllocationCostPolicy` strategies need fast unit tests. |
| Payments | Generic | `Payment` | Authorise, capture, cancel and refund are done the same way by every shop; the payment provider does the hard part (the customer "pays on the provider page"). | Thin model + provider adapter behind a port: we integrate the provider instead of building a payment engine. |
| Shipping | Supporting | `Shipment`, `ReturnParcel` | Needed for every order (pick, pack, hand over, two delivery attempts), but customers do not choose us for it; carriers deliver the same way for everyone. | Transaction Script: each step is one procedure on one `Shipment`. |
| Billing | Supporting | `Invoice` | Invoices and correction invoices are required by law ("VAT per invoice line with the product's VAT rate on the issue date"), but give no advantage. | Transaction Script: an invoice is computed once from a captured payment and never edited. |
| User | Generic | `User` | Registration, sign-in with lock-out after 5 failed attempts, address book and account closing work the same in every shop. | Transaction Script / Active Record: simple CRUD with a few checks. |

### Bounded Context Canvas: Ordering (Core)

| Field | Content |
| --- | --- |
| **1. Name and purpose** | Ordering: turn a customer's cart into an order, drive it through stock reservation and payment authorisation to confirmation, and complete it when every shipment is delivered or returned to sender. |
| **2. Strategic classification** | Core subdomain. Role: saga orchestrator of the order flow. |
| **3. Ubiquitous Language** | **Cart**: items a customer collects before placing an order. **Order**: what the customer placed; one order, possibly several shipments. **Sku**: one product in one size and colour; never changes. **Quantity**: 1 to 5 units of one `Sku` per order. **DeliveryAddress**: Poland only; every order keeps its own copy. **Dispatched**: order state after the first shipment was handed to the carrier. |
| **4. Business rules** | (1) One line per `Sku`; quantities are added and the sum must not exceed 5 → `QuantityLimitExceededException`. (2) Only an item in the cart can be removed → `ItemNotInCartException`. (3) An order is placed only from a non-empty cart → `EmptyCartException`. (4) Cancel only while no shipment has been handed to the carrier → `CancellationRejectedException`. (5) Only a `Placed` order can be confirmed; a late authorisation does not revive a cancelled or rejected order → `InvalidOrderTransitionException`. |
| **5. Incoming** | Commands: Add item to cart, Change quantity or remove item, Choose delivery address and option, Place order, Cancel order, Attach guest cart to user, Complete order. Queries: Product page with sizes in stock, Cart summary with delivery options and total, Order status and tracking. Events: `UserSignedIn` (User), `StockReserved`, `StockReservationFailed`, `ReservationExpired` (Inventory), `PaymentAuthorised`, `PaymentAuthorisationRejected` (Payments), `ShipmentDispatched`, `ShipmentDelivered`, `ShipmentReturnedToSender` (Shipping). |
| **6. Outgoing** | Events: `ItemAddedToCart`, `OrderPlaced`, `OrderConfirmed`, `OrderRejected`, `OrderCancelledByCustomer`, `OrderCancelledPaymentTooLate`, `OrderCompleted`. |
| **7. Dependencies** | Inventory: Customer–Supplier (Inventory upstream). Payments: Open Host Service + Published Language, Shared Kernel (`Money`). User: Open Host Service + Published Language. Shipping: Ordering is upstream (`OrderConfirmed`) and downstream (`ShipmentDispatched`, `ShipmentDelivered`). No external system. |

## 2. Context map

`U → D` on an edge means the arrow goes from the upstream to the downstream context. Edges without an arrow are symmetric relationships.

```mermaid
flowchart LR
    subgraph EXT["External systems"]
        PP["Payment provider (mock)"]
        CAR["Carrier (mock)"]
        TILL["Store till"]
        DATA["Public sales dataset<br/>(H&M or M5)"]
    end

    subgraph COMS["Clothes Order Management System"]
        ORD["Ordering<br/>Core"]
        INV["Inventory<br/>Core"]
        PAY["Payments<br/>Generic"]
        SHP["Shipping<br/>Supporting"]
        BIL["Billing<br/>Supporting"]
        USR["User<br/>Generic"]
    end

    INV -->|"U → D: Customer–Supplier<br/>Reserve stock for order, StockReserved, ReservationExpired"| ORD
    USR -->|"U → D: OHS + Published Language<br/>UserSignedIn"| ORD
    PAY -->|"U → D: OHS + Published Language<br/>PaymentAuthorised, PaymentAuthorisationRejected"| ORD
    ORD -->|"U → D: OHS + Published Language<br/>OrderConfirmed"| SHP
    SHP -->|"U → D: OHS + Published Language<br/>ShipmentDispatched, ShipmentDelivered"| ORD
    SHP -->|"U → D: OHS + Published Language<br/>ShipmentDispatched, ShipmentReturnedToSender"| INV
    SHP -->|"U → D: OHS + Published Language<br/>ShipmentDispatched"| PAY
    PAY -->|"U → D: OHS + Published Language<br/>PaymentCaptured, ShipmentRefunded"| BIL
    ORD ---|"Shared Kernel: Money"| PAY
    ORD ---|"Shared Kernel: Sku"| INV
    USR -.-|"Separate Ways"| BIL

    PP -->|"U → D: Conformist"| PAY
    CAR -->|"U → D: Anti-Corruption Layer"| SHP
    TILL -->|"U → D: Anti-Corruption Layer"| INV
    DATA -->|"U → D: Conformist"| INV
```

### Rationale

| Relationship | Pattern | Who dictates the model | Why this pattern | Main risk |
| --- | --- | --- | --- | --- |
| Inventory [U] → Ordering [D] | Customer–Supplier | Inventory, with Ordering's needs in its backlog | Ordering's saga depends on the reservation contract (idempotency key per order, 15-minute `PaymentDeadline`, "the reservation saved first wins"). Both are in one organisation and Ordering can ask for changes. | Ordering is blocked when Inventory changes the reservation API late; a bottleneck once two teams own them. |
| User [U] → Ordering [D] | OHS + Published Language | User | Ordering only needs `UserSignedIn` to run the cart attach policy, and copies the `DeliveryAddress` into the order. One stable event is enough. | Breaking the event schema stops guest carts from being attached; needs `schema_version`. |
| Payments [U] → Ordering [D] | OHS + Published Language | Payments | Ordering confirms or rejects the order from two facts: `PaymentAuthorised` and `PaymentAuthorisationRejected`. | A late `PaymentAuthorised` after a cancellation; Ordering must void it (invariant 5). |
| Ordering [U] → Shipping [D] | OHS + Published Language | Ordering | `OrderConfirmed` with the allocation plan is the only input Shipping needs to create one shipment per location. | Versioning the event when the plan format changes. |
| Shipping [U] → Ordering, Inventory, Payments [D] | OHS + Published Language | Shipping | One `ShipmentDispatched` event drives three policies: Ordering moves to Dispatched, Inventory commits the reserved stock, Payments captures the payment. A published event beats three custom integrations. | Three consumers make breaking changes expensive; additive changes only. |
| Payments [U] → Billing [D] | OHS + Published Language | Payments | Invoicing policy: "Payment captured, issue invoice"; correction policy: "Refund issued, issue a correction invoice". Billing needs only the captured or refunded amount per shipment. | Amount precision; amounts are sent as decimal strings with a currency. |
| Ordering ↔ Payments | Shared Kernel (`Money`) | Both, jointly | `Money` means exactly the same in both: a `Decimal` amount with an ISO currency. Duplicating it risks different rounding of the order total. | The kernel grows into a shared entity package. |
| Ordering ↔ Inventory | Shared Kernel (`Sku`) | Both, jointly | "One SKU per product, size and colour; the SKU never changes": the same identity in the cart, in the reservation and on the shelf. | Same as above. |
| User ↔ Billing | Separate Ways | Neither | Board decision: on account closing "personal data is anonymised; orders and invoices are kept for accounting". Billing keeps its own buyer copy on each invoice and never reads User. | Buyer data on an invoice is not updated when the user changes the profile (wanted for invoices). |
| Payment provider [U] → Payments [D] | Conformist | Payment provider | Generic subdomain; the provider's authorise/capture/refund model is clean and the customer pays on the provider's page. Payments keeps a `PaymentProviderPort` but no own translation vocabulary. | Provider API changes force a change in the adapter; provider timeouts ("retry for up to 2 minutes, then treat the payment as rejected"). |
| Carrier [U] → Shipping [D] | Anti-Corruption Layer | Shipping keeps its model, the ACL translates | The carrier's codes, postal-code format and statuses differ from ours; see section 3. | An extra layer to maintain and test; mapping mistakes. |
| Store till [U] → Inventory [D] | Anti-Corruption Layer | Inventory keeps its model, the ACL translates | Record store sale comes from a till system with its own article numbers and receipts. Hot spot: "The store till sells a unit that is reserved online?" must be decided in our language, not in till codes. | Same as above; a till record that cannot be mapped must not be lost. |
| Public sales dataset [U] → Inventory (forecasting) [D] | Conformist | Dataset publisher | Read-only history used to train the forecasting model offline; we cannot change it and do not need our own model of it. "The order flow never waits for it." | The dataset's columns differ from our sizes and locations; forecasts may be poor. |

### Shared Kernel contents

- `Money` (`amount: Decimal`, `currency: str`, `add`, `multiply`): used by Ordering, Payments and Billing.
- `Sku` (`code: str`, `Sku.parse`): used by Ordering, Inventory and Shipping.

## 3. Anti-Corruption Layer: Carrier → Shipping

The carrier (a mock in this project) has its own vocabulary: digits-only postal codes, a declared value in grosze, short status codes and numeric error codes. The ACL keeps them out of `Shipment`.

### Flow

```mermaid
sequenceDiagram
    participant S as Shipping (Hand over shipment to carrier)
    participant P as CarrierPort
    participant T as CarrierTranslator
    participant H as CarrierHttpAdapter
    participant C as Carrier (mock)

    S->>P: hand_over(shipment)
    P->>T: to_parcel_request(shipment)
    T-->>P: {"rcv_zip": "31510", "decl_val": 19900, ...}
    P->>H: post_parcel(request)
    H->>C: POST /parcels
    alt accepted
        C-->>H: {"awb": "CR000042PL", "err": 0}
        H-->>P: response
        P->>T: to_tracking_number(response)
        T-->>P: TrackingNumber("CR000042PL")
        P-->>S: TrackingNumber
        Note over S: Shipment dispatched
    else rejected, err = 104 (address not served)
        C-->>H: {"awb": null, "err": 104}
        H-->>P: response
        P->>T: to_exception(104, shipment.id)
        T-->>P: DeliveryAddressNotServedException
        P-->>S: raise DeliveryAddressNotServedException
    end
```

### Port, translator and adapter

```python
class CarrierPort(Protocol):
    async def hand_over(self, shipment: Shipment) -> TrackingNumber: ...
    async def delivery_status(self, tracking_number: TrackingNumber) -> DeliveryStatus: ...
```

- `CarrierTranslator`: pure mapping between our model and the carrier's fields and codes, no I/O.
- `CarrierHttpAdapter`: the HTTP call to the carrier, timeouts and transport errors.

### Mapping

| Carrier field or code | Our model |
| --- | --- |
| `rcv_zip: "31510"` (digits only) | `DeliveryAddress.postal_code = "31-510"` (Lab 2 Value Object) |
| `decl_val: 19900` (integer grosze, no currency) | `Money(Decimal("199.00"), "PLN")` (Lab 2 Value Object) |
| `awb: "CR000042PL"` | `TrackingNumber` |
| `st: "DLV"` / `"NDL"` / `"RTS"` | `DeliveryStatus.DELIVERED` / `DELIVERY_FAILED` / `RETURNED_TO_SENDER` |
| `err: 104` | `DeliveryAddressNotServedException` |
