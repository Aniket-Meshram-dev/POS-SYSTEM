# NexPOS — Low-Level Design (LLD) & Core Workflows

> **Scope Basis:** Verified directly against `pos-backend/src/main/java/com/aniket/` and `pos-frontend/src/Redux Toolkit/`.

---

## 1. Backend Package & Layering Architecture

NexPOS follows a strict layered Spring Boot architecture inside `com.aniket`:

```text
com.aniket
├── configrations/     # SecurityConfig, JwtValidator, MaintenanceModeFilter, SubscriptionGuardFilter, LastActivityFilter, WebSocketConfig, DataMigrationRunner
├── controller/        # 26 files (28 @RestController classes) — HTTP/DTO validation, @PreAuthorize & manual IDOR checks
├── service/           # Service interfaces
│   ├── impl/          # Business logic, @Transactional boundaries, locking, event publishing, anomaly detection
│   └── gateway/       # RazorpayService (HMAC-SHA256 verification & Razorpay Orders API)
├── repository/        # Spring Data JPA repositories, custom @Query, @Lock(PESSIMISTIC_WRITE), JpaSpecificationExecutor
├── modal/             # 30 JPA @Entity classes + StoreContact (@Embeddable) + PaymentSummary (POJO)
├── domain/            # 16 domain enums (UserRole, OrderStatus, PaymentType, StoreStatus, etc.)
├── payload/           # dto/, request/, response/, AdminAnalysis/, StoreAnalysis/
├── mapper/            # Entity <-> DTO mappers (OrderMapper, ProductMapper, RefundMapper, etc.)
├── event/             # Spring domain events + listener/ (BranchNotificationEventListener, PaymentEventListener)
├── exception/         # Custom exceptions + GlobalExceptionHandler (@ControllerAdvice)
└── util/              # SecurityUtil (cross-tenant access helpers)
```

---

## 2. Critical Sequence Diagrams

### 2.1 Authentication, Session Revocation & Guard Filter Pipeline

```mermaid
sequenceDiagram
    autonumber
    participant Client as "React SPA (api.js)"
    participant Sec as "JwtValidator"
    participant LastAct as "LastActivityFilter"
    participant Maint as "MaintenanceModeFilter"
    participant Sub as "SubscriptionGuardFilter"
    participant Ctrl as "Controller (@PreAuthorize)"
    participant DB as "PostgreSQL"

    Client->>Sec: HTTP Request (Authorization Bearer JWT)
    Sec->>Sec: Parse & verify HMAC-SHA256 JWT (JJWT 0.12.6)
    alt Invalid or Expired JWT
        Sec-->>Client: 401 Unauthorized (CustomAuthenticationEntryPoint)
    end
    Sec->>DB: userRepository.findByEmail(email)
    Sec->>Sec: Check user.enabled, passwordChangedAt vs iat, and StoreSettings.sessionTimeout
    alt Disabled / Password Changed / Inactive gt timeout
        Sec-->>Client: 401 Unauthorized
    end
    Sec->>LastAct: Set SecurityContext + AUTHENTICATED_USER attr
    LastAct->>DB: If lastActivity >= 5 min ago then update lastActivity
    LastAct->>Maint: Forward request
    alt maintenanceMode == true AND caller != ROLE_ADMIN
        Maint-->>Client: 503 Service Unavailable
    end
    Maint->>Sub: Forward request
    alt Path not whitelisted AND Store or StoreSubscription != ACTIVE
        Sub-->>Client: 403 Forbidden (REGISTRATION_* or SUBSCRIPTION_*)
    end
    Sub->>Ctrl: Forward request
    Ctrl->>Ctrl: Evaluate PreAuthorize + IDOR check
    Ctrl-->>Client: 200 OK / JSON Response
```

### 2.2 Cashier Checkout & Deadlock-Free Atomic Stock Deduction (`OrderServiceImpl.createOrder`)

```mermaid
sequenceDiagram
    autonumber
    participant POS as "Cashier Terminal (React)"
    participant Ctrl as "OrderController"
    participant Svc as "OrderServiceImpl (@Transactional)"
    participant Repo as "BranchInventoryRepo & InventoryRepo"
    participant DB as "PostgreSQL"
    participant Bus as "ApplicationEventPublisher"

    POS->>Ctrl: POST /api/orders (items, discount, tax, paymentType, split amounts, customerId)
    Ctrl->>Svc: createOrder(dto)
    Svc->>Svc: Resolve cashier & branch; validate PaymentType against acceptedPaymentMethods
    Svc->>Svc: Sort dto.items by productId ASC (deterministic lock order)
    loop For each item sorted by productId ASC
        Svc->>Repo: findByStoreIdAndProductIdWithLock(storeId, productId)
        Repo->>DB: SELECT FROM branch_inventory FOR UPDATE (PESSIMISTIC_WRITE)
        Svc->>Repo: findByBranchIdAndProductIdWithLock(branchId, productId)
        Repo->>DB: SELECT FROM inventories FOR UPDATE (auto-create if missing)
        alt currentStoreStock lt qty OR currentBranchStock lt qty
            Svc-->>POS: 409 Conflict (InsufficientStockException) - Rollback TX
        end
        Svc->>DB: Decrement BranchInventory.stock AND Inventory.quantity
    end
    Svc->>Svc: Compute subtotal from sellingPrice; cap discount lte subtotal; apply dto.tax
    opt Customer attached
        Svc->>DB: Deduct storeCreditAmount; redeem & award tiered loyaltyPoints
    end
    Svc->>DB: Save Order + OrderItems
    Svc->>Bus: Publish BranchOrderCreatedEvent & LowStockAlertEvent
    Svc-->>POS: 201 Created (OrderDTO)
```

### 2.3 Partial / Full Refund & Stock Restoration (`RefundServiceImpl.createRefund`)

```mermaid
sequenceDiagram
    autonumber
    participant UI as "Branch / Cashier UI"
    participant Ctrl as "RefundController"
    participant Svc as "RefundServiceImpl (@Transactional)"
    participant DB as "PostgreSQL"
    participant Bus as "ApplicationEventPublisher"

    UI->>Ctrl: POST /api/refunds (orderId, items, reason, amount)
    Ctrl->>Svc: createRefund(refundDTO)
    Svc->>DB: Load Order by orderId
    alt order.status == OrderStatus.REFUNDED
        Svc-->>UI: Error (Order already refunded)
    end
    Svc->>Svc: Sort refund items (or order items on full refund) by productId ASC
    loop For each returned item
        Svc->>DB: Acquire PESSIMISTIC_WRITE lock on BranchInventory & Inventory
        Svc->>DB: Add returnQty back to BranchInventory.stock & Inventory.quantity
        Svc->>DB: Decrement OrderItem.quantity
    end
    alt All OrderItems remaining qty lte 0
        Svc->>DB: Set Order.status = OrderStatus.REFUNDED
    else Partial items remain
        Svc->>DB: Reduce Order.totalAmount & subtotal; keep COMPLETED
    end
    Svc->>DB: Save Refund
    Svc->>Bus: Publish RefundCreatedEvent
    Svc-->>UI: 200/201 RefundDTO
```

---

## 3. Domain State Machines

### 3.1 Order, Store Onboarding & Subscription Lifecycles

```mermaid
stateDiagram-v2
    state "Order Lifecycle (OrderStatus)" as OrderFlow {
        [*] --> COMPLETED: POST /api/orders or /bulk-sync
        [*] --> PENDING: Explicit status=PENDING
        PENDING --> COMPLETED: Order finalized
        COMPLETED --> COMPLETED: Partial refund (remaining qty > 0)
        COMPLETED --> REFUNDED: Full refund or all items returned
        PENDING --> CANCELLED: Order cancelled
    }

    state "Store & Subscription Gate (StoreStatus)" as TenantFlow {
        [*] --> StorePending: POST /auth/onboarding
        StorePending --> StoreActive: Super Admin approves registration
        StorePending --> StoreRejected: Super Admin rejects
        StoreRejected --> StorePending: POST /api/approval-requests/re-register
        StoreActive --> StoreBlocked: Super Admin moderates to BLOCKED
        StoreBlocked --> StoreActive: Super Admin moderates to ACTIVE
    }
```

### 3.2 Cashier Shift Lifecycle (`ShiftReport`)
- `[*] -> OPEN` (`POST /api/shift-reports/start`): Validates no existing shift for the same cashier on the same calendar day (`shiftStart` between start/end of day), persists `ShiftReport` with `shiftEnd = null`, emits `ShiftStartedEvent`.
- `OPEN -> CLOSED` (`PATCH /api/shift-reports/end`): Sets `shiftEnd = now`, aggregates `Order` and `Refund` records within `[shiftStart, shiftEnd]`, populates `totalSales`, `totalRefunds`, `netSales`, `totalOrders`, and `@Transient` `paymentSummaries`, `topSellingProducts`, `recentOrders`, and emits `ShiftEndedEvent`.

---

## 4. Concurrency, Transactions & Error Handling Strategy

### 4.1 Deadlock-Free Pessimistic Locking
- Both `OrderServiceImpl.createOrder` and `RefundServiceImpl.createRefund` sort line items by **`productId` ascending** before calling `findByStoreIdAndProductIdWithLock` (`BranchInventoryRepository`) and `findByBranchIdAndProductIdWithLock` (`InventoryRepository`), both annotated with `@Lock(LockModeType.PESSIMISTIC_WRITE)`.
- **Why this matters:** If Cashier A buys `[Product 10, Product 25]` while Cashier B simultaneously buys `[Product 25, Product 10]`, both transactions lock Product `10` before Product `25`, eliminating circular wait deadlocks and ensuring stock cannot go negative (`OrderServiceImplConcurrencyTest` verifies 2 concurrent threads racing for the last 1 unit result in 1 success, 1 failure, and final stock `0`).

### 4.2 Optimistic Locking on Global Configuration
- `SystemSetting` (`system_settings`) uses `@Version private Long version` (`SystemSetting.java`) so concurrent Super Admin updates to global flags (such as `maintenanceMode`) cannot silently overwrite each other.

### 4.3 Global Exception Mapping (`GlobalExceptionHandler.java`)
- `InsufficientStockException` → `409 CONFLICT`
- `DataIntegrityViolationException` → `409 CONFLICT` (sanitizes duplicate SKU / `uk_store_product` / FK errors)
- `UserException`, `IllegalArgumentException`, `IllegalStateException`, `MethodArgumentNotValidException`, `ConstraintViolationException`, `AuthenticationException` → `400 BAD_REQUEST`
- `BadCredentialsException` → `401 UNAUTHORIZED`
- `AccessDeniedException`, `PlanLimitExceededException`, `FeatureNotEnabledException` → `403 FORBIDDEN`
- `ResourceNotFoundException`, `EntityNotFoundException`, `NoSuchElementException`, `NoResourceFoundException` → `404 NOT_FOUND`
- **Current Gap:** `PaymentException` (checked exception) has no dedicated `@ExceptionHandler` in `GlobalExceptionHandler` and falls through to the generic `500 INTERNAL_SERVER_ERROR` handler unless caught in the controller.

---

## 5. Interview Q&A Cheat Sheet (NexPOS Specific)

1. **Q: Two cashiers scan and check out the last unit of an SKU at the exact same millisecond. How do you prevent negative stock without causing deadlocks?**  
   **A:** In `OrderServiceImpl.createOrder` (`@Transactional`), we sort `dto.getItems()` by `productId` ascending for deterministic lock ordering and acquire PostgreSQL row-level `PESSIMISTIC_WRITE` (`SELECT ... FOR UPDATE`) locks on both `BranchInventory` and `Inventory` before checking `currentStock < requestedQty`. If stock is insufficient, we throw `InsufficientStockException` (`409 Conflict`) and roll back the transaction.

2. **Q: How does offline checkout work, and how do you avoid double-charging if the sync retries?**  
   **A:** The frontend queues offline orders in IndexedDB (`SmartPos_OfflineDB.pendingOrders` in `offlineDb.js`) tagged with a client-generated `offlineId`. When `useOfflineSync.js` detects connectivity, it posts batches to `POST /api/orders/bulk-sync`. On the backend, `Order.offlineId` has a `unique=true` column constraint and `OrderServiceImpl.bulkSyncOfflineOrders` checks `orderRepository.findByOfflineId(...)` before creating an order, guaranteeing idempotency.

3. **Q: Why does `JwtValidator` query the database on every request instead of trusting the JWT purely statelessly?**  
   **A:** Pure JWTs cannot be revoked before their 24-hour expiry. By loading `User` in `JwtValidator`, NexPOS immediately rejects requests if an admin disables the account (`user.enabled == false`), if the user resets/changes their password (`jwt.iat < user.passwordChangedAt`), or if the user exceeds `StoreSettings.sessionTimeout` minutes of inactivity.

4. **Q: Why maintain both `HeldOrder` and `Order` tables instead of storing parked carts as `OrderStatus.PENDING`?**  
   **A:** `OrderServiceImpl.createOrder` immediately acquires locks and deducts `BranchInventory`/`Inventory`. Storing parked carts in a separate `held_orders` / `held_order_items` structure (`HeldOrderServiceImpl`) lets cashiers suspend and recall carts without locking inventory needed by other active counters.

5. **Q: What happens when a store's subscription expires or hasn't been approved yet?**  
   **A:** `SubscriptionGuardFilter` runs after `JwtValidator` and `MaintenanceModeFilter`. Unless the route is in `WHITELIST` (auth, profile, store lookup, subscription checkout, approval resubmission) or the caller is `ROLE_ADMIN`, the filter blocks access with HTTP `403` and an explicit error code (`REGISTRATION_PENDING`, `SUBSCRIPTION_NONE`, `FEATURE_NOT_ENABLED`), mirrored on the frontend by `ProtectedStoreRoute.jsx`.

6. **Q: What are the biggest architectural improvements you would make next for v2?**  
   **A:** (1) Compute GST server-side from product/category tax slabs instead of trusting `dto.getTax()` from the client, (2) add `openingCash`, `closingCash`, and `variance` fields to `ShiftReport` for physical till reconciliation, (3) consolidate dual `branch_inventory` + `inventories` into one branch-scoped inventory table, and (4) move Bucket4j rate limits and STOMP WebSocket broker state to Redis/RabbitMQ for multi-instance horizontal scaling.
