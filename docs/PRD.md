# NexPOS — Product Requirements Document (PRD)

> **System:** NexPOS (`POS-SYSTEM`) — Multi-Tenant Retail Point of Sale & Branch Operations Platform  
> **Scope Basis:** Verified directly against `pos-backend` (`Spring Boot 3.5.3` / `Java 17`) and `pos-frontend` (`React 19.1` / `Vite 7.0`).

---

## 1. Problem Statement & Retail Pain Points Solved

Multi-branch retail stores, supermarkets, and grocery outlets frequently struggle with disconnected billing counters, inconsistent branch-level inventory, and fragmented operational oversight:

1. **Checkout Queue Latency:** Traditional POS tools require slow server round-trips for every catalog search or cart update, slowing down billing during peak hours.
2. **Inventory Divergence & Overselling:** Without atomic, branch-scoped stock deduction, two cashiers billing the last unit of an SKU simultaneously can cause negative inventory.
3. **Network Interruptions at Counter:** Internet drops halt billing completely unless orders can be queued locally and reconciled idempotently once connectivity returns.
4. **Unstructured Cart Interruptions:** Customers stepping away mid-checkout block the billing lane when cashiers cannot park and recall active carts.
5. **Lack of Multi-Tenant & Role Isolation:** Retail chains need clear separation between platform operators (`ROLE_ADMIN`), store owners/managers (`ROLE_STORE_ADMIN`, `ROLE_STORE_MANAGER`), branch supervisors (`ROLE_BRANCH_ADMIN`, `ROLE_BRANCH_MANAGER`), and counter staff (`ROLE_BRANCH_CASHIER`).
6. **Delayed Fraud & Anomaly Visibility:** High-value refunds, refund frequency spikes, low-stock items, and inactive cashier terminals often go unnoticed until end-of-month audits.

---

## 2. User Personas & Role Capabilities

Derived directly from `com.aniket.domain.UserRole` and frontend route trees (`pos-frontend/src/App.jsx`, `pos-frontend/src/routes/`):

| Persona | Backend Role (`UserRole`) | Frontend Entry Route | Core Responsibilities & Capabilities |
|---|---|---|---|
| **Super Admin** | `ROLE_ADMIN` | `/super-admin` | Platform governance, store onboarding approvals/rejections, subscription plan pricing CRUD, quota overrides, global audit logs, maintenance mode toggle, store impersonation (`X-Impersonate-Store-Id`), contact inquiries, system health & email preferences. |
| **Store Admin (Owner)** | `ROLE_STORE_ADMIN` | `/store/dashboard` | Store onboarding, multi-branch creation/management, master catalog & category CRUD, bulk CSV/Excel import, staff provisioning, subscription purchase/upgrade (Razorpay), store-wide analytics, anomaly alerts & settings. |
| **Store Manager** | `ROLE_STORE_MANAGER` | `/store/dashboard` | Catalog & category management, inventory adjustments, store employee management, store-wide analytics, alerts, and store settings (cannot delete stores or create/delete branches via `BranchController`). |
| **Branch Admin** | `ROLE_BRANCH_ADMIN` | `/branch` | Branch-level oversight, branch settings (tax/printer/payment/discount JSON config), branch inventory management, branch staff provisioning/toggling/password reset, orders, refunds, shift reports, branch analytics, and stand-in POS access. |
| **Branch Manager** | `ROLE_BRANCH_MANAGER` | `/branch` | Operational floor oversight, branch orders/refunds/transactions, branch inventory CRUD, branch staff management (restricted by role hierarchy in `EmployeeServiceImpl`), customer management, shift reports, and branch analytics. |
| **Branch Cashier** | `ROLE_BRANCH_CASHIER` | `/cashier` | High-speed POS billing terminal (`/cashier`), park/recall held orders (`/api/cashier/held-orders`), customer lookup & loyalty/store credit usage, order history, returns/refunds, and shift start/end summary. |
| **Customer** | `ROLE_CUSTOMER` | Public signup (`/auth/signup`) | Default role assigned on public `/auth/signup` (`AuthServiceImpl`). Loyalty & store-credit profiles are managed by store/branch staff via `Customer` entity (`/api/customers`). |

---

## 3. Core Functional Requirements & User Journeys

### 3.1 Multi-Tenant Store Onboarding & Subscription Gating
- **Journey:** Store owner registers via `POST /auth/onboarding` (`OnboardingRequestDTO`) → creates `User` (`ROLE_STORE_ADMIN`), `Store` (`StoreStatus.PENDING`), `StoreSubscription` (`StoreSubscriptionStatus.NONE`), and `ApprovalRequest` (`ApprovalRequestType.STORE_REGISTRATION`, `PENDING`).
- **Gating (`SubscriptionGuardFilter` + `ProtectedStoreRoute`):** Until Super Admin approves the store (`StoreStatus.ACTIVE`) and an active subscription exists (`StoreSubscriptionStatus.ACTIVE`), mutations to operational `/api/**` routes return HTTP `403` with machine-readable codes (`REGISTRATION_PENDING`, `SUBSCRIPTION_NONE`, etc.), while profile/onboarding/billing routes remain whitelisted.
- **Resubmission:** Rejected registrations or subscriptions can be resubmitted via `POST /api/approval-requests/re-register` and `POST /api/approval-requests/re-request-subscription`.

### 3.2 Master Catalog & Dual-Layer Inventory Management
- **Catalog (`Product`, `Category`):** Store Admins/Managers create SKUs manually or via bulk import (`POST /api/products/bulk`, chunked batching with `SubscriptionPlan.maxProducts` quota enforcement).
- **Inventory (`BranchInventory` + `Inventory`):** Store-level stock and pricing (`sellingPrice`, `costPrice`, `batchNumber`, `manufacturingDate`, `expiryDate`) live in `branch_inventory`, while branch-level stock quantities (`quantity`) are mirrored in `inventories` and kept synchronized on order creation, refunds, and manual adjustments (`InventoryServiceImpl`).

### 3.3 High-Speed Cashier Checkout & Offline Resilience
- **POS Terminal (`pos-frontend/src/pages/cashier/` + `cartSlice.js`):** Supports instant catalog search, barcode lookup, keyboard hotkeys, cart persistence in `localStorage` (`pos_cart_items`), discount application, tax computation, customer attachment, and loyalty point / store-credit redemption.
- **Payment Types (`PaymentType`):** `CASH`, `CARD`, `UPI`, `SPLIT` (combining `cashAmount`, `upiAmount`, `cardAmount`, `loyaltyAmount`, `storeCreditAmount`), and `STORE_CREDIT`. Validated against `Store.acceptedPaymentMethods`.
- **Offline Queue & Idempotent Sync (`offlineDb.js`, `useOfflineSync.js`, `POST /api/orders/bulk-sync`):** When offline, orders are stored in browser IndexedDB (`SmartPos_OfflineDB.pendingOrders`) with a unique `offlineId` and auto-synced when connectivity returns; `OrderServiceImpl.bulkSyncOfflineOrders` deduplicates via `orderRepository.findByOfflineId(...)`.

### 3.4 Park & Recall Held Orders
- **Journey:** Cashiers suspend an active cart via `POST /api/cashier/held-orders` (`HeldOrder`, `HeldOrderItem`) with an optional `referenceTag` and `note`, view parked carts (`GET /api/cashier/held-orders`), and recall/delete (`DELETE /api/cashier/held-orders/{id}`) without holding database inventory locks.

### 3.5 Returns, Refunds & Stock Restoration
- **Journey:** `POST /api/refunds` (`RefundServiceImpl.createRefund`) supports both **partial item-level returns** (`RefundDTO.items`) and **full-order refunds**. Restores returned quantities atomically to both `BranchInventory` and `Inventory` and marks the order `OrderStatus.REFUNDED` once fully returned.

### 3.6 Shift Management & Anomaly Detection
- **Shifts (`ShiftReportController`):** Cashiers start shifts (`POST /api/shift-reports/start`), inspect live progress (`GET /api/shift-reports/current`), and close shifts (`PATCH /api/shift-reports/end`), aggregating `totalSales`, `totalRefunds`, `netSales`, `totalOrders`, `paymentSummaries`, and `topSellingProducts`.
- **Anomaly Alerts (`StoreAnalyticsServiceImpl.getStoreAlerts`):** Flags inactive cashiers (`>= 7` days default), low-stock SKUs (`< 10` units default), branches with zero sales on scheduled working days, and refund spikes (single refund `> 5000`, `>= 3` refunds/cashier/day, or `> 200%` of 7-day rolling baseline). Alerts can be dismissed via `AlertDismissal`.

---

## 4. Non-Functional Requirements

| Category | Implemented Behavior / Target | Source Reference |
|---|---|---|
| **Multi-Tenant Isolation** | Store-scoped queries, IDOR checks (`verifyStoreAdminAccess`, `verifyBranchAccess`, `UserController` store check), and `SubscriptionGuardFilter` quota/status checks. | `StoreAnalyticsController.java`, `BranchAnalyticsController.java`, `SubscriptionGuardFilter.java` |
| **Transactional Integrity** | `@Transactional` boundaries on checkout, bulk sync, inventory updates, and refunds; sorted `PESSIMISTIC_WRITE` row locks eliminate deadlocks and overselling. | `OrderServiceImpl.java`, `RefundServiceImpl.java`, `InventoryServiceImpl.java` |
| **Security & Abuse Control** | Stateless HMAC-SHA256 JWT (24h expiry), BCrypt password hashing, CSP/HSTS/X-Frame-Options headers, password-change & inactivity session invalidation, Bucket4j IP rate limits on auth/contact endpoints. | `SecurityConfig.java`, `JwtValidator.java`, `AuthController.java` |
| **Real-Time Telemetry** | STOMP over WebSocket (`/ws`, `/ws/websocket`) pushing notifications to `/topic/admin-notifications/{userId}` on order creation, low stock, refunds, shifts, and employee events. | `WebSocketConfig.java`, `BranchNotificationEventListener.java`, `useWebSocket.js` |
| **Auditability** | Persistent `ActivityLog` (`90`-day cleanup scheduler) and `SystemSettingHistory` (with `@Version` optimistic locking on `SystemSetting`). | `ActivityLogCleanupScheduler.java`, `SystemSettingServiceImpl.java` |

---

## 5. In-Scope vs. Out-of-Scope Decisions

| In-Scope (Implemented) | Out-of-Scope / Current Gaps |
|---|---|
| Multi-tenant Store & Branch hierarchy with 6 active staff/admin roles (`ROLE_ADMIN` through `ROLE_BRANCH_CASHIER`) | Dedicated customer self-service storefront / e-commerce portal (only `ROLE_CUSTOMER` signup exists) |
| Dual-table atomic stock decrement & restoration (`BranchInventory` + `Inventory`) with deadlock-free lock ordering | Multi-warehouse / inter-branch automated stock transfer workflows |
| IndexedDB offline order queuing (`SmartPos_OfflineDB`) and idempotent `offlineId` bulk sync | Full offline-first conflict resolution for concurrent price/catalog edits |
| Razorpay SaaS subscription payments (`PaymentController`, HMAC-SHA256 verification) | Live Razorpay webhook endpoint for asynchronous server-to-server settlement callbacks |
| Client-computed GST (`cartSlice.js` / `BranchSetting.taxSettings`) & `jsPDF` receipt/invoice export | **Gap:** Server-side HSN/slab tax recalculation in `OrderServiceImpl` (currently accepts `dto.getTax()` from client) |
| Shift sales & payment-method aggregation (`ShiftReportServiceImpl`) | **Gap:** Opening/closing physical cash drawer float & expected-vs-actual cash variance tracking in `ShiftReport` |
