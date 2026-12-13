# NexPOS — Database Schema & Entity-Relationship Design (ERD)

> **Database Engine:** PostgreSQL (`Neon Cloud` in production, `postgres:16` in `docker-compose.yml`)  
> **ORM & Pool:** Spring Data JPA / Hibernate 6 (`batch_size: 25`, `order_inserts: true`, `order_updates: true`) + HikariCP (`maximum-pool-size: 10`, `minimum-idle: 2`)  
> **Scope Basis:** Verified across all 30 `@Entity` classes in `pos-backend/src/main/java/com/aniket/modal/`, repositories, and `src/main/resources/db/migration/`.

---

## 1. Full Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS ||--o| STORES : "owns (store_admin_id)"
    STORES ||--o{ USERS : "employs (store_id)"
    BRANCHES ||--o{ USERS : "assigns (branch_id)"
    BRANCHES ||--o| USERS : "managed_by (manager_id)"

    STORES ||--o{ BRANCHES : "operates"
    STORES ||--o| STORE_SETTINGS : "configures"
    STORES ||--o| STORE_SUBSCRIPTIONS : "tracks_status"
    STORES ||--o{ SUBSCRIPTIONS : "billing_history"
    STORES ||--o{ APPROVAL_REQUESTS : "submits"
    STORES ||--o{ CATEGORIES : "defines"
    STORES ||--o{ CUSTOMER : "registers"
    STORES ||--o{ BRANCH_INVENTORY : "stocks_store_catalog"

    SUBSCRIPTION_PLANS ||--o{ STORE_SUBSCRIPTIONS : "current_or_requested"
    SUBSCRIPTION_PLANS ||--o{ SUBSCRIPTIONS : "plan"
    SUBSCRIPTION_PLANS ||--o{ APPROVAL_REQUESTS : "requested_or_current"
    SUBSCRIPTIONS ||--o| PAYMENT : "settled_by"
    STORES ||--o{ PAYMENT : "pays (user_id)"

    CATEGORIES ||--o{ PRODUCTS : "groups"
    PRODUCTS ||--o{ BRANCH_INVENTORY : "priced_and_stocked"
    PRODUCTS ||--o{ INVENTORIES : "branch_stock"
    BRANCHES ||--o{ INVENTORIES : "holds"
    BRANCHES ||--o| BRANCH_SETTINGS : "configures"

    BRANCHES ||--o{ ORDERS : "processes"
    USERS ||--o{ ORDERS : "cashier_rings_up"
    CUSTOMER ||--o{ ORDERS : "places"
    ORDERS ||--o{ ORDER_ITEMS : "contains"
    PRODUCTS ||--o{ ORDER_ITEMS : "line_product"

    ORDERS ||--o{ REFUND : "refunded_by"
    BRANCHES ||--o{ REFUND : "branch"
    USERS ||--o{ REFUND : "cashier"
    SHIFT_REPORT ||--o{ REFUND : "recorded_in"

    BRANCHES ||--o{ SHIFT_REPORT : "hosts"
    USERS ||--o{ SHIFT_REPORT : "cashier_shift"

    CUSTOMER ||--o{ HELD_ORDERS : "linked_to"
    HELD_ORDERS ||--o{ HELD_ORDER_ITEMS : "parks"
    PRODUCTS ||--o{ HELD_ORDER_ITEMS : "references"

    USERS ||--o{ PASSWORD_RESET_TOKENS : "resets"

    USERS {
        bigint id PK
        string email UK
        string full_name
        string role
        boolean enabled
        boolean verified
        timestamp password_changed_at
        timestamp last_active_at
        bigint store_id FK
        bigint branch_id FK
    }

    STORES {
        bigint id PK
        string brand
        string status
        string gst_number
        string pan_number
        string currency
        double tax_rate
        bigint store_admin_id FK
    }

    BRANCHES {
        bigint id PK
        string name
        string phone
        string email
        boolean is_active
        bigint store_id FK
        bigint manager_id FK
    }

    PRODUCTS {
        bigint id PK
        string name
        string sku UK
        double mrp
        string brand
        bigint category_id FK
    }

    BRANCH_INVENTORY {
        bigint id PK
        bigint store_id FK
        bigint product_id FK
        int stock
        double selling_price
        double cost_price
        boolean is_active
        string batch_number
        date expiry_date
    }

    INVENTORIES {
        bigint id PK
        bigint branch_id FK
        bigint product_id FK
        int quantity
        timestamp last_updated
    }

    ORDERS {
        bigint id PK
        string offline_id UK
        boolean is_offline_synced
        double subtotal
        double discount
        double tax
        double total_amount
        int payment_type
        int status
        bigint branch_id FK
        bigint cashier_id FK
        bigint customer_id FK
        timestamp created_at
    }

    ORDER_ITEMS {
        bigint id PK
        int quantity
        double price
        bigint order_id FK
        bigint product_id FK
    }

    REFUND {
        bigint id PK
        string reason
        double amount
        string payment_type
        bigint order_id FK
        bigint shift_report_id FK
        bigint cashier_id FK
        bigint branch_id FK
    }

    SHIFT_REPORT {
        bigint id PK
        timestamp shift_start
        timestamp shift_end
        double total_sales
        double total_refunds
        double net_sales
        int total_orders
        bigint cashier_id FK
        bigint branch_id FK
    }
```

---

## 2. Complete Table-by-Table Schema Breakdown (All 30 Entities)

### 2.1 Multi-Tenant Identity, Onboarding & Access Control

| Table Name | Entity Class | Key Columns & Constraints | Relationships |
|---|---|---|---|
| `users` | `User` | `id` (PK), `email` (unique, not null), `password` (`WRITE_ONLY`), `fullName`, `phone`, `role` (`UserRole` STRING), `verified`, `enabled` (default `true`), `passwordChangedAt`, `lastLogin`, `lastActivity` | `ownedStore` (1:1 via `Store.storeAdmin`), `store` (N:1, `@OnDelete(SET_NULL)`), `branch` (N:1) |
| `password_reset_tokens` | `PasswordResetToken` | `id` (PK), `token` (unique, not null), `expiryDate` (not null) | `user` (N:1, `user_id` not null) |
| `stores` | `Store` | `id` (PK), `brand` (not null), `storeType`, `status` (`StoreStatus` STRING, default `PENDING`), `registrationRejectionReason` (`TEXT`), `@Embedded StoreContact` (`address` `TEXT`, `phone` unique, `email` unique), `gstNumber`, `panNumber`, `currency` (`INR`), `taxRate`, `timezone` (`Asia/Kolkata`), `acceptedPaymentMethods` (`cash,upi,card`), `upiId`, `merchantName`, `customMaxBranches`, `customMaxUsers`, `customMaxProducts` | `storeAdmin` (1:1 `store_admin_id`, unique, `@OnDelete(CASCADE)`) |
| `store_settings` | `StoreSettings` | `id` (PK), `emailNotifications`, `lowStockAlerts`, `salesReports`, `employeeActivity`, `twoFactorAuth`, `ipRestriction`, `passwordExpiry` (`90`), `sessionTimeout` (`30` min) | `store` (1:1 `store_id`, unique, `@OnDelete(CASCADE)`) |
| `branches` | `Branch` | `id` (PK), `name`, `address` (`TEXT`), `phone`, `email`, `@ElementCollection(EAGER) workingDays`, `openTime`, `closeTime`, `isActive` (default `true`) | `store` (N:1 `store_id`), `manager` (1:1, `CascadeType.REMOVE`) |
| `branch_settings` | `BranchSetting` | `id` (PK), `printerSettings` (`TEXT`), `taxSettings` (`TEXT`), `paymentSettings` (`TEXT`), `discountSettings` (`TEXT`), `createdAt`, `updatedAt` | `branch` (1:1 `LAZY`, `branch_id` unique, not null) |

### 2.2 Catalog, Dual-Layer Inventory & Customers

| Table Name | Entity Class | Key Columns & Constraints | Relationships |
|---|---|---|---|
| `categories` | `Category` | `id` (PK), `name`, `description` (`TEXT`) | `store` (N:1) |
| `products` | `Product` | `id` (PK via `SEQUENCE products_seq`, `allocationSize=1`), `name` (not null), `sku` (unique, not null), `description` (`TEXT`), `mrp` (not null), `brand`, `image` (`TEXT`) | `category` (N:1) |
| `branch_inventory` | `BranchInventory` | `id` (PK), `stock` (not null, default `0`), `sellingPrice` (not null), `isActive` (not null, default `true`), `batchNumber`, `manufacturingDate`, `expiryDate`, `costPrice`; migration `uk_store_product (store_id, product_id)` | `store` (N:1 not null), `product` (N:1 not null) |
| `inventories` | `Inventory` | `id` (PK), `quantity` (not null), `lastUpdated` | `branch` (N:1 not null), `product` (N:1 not null) |
| `customer` | `Customer` | `id` (PK), `fullName` (`@NotBlank`), `email`, `phone`, `loyaltyPoints` (not null, default `0`), `loyaltyStatus` (`Bronze`), `storeCredit` (not null, default `0.0`) | `store` (N:1 `store_id`) |

### 2.3 POS Orders, Held Carts, Refunds & Shifts

| Table Name | Entity Class | Key Columns & Constraints | Relationships |
|---|---|---|---|
| `orders` | `Order` | `id` (PK), `totalAmount`, `subtotal`, `discount`, `tax`, `createdAt`, `paymentType` (`PaymentType`), `status` (`OrderStatus`, default `COMPLETED`), `offlineId` (unique), `isOfflineSynced` (`false`), `cashAmount`, `upiAmount`, `cardAmount`, `loyaltyAmount`, `storeCreditAmount`, `loyaltyPointsRedeemed`, `loyaltyPointsEarned` | `branch` (N:1), `cashier` (N:1), `customer` (N:1), `items` (1:N `CascadeType.ALL`) |
| `order_items` | `OrderItem` | `id` (PK), `quantity`, `price` | `product` (N:1 `LAZY`, `product_id` nullable, `@OnDelete(SET_NULL)`), `order` (N:1) |
| `held_orders` | `HeldOrder` | `id` (PK), `branchId` (not null), `storeId`, `cashierId`, `cashierName`, `note`, `subtotal`, `tax`, `discountAmount`, `totalAmount`, `referenceTag` | `customer` (N:1 `customer_id`), `items` (1:N `CascadeType.ALL`, `orphanRemoval=true`) |
| `held_order_items` | `HeldOrderItem` | `id` (PK), `productName`, `sku`, `price`, `sellingPrice`, `quantity`, `image` | `heldOrder` (N:1 `LAZY`, `held_order_id` not null), `product` (N:1 `product_id`) |
| `refund` | `Refund` | `id` (PK), `reason`, `amount`, `createdAt`, `paymentType` (`PaymentType`) | `order` (N:1), `shiftReport` (N:1), `cashier` (N:1), `branch` (N:1) |
| `shift_report` | `ShiftReport` | `id` (PK), `shiftStart`, `shiftEnd`, `totalSales`, `totalRefunds`, `netSales`, `totalOrders`, `@Transient paymentSummaries` (`PaymentSummary`), `topSellingProducts`, `recentOrders` | `cashier` (N:1), `branch` (N:1), `refunds` (1:N `CascadeType.ALL`) |

### 2.4 SaaS Subscriptions, Payments, Approvals & Platform Operations

| Table Name | Entity Class | Key Columns & Constraints | Relationships |
|---|---|---|---|
| `subscription_plans` | `SubscriptionPlan` | `id` (PK), `name`, `description`, `price`, `billingCycle` (`BillingCycle`), `maxBranches`, `maxUsers`, `maxProducts`, feature flags (`enableAdvancedReports`, `enableInventory`, `enableIntegrations`, `enableEcommerce`, `enableInvoiceBranding`, `prioritySupport`, `enableMultiLocation`), `@ElementCollection extraFeatures`, `active` (`true`) | Referenced by `StoreSubscription`, `Subscription`, `ApprovalRequest` |
| `store_subscriptions` | `StoreSubscription` | `id` (PK), `status` (`StoreSubscriptionStatus` STRING, default `NONE`), `rejectionReason` | `store` (1:1 `store_id` unique), `currentPlan` (N:1), `requestedPlan` (N:1) |
| `subscriptions` | `Subscription` | `id` (PK), `startDate`, `endDate`, `status` (`SubscriptionStatus` STRING), `paymentGateway` (`PaymentGateway` STRING), `transactionId`, `paymentStatus` (`PaymentStatus`) | `store` (N:1 not null), `plan` (N:1 not null) |
| `approval_requests` | `ApprovalRequest` | `id` (PK), `type` (`ApprovalRequestType` STRING), `status` (`ApprovalRequestStatus` STRING, default `PENDING`), `subscriptionAction` (`SubscriptionAction` STRING), `paymentReference`, `rejectionReason`, `adminNotes`, `resolvedAt` | `store` (N:1 not null), `requestedBy` (N:1), `requestedPlan` (N:1), `currentPlan` (N:1), `resolvedBy` (N:1) |
| `payment` | `Payment` | `id` (PK), `amount`, `provider` (`PaymentGateway`), `providerPaymentId`, `transactionId`, `method`, `status` (`PaymentStatus` STRING), `failureReason`, `paidAt`, `refundId`, `createdAt`, `updatedAt` | `store` (N:1 `LAZY`, `@JoinColumn(name="user_id")`), `subscription` (1:1 `LAZY`) |
| `payment_order` | `PaymentOrder` | `id` (PK), `amount`, `status` (`PaymentOrderStatus.PENDING`), `paymentLinkId`, `planId` (not null) | `user` (N:1) |
| `notifications` | `Notification` | `id` (PK), `type` (`NotificationType` STRING), `priority` (`Priority` STRING), `title`, `message` (len `1000`), `entityType`, `entityId`, `actionUrl`, `recipientId` (not null), `read` (`false`), `deleted` (`false`, `@SQLRestriction("deleted = false")`) | Scoped by `recipientId` |
| `notification_preferences` | `NotificationPreference` | `id` (PK), `userId` (unique, not null), `newStoreRequests`, `storeApprovals`, `commissionUpdates`, `systemAlerts`, `emailNotifications` | Per-user preference row |
| `activity_logs` | `ActivityLog` | `id` (PK), `action` (not null), `description` (`TEXT`), `entityType`, `entityId`, `performedBy`, `status`, `createdAt` | Platform audit trail (90-day retention) |
| `alert_dismissals` | `AlertDismissal` | `id` (PK), `storeId` (not null), `alertType` (not null), `referenceId` (not null), `dismissedById`, `dismissedAt`, `snapshotValue` | Persists dismissed `StoreAlertDTO` items |
| `contact_inquiries` | `ContactInquiry` | `id` (PK), `name`, `email`, `storeName`, `message` (len `2000`), `status` (`"PENDING"`) | Public marketing contact form |
| `system_settings` | `SystemSetting` | `id` (PK), `settingKey` (unique, not null), `settingValue` (not null), **`@Version version`**, `lastModifiedBy`, `updatedAt` | Optimistically locked global settings |
| `system_settings_history` | `SystemSettingHistory` | `id` (PK), `settingKey`, `previousValue`, `newValue`, `modifiedBy`, `modifiedAt` | Audit history for `SystemSetting` changes |

---

## 3. Indexing, Query Performance & N+1 Prevention

### 3.1 Declared Database Indexes (`@Table(indexes = ...)`)

| Table | Index Name | Indexed Column(s) | Purpose |
|---|---|---|---|
| `users` | `idx_user_email`, `idx_user_store_id` | `email`, `store_id` | Fast JWT email lookup in `JwtValidator` & tenant staff queries |
| `stores` | `idx_store_admin_id` | `store_admin_id` | Resolve store by owner |
| `branches` | `idx_branch_store_id`, `idx_branch_is_active` | `store_id`, `isActive` | Multi-branch listing & active branch filters |
| `categories` | `idx_category_store_id`, `idx_category_name` | `store_id`, `name` | Store catalog category filtering |
| `products` | `idx_product_sku`, `idx_product_category_id` | `sku`, `category_id` | Barcode/SKU lookup & category counts |
| `branch_inventory` | `idx_branch_inventory_store_id`, `idx_branch_inventory_product_id` | `store_id`, `product_id` | Store catalog join & low-stock queries |
| `orders` | `idx_order_created_at`, `idx_order_branch_id`, `idx_order_cashier_id`, `idx_order_status` | `createdAt`, `branch_id`, `cashier_id`, `status` | Date-range analytics, cashier shift summaries, branch order history |
| `order_items` | `idx_order_item_order_id`, `idx_order_item_product_id` | `order_id`, `product_id` | Order line-item joins & top-product aggregations |
| `held_orders` | `idx_held_orders_branch_id` | `branch_id` | Cashier parked-cart listing |
| `notifications` | `idx_notif_recipient`, `idx_notif_read`, `idx_notif_deleted`, `idx_notif_created_at` | `recipientId`, `read`, `deleted`, `createdAt` | Paginated unread notifications & 90-day cleanup |
| `activity_logs` | `idx_activity_logs_created_at`, `idx_activity_logs_action` | `createdAt DESC`, `action` | Super Admin audit log pagination & filtering |
| `alert_dismissals` | `idx_alert_dismissal_store_ref` | `storeId, alertType, referenceId` | Lookup & cleanup of dismissed low-stock/anomaly alerts |
| `store_subscriptions` | `idx_store_sub_store_id`, `idx_store_sub_status` | `store_id`, `status` | Fast subscription guard evaluation |
| `system_settings` | `idx_sysset_key` | `settingKey` | Fast `maintenanceMode` lookup in `MaintenanceModeFilter` |

### 3.2 N+1 Prevention & Bulk Patterns
- **Join Fetching:** `BranchInventoryRepository.findByStoreId` explicitly uses `JOIN FETCH bi.product p LEFT JOIN FETCH p.category c JOIN FETCH bi.store s` to load a store's 3,500+ SKU catalog without N+1 lazy queries.
- **Chunked Bulk Import:** `ProductServiceImpl.bulkCreateProducts` checks existing SKUs in 1,000-item chunks and flushes/clears the JPA `EntityManager` every 100 items to keep Hibernate's first-level cache bounded.
- **Bulk Updates with Cache Synchronization:** `OrderItemRepository.nullifyProductReference`, `BranchInventoryRepository.deleteByProductId`, `InventoryRepository.deleteByProductId`, `NotificationRepository`, and `ActivityLogRepository` annotate `@Modifying(clearAutomatically = true)` to avoid stale persistence contexts.

---

## 4. Schema Migration, Data Integrity & Current Gaps

- **Migration Strategy:** `pos-backend/src/main/resources/db/migration/` contains 7 SQL migration scripts (`V20260730120000` through `V20260901000000`), while `application.yml` uses `hibernate.ddl-auto: update` and `DataMigrationRunner` (`ApplicationRunner`) executes idempotent startup DDL/backfills via `JdbcTemplate` (e.g., dropping legacy `orders_payment_type_check` constraints, seeding missing `inventories` rows, initializing `StoreSubscription` records).
- **Soft-Delete & Retention:**
  - `Notification` uses `@SQLRestriction("deleted = false")` with a daily 02:00 AM cron job (`NotificationServiceImpl.cleanupOldNotifications`) soft-deleting records > 90 days old.
  - `OrderItem.product` uses `@OnDelete(SET_NULL)` and `OrderItemRepository.nullifyProductReference` so deleting a SKU from the catalog preserves historical order totals and receipts.
- **Current Schema & Query Gaps (Hardening Next Steps):**
  1. **Flyway Not Wired:** `pom.xml` has no `flyway-core` dependency; `db/migration/*.sql` scripts are not automatically tracked by a schema history table. Integrating Flyway and switching to `ddl-auto: validate` is recommended for production safety.
  2. **Ordinal Enum Coupling in `Order`:** `Order.paymentType` and `Order.status` do not specify `@Enumerated(EnumType.STRING)` (unlike `Store`, `User`, `Notification`), so Hibernate stores ordinal integers (`OrderRepository.getDailySales` native SQL hardcodes `o.status = 0`). Reordering `OrderStatus` or `PaymentType` enum constants would break historical rows unless migrated to `STRING`.
  3. **Dual Inventory Tables:** `branch_inventory` is uniquely keyed by `(store_id, product_id)` (`uk_store_product`) while `inventories` is keyed by `(branch_id, product_id)`. Both must be locked and mutated in lockstep.
  4. **Missing Index on `inventories(branch_id, product_id)` & `customer`:** Adding explicit unique/composite indexes on `inventories(branch_id, product_id)` and `customer(store_id, phone)` will speed up branch checkout locks and customer POS lookups.
