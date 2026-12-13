# NexPOS — High-Level Design (HLD) & System Architecture

> **System:** NexPOS (`POS-SYSTEM`)  
> **Architecture Style:** Modular Monolith (`Spring Boot 3.5.3` REST + STOMP WebSocket API) + Edge-Hosted SPA (`React 19.1` + `Vite 7.0`) backed by PostgreSQL (`Neon Cloud`).

---

## 1. End-to-End System Architecture

```mermaid
flowchart TD
    subgraph ClientTier["Client Tier - React 19 + Vite 7 SPA (Cloudflare Pages)"]
        UI["Role Portals (SuperAdmin / Store / Branch / Cashier)"]
        Redux["Redux Toolkit Store (28 Feature Slices)"]
        AxiosClient["Axios Client (Bearer JWT + X-Impersonate-Store-Id)"]
        StompClient["STOMP WebSocket Client (@stomp/stompjs)"]
        OfflineDB["IndexedDB Queue (SmartPos_OfflineDB)"]
    end

    subgraph EdgeTier["Edge & Network Ingress"]
        CDN["Cloudflare CDN & TLS Termination"]
        CORS["CORS Policy & Security Headers (CSP, HSTS, X-Frame-Options)"]
    end

    subgraph SecurityPipeline["Spring Security 6 Filter Chain & Rate Limiting"]
        RateLimit["Bucket4j Rate Limiters (Auth, Contact, SuperAdmin Settings)"]
        JwtFilter["JwtValidator (JJWT 0.12.6 + Inactivity + PasswordChange Check)"]
        LastAct["LastActivityFilter (5-min Throttled DB Heartbeat)"]
        MaintFilter["MaintenanceModeFilter (503 Killswitch, Bypasses ROLE_ADMIN)"]
        SubGuard["SubscriptionGuardFilter (Store Status, Sub Status & Feature Flags)"]
    end

    subgraph BackendCore["Spring Boot 3.5.3 Application Layer"]
        Controllers["26 Controller Files / 28 RestControllers"]
        Services["Service Layer (@Transactional + PESSIMISTIC_WRITE Locks)"]
        EventBus["Spring ApplicationEventPublisher + @Async Listeners"]
        WsBroker["STOMP Message Broker (/topic, /app, /ws)"]
        Schedulers["Scheduled Jobs (90-Day ActivityLog & Notification Cleanup)"]
    end

    subgraph DataTier["Persistence & External Services"]
        Hikari["HikariCP Pool (Max 10, Min Idle 2)"]
        Postgres[("PostgreSQL (Neon Cloud / Local Postgres 16)")]
        Razorpay["Razorpay Gateway (Subscription Checkout & HMAC Verify)"]
        Mail["Email Providers (SMTP Gmail / Brevo API / Resend API)"]
    end

    UI --> Redux
    Redux --> AxiosClient
    UI --> OfflineDB
    OfflineDB -->|"Auto-sync POST /api/orders/bulk-sync"| AxiosClient
    AxiosClient -->|"HTTPS REST"| CDN
    StompClient <-->|"WSS STOMP (/ws/websocket)"| CDN
    CDN --> CORS --> RateLimit --> JwtFilter
    JwtFilter --> LastAct --> MaintFilter --> SubGuard --> Controllers
    Controllers --> Services
    Services --> Hikari --> Postgres
    Services --> EventBus --> WsBroker
    WsBroker -.->|"Push /topic/admin-notifications/{userId}"| StompClient
    Services --> Razorpay
    EventBus --> Mail
    Services --> Mail
    Schedulers --> Hikari
```

---

## 2. Multi-Tenancy Architecture (`Store -> Branch -> User`)

NexPOS uses a **shared-database, shared-schema multi-tenant model** anchored on `Store` and `Branch` foreign keys:

1. **Tenant Root (`Store`):**
   - Linked 1:1 with the owner (`Store.storeAdmin`, `store_admin_id`) and 1:1 with `StoreSubscription` and `StoreSettings`.
   - Store-level entities (`Branch`, `Category`, `Customer`, `BranchInventory`, `ApprovalRequest`, `Subscription`) reference `store_id`.
2. **Sub-Tenant Operational Unit (`Branch`):**
   - Belongs to one `Store` (`branches.store_id`) and optionally links one `Branch.manager`.
   - Operational entities (`Inventory`, `Order`, `Refund`, `ShiftReport`, `HeldOrder`, `BranchSetting`) scope activity to `branch_id` and `cashier_id`.
3. **Tenant Context Resolution (`User.getStore()`):**
   - `User` resolves its tenant dynamically across hierarchy levels: `ownedStore` (for Store Admin) → `store` (for Store Manager) → `branch.getStore()` (for Branch Admin/Manager/Cashier).
4. **Cross-Tenant Enforcement:**
   - **Global Filter (`SubscriptionGuardFilter`):** Blocks mutations and gated reads for inactive/unsubscribed stores (`403` with `REGISTRATION_PENDING`, `SUBSCRIPTION_NONE`, `FEATURE_NOT_ENABLED`).
   - **Controller IDOR Guards:** `StoreAnalyticsController.verifyStoreAdminAccess`, `BranchAnalyticsController.verifyBranchAccess`, `UserController.getUserById`, and service checks (`StoreSettingsServiceImpl`, `EmployeeServiceImpl`) verify caller-to-tenant ownership unless caller holds `ROLE_ADMIN`.
   - **Super Admin Impersonation:** `ROLE_ADMIN` can inspect a tenant's store analytics via `POST /api/super-admin/stores/{id}/impersonate` (frontend stores `impersonate_store_id` in `sessionStorage` and sends `X-Impersonate-Store-Id` header via `api.js`).

---

## 3. Real-Time Telemetry & Event-Driven Flow

NexPOS decouples core business transactions from side-effect notifications using **Spring Application Events** (`com.aniket.event.*`) and **STOMP over WebSocket** (`WebSocketConfig.java`):

- **Domain Events Published (`ApplicationEventPublisher`):**
  - Order/Inventory/Shift/Employee events: `BranchOrderCreatedEvent`, `LowStockAlertEvent`, `RefundCreatedEvent`, `ShiftStartedEvent`, `ShiftEndedEvent`, `EmployeeAddedEvent`.
  - Payment events: `PaymentInitiatedEvent`, `PaymentSuccessEvent`, `PaymentFailedEvent`.
- **Listeners (`com.aniket.event.listener`):**
  - `BranchNotificationEventListener` persists `Notification` entities and pushes real-time JSON payloads over `SimpMessagingTemplate` to `/topic/admin-notifications/{recipientId}`.
  - `PaymentEventListener` handles asynchronous post-payment notifications/emails.
- **WebSocket Authentication & Channel Authorization (`WebSocketConfig.configureClientInboundChannel`):**
  - On `StompCommand.CONNECT`, validates the `Authorization: Bearer <jwt>` STOMP native header via `JwtProvider`.
  - On `StompCommand.SUBSCRIBE`, enforces that `/topic/admin-notifications/{userId}` can **only** be subscribed to by the authenticated user whose `User.getId()` matches `{userId}` (preventing cross-user notification snooping).
- **Multi-Tab Sync (`pos-frontend/src/hooks/useWebSocket.js`):** Uses `BroadcastChannel('notifications_channel')` to synchronize unread notification counts across open browser tabs.

---

## 4. Architecture Decision Records (ADRs) & Trade-Offs

| Decision | Choice Made | Alternatives Considered | Why Chosen & Trade-Offs |
|---|---|---|---|
| **Backend Style** | **Modular Monolith** (Spring Boot 3.5.3) | Microservices (Auth, Catalog, Order, Billing) | **Why:** Eliminates distributed transaction (2PC/Saga) complexity across `Order`, `BranchInventory`, `Inventory`, and `Customer` loyalty within a single ACID `@Transactional` boundary. **Trade-off:** Single deployable unit; heavy analytics queries share the same JVM/DB pool as checkout traffic. |
| **Authentication** | **Stateless JWT (24h)** + DB-backed revocation checks (`JwtValidator`) | Opaque Redis sessions or pure stateless JWT without DB lookup | **Why:** Avoids Redis infrastructure while still supporting immediate account disablement (`user.enabled`), password-change token invalidation (`passwordChangedAt`), and store-configured inactivity timeouts (`StoreSettings.sessionTimeout`). **Trade-off:** Every authenticated request executes `userRepository.findByEmail(email)`, trading pure statelessness for instant revocation. |
| **Database** | **PostgreSQL (Neon Cloud)** with Hibernate 6 & HikariCP | MongoDB / NoSQL | **Why:** Retail billing, inventory decrement, GST reporting, and multi-tenant FKs require strict ACID transactions and `SELECT ... FOR UPDATE` (`PESSIMISTIC_WRITE`) row locking. **Trade-off:** Vertical write contention on hot SKU rows if branch traffic scales sharply. |
| **Concurrency Control** | **Sorted `PESSIMISTIC_WRITE` Locks** (`OrderServiceImpl`, `RefundServiceImpl`) | Optimistic locking (`@Version`) with retries | **Why:** POS checkout contention on popular SKUs is guaranteed during rush hours; pessimistic row locking sorted by `productId` ASC avoids retry storms and prevents deadlocks. **Trade-off:** Serializes concurrent transactions touching the same SKU row, slightly increasing tail latency under extreme contention. |
| **Frontend State & Offline** | **Redux Toolkit (28 slices)** + `localStorage` cart + **IndexedDB (`SmartPos_OfflineDB`)** | React Query + server-only cart | **Why:** Sub-200ms POS terminal responsiveness requires zero-wait local cart arithmetic, instant `localStorage` persistence across refreshes, and IndexedDB order queuing with `offlineId` deduplication during network drops. **Trade-off:** Client state can drift from server state if catalog prices change while offline. |
| **Schema Management** | `hibernate.ddl-auto: update` + `DataMigrationRunner` + manual SQL scripts in `db/migration/` | Flyway or Liquibase automated runner | **Why:** Rapid iterative schema evolution during early builds. **Trade-off (Gap):** `pom.xml` has no Flyway dependency; relying on `ddl-auto: update` + startup `JdbcTemplate` DDL carries risk in multi-instance rolling deployments. |

---

## 5. Scalability & Bottleneck Analysis (What Breaks at 10x Load)

| Bottleneck Area | Current Implementation | What Breaks at 10x Scale | Recommended Scaling Path |
|---|---|---|---|
| **In-Memory Rate Limiting** | `Bucket4j` buckets stored in per-controller `ConcurrentHashMap` (`AuthController`, `ContactInquiryController`, `SuperAdminSettingsController`). | Limits are per-JVM instance; horizontal scaling multiplies effective limits by instance count and leaks map entries over time. | Move Bucket4j proxy state to **Redis** (`bucket4j-redis`) with TTL eviction. |
| **In-Memory STOMP Broker** | `WebSocketConfig` uses `enableSimpleBroker("/topic")`. | WebSocket sessions are pinned to a single Spring Boot instance; events published on Node A won't reach clients connected to Node B. | Replace simple broker with an external STOMP relay (**RabbitMQ** or **Redis Pub/Sub** fan-out). |
| **Per-Request DB Lookup in `JwtValidator`** | `JwtValidator` queries `userRepository.findByEmail` (plus `StoreSettings` for inactivity) on every API request, and `LastActivityFilter` writes every 5 min. | High QPS multiplies read/write load on `users` and `store_settings` tables inside a `maximum-pool-size: 10` Hikari pool. | Cache user auth metadata (`enabled`, `passwordChangedAt`, `sessionTimeout`) in **Caffeine / Redis** with short TTL + explicit cache eviction on password/status change. |
| **Analytics Queries on Primary DB** | `StoreAnalyticsServiceImpl` and `BranchAnalyticsServiceImpl` run aggregation queries on the same Neon PostgreSQL instance serving live POS checkouts. | Heavy date-range/category joins contend with checkout `PESSIMISTIC_WRITE` transactions and exhaust the 10-connection Hikari pool. | Route analytics endpoints to a **PostgreSQL Read Replica** or pre-aggregated daily summary tables. |
| **Dual Inventory Synchronization** | Every order/refund locks and updates both `branch_inventory` and `inventories`. | Twice the row locks and writes per line item (`O(2 * items)`). | Consolidate into a single authoritative `branch_inventory` table keyed by `(branch_id, product_id)` (fixing the current schema quirk where `branch_inventory` is keyed by `(store_id, product_id)`). |
