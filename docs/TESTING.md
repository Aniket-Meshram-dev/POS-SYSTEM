# NexPOS — Test Strategy & Critical Edge-Case Matrix

> **Scope Basis:** Verified directly against `pos-backend/src/test/java/com/aniket/` (12 JUnit 5 test files) and `scripts/` (2 Playwright automation scripts).  
> **Note:** No live test execution (`mvn test`) was triggered during documentation generation; status below reflects the inspected test source files.

---

## 1. Existing Automated Test & Script Inventory

### 1.1 Backend Tests (`pos-backend/src/test/java/com/aniket/`)
| Test Class | Type | Verified Scenarios Covered in Code |
|---|---|---|
| `service/OrderServiceImplConcurrencyTest` | `@SpringBootTest` Concurrency | Spawns 2 threads with `CountDownLatch` simultaneously ordering the last `1` unit of stock; asserts 1 succeeds, 1 fails, and DB stock stays `0` (never negative). |
| `service/InventoryAuditTest` | `@SpringBootTest` Integration | Runs `DataMigrationRunner`, verifies dual-table (`branch_inventory` & `inventories`) decrement on `createOrder`, rollback on insufficient stock, dual restoration on `createRefund`, and idempotent seeding. |
| `service/OrderServiceImplTest` | `@SpringBootTest` Integration | Tests `orderService.createOrder` with `PaymentType.SPLIT`, `Customer` association, and `offlineId`. |
| `service/StoreGatingAndMultiTenancyTest` | `@SpringBootTest` `@Transactional` | Tests `StoreSubscriptionService` & `StoreSettingsService` for `ROLE_STORE_MANAGER`, GST/PAN updates, cross-store `AccessDeniedException` isolation, and `ROLE_ADMIN` cross-store access. |
| `controller/EmployeeControllerLiveAuditTest` | `@SpringBootTest` + `MockMvc` | Tests `GET /api/employees/branch/1`, role hierarchy `403` (`ROLE_BRANCH_MANAGER` vs `ROLE_BRANCH_ADMIN`), `toggle-access`, `reset-password`, and `/performance`. |
| `service/EmployeeManagementAuditTest` | `@SpringBootTest` Integration | Tests `toggleEmployeeAccess` login blocking, `passwordChangedAt` vs old JWT `iat` invalidation, role-hierarchy `AccessDeniedException`, and `getEmployeePerformance`. |
| `service/EmailServiceAndTemplatesTest` | Unit (`MockitoExtension`) | Tests all 9 `EmailTemplateServiceImpl` HTML builders, `EmailServiceImpl` dispatch, and dummy/test email bypass. |
| `service/BranchVerificationHelperTest` | `@SpringBootTest` Integration | Verifies `BranchAnalyticsService` overview, daily chart, top products, and top cashiers. |
| `service/ReassignCashierOrdersTest` | `@SpringBootTest` Integration | Verifies `BranchAnalyticsService` active cashiers and top cashiers after order reassignment. |
| `SetPasswordsTest` | `@SpringBootTest` Security | Verifies `BCryptPasswordEncoder` independent salts and password matching. |
| `PosSystemApplicationTests` | `@SpringBootTest` Smoke | Verifies Spring application context loads cleanly (`contextLoads()`). |
| `service/EmailDispatchTest` | `@Disabled` Manual | Direct `JavaMailSenderImpl` SMTP verification (`@Disabled("Manual verification only")`). |

### 1.2 Automation Scripts (`scripts/`) & Frontend Gaps
- `scripts/capture_screenshots.js` & `scripts/record_full_walkthrough.js`: Standalone Playwright (`^1.50.0`) scripts targeting `https://pos-system-97v.pages.dev` to capture 9 role screenshots and a 1080p walkthrough video (not assertion-based E2E tests).
- **Current Test Gaps:**
  1. `pos-frontend` has no Vitest/Jest unit tests (e.g., for `cartSlice.js` selectors or `offlineDb.js`) or assertion-based Playwright E2E suite.
  2. Several backend `@SpringBootTest` classes query/mutate live configured database records rather than isolated **Testcontainers** PostgreSQL instances.
  3. No automated controller tests yet for `HeldOrderController`, `PaymentController` (Razorpay signature verification), `OrderController.bulkSyncOfflineOrders`, or `StoreAnalyticsServiceImpl.detectRefundSpikes`.

---

## 2. Critical Edge-Case Test Matrix (18 High-Value Interview Scenarios)

| Test ID | Module | Scenario | Preconditions | Input / Action | Expected Result | Priority |
|---|---|---|---|---|---|---|
| `TC-INV-01` | Checkout Concurrency | Simultaneous checkout of last stock unit | SKU has `BranchInventory.stock = 1`, `Inventory.quantity = 1` | Two cashiers submit `POST /api/orders` (`qty=1`) concurrently | Sorted `PESSIMISTIC_WRITE` locks serialize TXs: 1 returns `201`, 1 throws `InsufficientStockException` (`409`); final stock `0`. | P0 |
| `TC-INV-02` | Deadlock Prevention | Reverse-order multi-SKU concurrent carts | Products `#10` & `#25` in stock | Cashier A orders `[10, 25]`, Cashier B orders `[25, 10]` simultaneously | Both lock `#10` before `#25`; zero PostgreSQL deadlocks. | P0 |
| `TC-INV-03` | Stock Rollback | Multi-item order fails on 2nd item | Item A `stock=5`, Item B `stock=1` | `POST /api/orders` with `Item A (qty=2), Item B (qty=3)` | `409 Conflict`; `@Transactional` rolls back Item A so `stock` stays `5`. | P0 |
| `TC-ORD-01` | Offline Sync Idempotency | Duplicate retry of offline order batch | Offline order queued with `offlineId="OFF-123"` | `POST /api/orders/bulk-sync` called twice with same `offlineId` | Second call skips existing `offlineId` via `findByOfflineId`; single order in DB, no double stock deduction. | P0 |
| `TC-ORD-02` | Payment Method Guard | Disallowed tender type at checkout | `Store.acceptedPaymentMethods = "cash,upi"` | `POST /api/orders` with `paymentType = CARD` | `UserException` (`400 Bad Request`) rejecting disallowed payment method. | P1 |
| `TC-ORD-03` | Discount Cap | Discount exceeds order subtotal | Item `sellingPrice = 100`, `qty = 1` | `POST /api/orders` with `discount = 500` | `OrderServiceImpl` caps `discount = 100` (`min(discount, subtotal)`); `totalAmount >= 0`. | P1 |
| `TC-LOY-01` | Loyalty & Store Credit | Redeem points & store credit on checkout | Customer has `points=250`, `storeCredit=100` | Checkout redeeming `100` points and `50` store credit | Points & credit deducted atomically; `loyaltyStatus` recalculated from updated balance. | P1 |
| `TC-REF-01` | Partial Refund | Return subset of items from order | `Order` has `Item A (qty=3)` | `POST /api/refunds` returning `Item A (qty=1)` | Stock `+1` in both tables; `OrderItem.quantity` becomes `2`; `Order.status` remains `COMPLETED`. | P0 |
| `TC-REF-02` | Duplicate Full Refund | Refunding an already `REFUNDED` order | `Order.status = REFUNDED` | `POST /api/refunds` for same `orderId` | Rejected; stock is NOT incremented a second time. | P0 |
| `TC-SEC-01` | Cross-Tenant IDOR | Store A manager reads Store B analytics | Store A (`id=1`), Store B (`id=2`) | Store A token calls `GET /api/store/analytics/2/overview` | `403 Forbidden` via `verifyStoreAdminAccess`. | P0 |
| `TC-SEC-02` | WebSocket Snooping | User subscribes to another user's topic | User `id=5` connected via STOMP | `SUBSCRIBE /topic/admin-notifications/9` | `AccessDeniedException` in `WebSocketConfig.configureClientInboundChannel`. | P0 |
| `TC-SEC-03` | Token Revocation | Password reset invalidates active JWT | User logs in (`JWT_1`), then resets password | Request with `JWT_1` (`iat < passwordChangedAt`) | `401 Unauthorized` (`Session invalidated due to password change`). | P0 |
| `TC-SEC-04` | Session Inactivity | Idle terminal exceeds store timeout | `StoreSettings.sessionTimeout = 15`, `lastActivity` 20 min ago | Authenticated request with valid 24h JWT | `401 Unauthorized` (`Session expired due to inactivity`). | P1 |
| `TC-SUB-01` | Subscription Gate | Pending store attempts product creation | `Store.status = PENDING` or `StoreSubscription = NONE` | `POST /api/products` | `403 Forbidden` from `SubscriptionGuardFilter` with `REGISTRATION_PENDING` / `SUBSCRIPTION_NONE`. | P0 |
| `TC-SUB-02` | Plan Quota Limit | Exceeding `maxProducts` on bulk import | Plan `maxProducts = 10`, store has `9` | `POST /api/products/bulk` with 3 new SKUs | `PlanLimitExceededException` (`403 Forbidden`). | P1 |
| `TC-PAY-01` | Razorpay Signature | Tampered payment verification signature | `Payment` in `PENDING` state | `POST /api/payments/verify` with invalid `razorpaySignature` | Signature verification fails; `Payment` marked `FAILED`, subscription NOT activated. | P0 |
| `TC-SHF-01` | Duplicate Shift Guard | Cashier opens two shifts same day | Active/existing `ShiftReport` today | `POST /api/shift-reports/start` again same calendar day | Throws exception preventing duplicate shift for same cashier/day. | P1 |
| `TC-ALR-01` | Refund Spike Anomaly | Cashier exceeds daily refund count | `ALERTS_REFUND_FREQUENCY = 3` | Cashier processes 3rd refund today | `StoreAnalyticsServiceImpl.getStoreAlerts` surfaces refund frequency spike alert. | P2 |

---

## 3. Practical Test Pyramid Roadmap

1. **Unit Tests (Fast, No Spring Context):**
   - Backend: Expand Mockito unit tests for `OrderServiceImpl` price/discount/loyalty math, `StoreAnalyticsServiceImpl.detectRefundSpikes`, and `RazorpayService` HMAC verification.
   - Frontend: Add **Vitest** unit tests for `cartSlice.js` (GST/discount selectors, stock ceiling enforcement) and `offlineDb.js`.
2. **Integration Tests (Isolated Postgres via Testcontainers):**
   - Replace live-DB dependencies in `@SpringBootTest` classes with `@Testcontainers` (`postgres:16`) and `@Sql` fixtures so `OrderServiceImplConcurrencyTest`, `SubscriptionGuardFilter`, and `bulkSyncOfflineOrders` run deterministically in CI.
3. **E2E Regression Suite (Playwright):**
   - Extend `scripts/` with assertion-backed Playwright tests covering: Login → Cashier Checkout → Park/Recall Held Order → Partial Refund → Shift End.
