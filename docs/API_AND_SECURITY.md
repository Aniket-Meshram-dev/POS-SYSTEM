# NexPOS — REST API Contract, Authentication & RBAC Security

> **Scope Basis:** Verified directly against `SecurityConfig.java`, `JwtProvider.java`, `JwtValidator.java`, `WebSocketConfig.java`, and all 26 controller files in `pos-backend/src/main/java/com/aniket/controller/`.

---

## 1. Authentication, JWT Lifecycle & Security Filter Chain

### 1.1 JWT Generation & Validation (`JwtProvider.java`, `JwtValidator.java`, `JwtConstant.java`)
- **Algorithm & Key:** HMAC-SHA256 via JJWT `0.12.6` (`Keys.hmacShaKeyFor(...)`). Secret resolved from `JWT_SECRET` env var / system property / `.env` file (`JwtConstant.resolveSecretKey()`). Fails fast with `IllegalStateException` if absent.
- **Token Claims & TTL:** `issuedAt = now`, `expiration = now + 86,400,000 ms` (**24 hours**), claims: `email`, `authorities` (comma-separated role string).
- **Password Storage:** `BCryptPasswordEncoder` (`SecurityConfig.passwordEncoder()`); password strength (min 8 chars, upper, lower, digit) enforced on signup and reset (`AuthServiceImpl`).
- **Immediate Revocation & Session Guard (`JwtValidator`):** On every authenticated request, `JwtValidator` loads `User` from `userRepository.findByEmail(email)` and rejects (`401 Unauthorized`) if:
  1. `user.getEnabled()` is `false` (employee access toggled off).
  2. Token `iat + 1000ms < user.getPasswordChangedAt()` (invalidates all pre-reset/pre-password-change JWTs).
  3. Inactivity elapsed since `user.getLastActivity()` exceeds `StoreSettings.sessionTimeout` (default `30` min, minimum enforced `10` min).

### 1.2 Spring Security Filter Pipeline (`SecurityConfig.java`)
Requests pass through the stateless security chain in this exact order:
1. `CORS` & **Security Headers:** `X-Content-Type-Options`, `X-Frame-Options: DENY`, `HSTS` (`max-age=31536000; includeSubDomains`), and `Content-Security-Policy` (`frame-ancestors 'none'`).
2. `JwtValidator` (registered before `BasicAuthenticationFilter`) — validates Bearer JWT, sets `SecurityContextHolder` & request attribute `AUTHENTICATED_USER`.
3. `LastActivityFilter` (after `JwtValidator`) — updates `user.lastActivity` in DB, throttled to once every **5 minutes**.
4. `MaintenanceModeFilter` (after `JwtValidator`) — checks `SystemSetting("maintenanceMode")`; returns `503 Service Unavailable` on `/api/**` for non-`ROLE_ADMIN` users.
5. `SubscriptionGuardFilter` (after `MaintenanceModeFilter`) — blocks non-whitelisted `/api/**` routes with `403 Forbidden` if `Store.status != ACTIVE` (`REGISTRATION_PENDING` / `REJECTED` / `BLOCKED`), `StoreSubscription.status != ACTIVE` (`SUBSCRIPTION_NONE` / `PENDING` / `REJECTED`), or gated plan features (`FEATURE_NOT_ENABLED` for monthly/category analytics when `enableAdvancedReports == false`).

### 1.3 Rate Limiting (`Bucket4j` 8.10.1)
Per-IP (using last `X-Forwarded-For` entry or `remoteAddr`) or shared token buckets configured in controllers:
- `POST /auth/login` → **20 requests / minute** per IP (`AuthController`)
- `POST /auth/signup` → **10 requests / minute** per IP (`AuthController`)
- `POST /auth/forgot-password` → **5 requests / minute** per IP (`AuthController`)
- `POST /api/public/contact-inquiries` → **5 requests / minute** per IP (`ContactInquiryController`)
- `PUT /api/super-admin/settings/profile` & `/password` → **5 requests / minute** shared bucket (`SuperAdminSettingsController`)

---

## 2. 6-Tier RBAC Permission Matrix

Verified directly against `SecurityConfig.java` URL matchers and controller `@PreAuthorize` annotations (`ROLE_ADMIN` = Super Admin):

| Functional Module / Endpoint Group | `ADMIN` | `STORE_ADMIN` | `STORE_MANAGER` | `BRANCH_ADMIN` | `BRANCH_MANAGER` | `BRANCH_CASHIER` |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **Super Admin Console, Stores & Approvals** (`/api/super-admin/**`) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Notifications** (`/api/super-admin/notifications/**`) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Store Onboarding / Deletion** (`POST/DELETE /api/stores`) | ✅ (`/{id}`) | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Store Settings** (`/api/stores/settings`) | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Store Subscription & Razorpay Payments** (`/api/subscriptions/**`, `/api/payments/**`) | ✅ | ✅ | ✅ (`/payments`, `GET`) | ❌ | ❌ | ❌ |
| **Branch CRUD** (`POST/DELETE /api/branches`) | ✅ | ✅ | 👁️ `GET` | 👁️ `GET/PUT` | 👁️ `GET/PUT` | 👁️ `GET` |
| **Branch Settings** (`/api/branches/{id}/settings`) | ✅ | ✅ | ✅ | ✅ | ✅ | 👁️ `GET` |
| **Store Analytics & Alerts** (`/api/store/analytics/**`) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Branch Analytics** (`/api/branch-analytics/**`) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Product Catalog** (`POST/PATCH/DELETE /api/products/**`) | ✅ | ✅ | ✅ | 👁️ `GET` | 👁️ `GET` | 👁️ `GET` |
| **Categories** (`POST/PUT/DELETE /api/categories/**`) | ❌ | ✅ | ✅ | 👁️ `GET` | 👁️ `GET` | 👁️ `GET` |
| **Inventory Adjustments** (`POST/PUT/DELETE /api/inventories/**`) | ✅ | ✅ | ✅ | ✅ | ✅ | 👁️ `GET` |
| **Employee Management** (`/api/employees/**`) | ❌ | ✅ (Store) | ✅ (Store) | ✅ (Branch) | ✅ (Branch) | ❌ |
| **Customers & Loyalty** (`/api/customers/**`) | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ (No `DELETE`) |
| **Orders & Bulk Sync** (`POST /api/orders`, `/bulk-sync`) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Delete Orders** (`DELETE /api/orders/{id}`) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Held Orders (Park/Recall)** (`/api/cashier/held-orders/**`) | ❌ | ✅ | ❌ | ✅ | ✅ | ✅ |
| **Refunds** (`POST /api/refunds`, `GET /api/refunds`) | ✅ | ✅ | ✅ | ✅ (`POST/GET` scoped) | ✅ (`POST/GET` scoped) | ✅ (`POST/GET` scoped) |
| **Shift Reports** (`/api/shift-reports/**`) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (Own/Branch) |

> **Note on `ROLE_CUSTOMER`:** Assigned automatically by `POST /auth/signup` (`AuthServiceImpl`). Public `/auth/**`, `/`, `/error`, `/ws/**`, `GET /api/subscription-plans/**`, and `POST /api/public/contact-inquiries` do not require a JWT.

---

## 3. Grouped REST & WebSocket API Reference

### 3.1 Authentication & Profile (`AuthController`, `UserController`)
| Method | Endpoint | Auth / Guard | Request / Response DTO |
|---|---|---|---|
| `POST` | `/auth/onboarding` | Public | `OnboardingRequestDTO` → `ApiResponseBody<AuthResponse>` |
| `POST` | `/auth/signup` | Public (10/min IP) | `UserDTO` → `ApiResponseBody<AuthResponse>` |
| `POST` | `/auth/login` | Public (20/min IP) | `LoginDto` → `ApiResponseBody<AuthResponse>` |
| `POST` | `/auth/forgot-password` | Public (5/min IP) | `ForgotPasswordRequest` → `ApiResponse` |
| `POST` | `/auth/reset-password` | Public | `ResetPasswordRequest` → `ApiResponse` |
| `GET` | `/auth/diagnostic-email?to=` | Public | Email provider diagnostic map |
| `GET` | `/api/users/profile` | Authenticated | `UserDTO` |
| `GET` | `/api/users/{userId}` | Admin / Managers (+ store IDOR check) | `UserDTO` |

### 3.2 Super Admin Platform & Approvals (`AdminDashboardController`, `ApprovalRequestController`, `SuperAdminSettingsController`)
| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/super-admin/dashboard/summary`, `store-registrations`, `store-status-distribution`, `recent-activities` | Platform KPIs, charts & recent logs |
| `POST` | `/api/super-admin/stores/{id}/impersonate` | Impersonate store context |
| `PATCH` | `/api/super-admin/stores/{id}/quota-override` | Override `customMaxBranches`, `customMaxUsers`, `customMaxProducts` |
| `GET` | `/api/super-admin/system/health`, `/api/super-admin/audit-logs` | JVM/DB health & paginated `ActivityLog` |
| `GET` / `PUT` | `/api/super-admin/requests`, `/requests/{id}/approve`, `/requests/{id}/reject` | Merchant registration & subscription approvals |
| `GET` / `PUT` | `/api/super-admin/settings/system`, `/notification-preferences`, `/profile`, `/password` | Maintenance mode & admin config |

### 3.3 Store, Branch, Catalog & Inventory
| Controller | Key Endpoints |
|---|---|
| `StoreController` | `POST /api/stores`, `GET /api/stores/admin`, `GET /api/stores/employee`, `GET/PUT/DELETE /api/stores/{id}`, `PUT /api/stores/{storeId}/moderate`, `POST /api/stores/add/employee` |
| `BranchController` & `BranchSettingController` | `POST/GET/PUT/DELETE /api/branches/**`, `GET /api/branches/store/{storeId}`, `GET/PUT /api/branches/{branchId}/settings` |
| `ProductController` & `CategoryController` | `POST /api/products`, `POST /api/products/bulk`, `GET /api/products/store/{storeId}`, `GET /api/products/store/{storeId}/search`, `PATCH/DELETE /api/products/{id}`, `POST/GET/PUT/DELETE /api/categories/**` |
| `InventoryController` | `POST /api/inventories`, `PUT /api/inventories/{id}`, `GET /api/inventories/branch/{branchId}`, `GET /api/inventories/product/{productId}` |
| `EmployeeController` | `POST/GET /api/employees/store/{storeId}`, `POST/GET /api/employees/branch/{branchId}`, `PUT/DELETE /api/employees/{employeeId}`, `PUT .../toggle-access`, `PUT .../reset-password`, `GET .../performance` |

### 3.4 Checkout, Held Orders, Refunds, Shifts, Customers & Payments
| Controller | Key Endpoints |
|---|---|
| `OrderController` | `POST /api/orders`, `POST /api/orders/bulk-sync`, `GET /api/orders/{id}`, `GET /api/orders/branch/{branchId}`, `GET /api/orders/today/branch/{branchId}`, `GET /api/orders/store/{storeAdminId}/paginated`, `DELETE /api/orders/{id}` |
| `HeldOrderController` | `POST /api/cashier/held-orders`, `GET /api/cashier/held-orders`, `DELETE /api/cashier/held-orders/{id}` |
| `RefundController` | `POST /api/refunds`, `GET /api/refunds`, `GET /api/refunds/branch/{branchId}`, `GET /api/refunds/cashier/{cashierId}`, `GET /api/refunds/shift/{shiftReportId}` |
| `ShiftReportController` | `POST /api/shift-reports/start`, `PATCH /api/shift-reports/end`, `GET /api/shift-reports/current`, `GET /api/shift-reports/branch/{branchId}` |
| `CustomerController` | `GET /api/customers/overview`, `POST/GET/PUT/DELETE /api/customers/**`, `POST /api/customers/{id}/points`, `POST /api/customers/{id}/credit` |
| `PaymentController` & `SubscriptionController` | `POST /api/payments/initiate`, `POST /api/payments/verify`, `GET /api/payments`, `POST /api/subscriptions/subscribe`, `POST /api/subscriptions/upgrade` |
| `StoreAnalyticsController` & `BranchAnalyticsController` | `/api/store/analytics/{storeAdminId}/overview`, `sales-trends`, `alerts`, `alerts/dismiss`; `/api/branch-analytics/today-overview`, `daily-sales`, `top-products`, `top-cashiers` |

### 3.5 WebSocket / STOMP Endpoints (`WebSocketConfig.java`)
- **Handshake Endpoints:** `/ws` (SockJS) and `/ws/websocket` (raw WebSocket).
- **Client Inbound Auth:** `StompCommand.CONNECT` validates `Authorization: Bearer <jwt>` native header.
- **Topic Authorization:** `StompCommand.SUBSCRIBE` verifies `/topic/admin-notifications/{userId}` matches the authenticated user's `id`.

---

## 4. Security Audit & Production Hardening Next Steps

### ✅ Implemented Protections
- Stateless JWT with `BCrypt` hashing, password-change invalidation, account disablement check, and store-configurable inactivity expiration.
- Defense-in-depth custom filters (`MaintenanceModeFilter`, `SubscriptionGuardFilter`, `LastActivityFilter`) + explicit `CustomAuthenticationEntryPoint` (`401`) and `CustomAccessDeniedHandler` (`403`).
- Explicit cross-tenant IDOR checks in `StoreAnalyticsController`, `BranchAnalyticsController`, `UserController`, and `WebSocketConfig` STOMP subscriptions.
- Strict CSP, HSTS, `X-Frame-Options: DENY`, and Razorpay HMAC-SHA256 signature verification.

### ⚠️ Current Gaps / Hardening Recommendations
1. **Unauthenticated Email Diagnostic Route:** `GET /auth/diagnostic-email` falls under `/auth/**` (`permitAll()`). Restrict it to `ROLE_ADMIN` or disable it outside dev profiles.
2. **Missing Store Ownership Check on `GET /api/categories/store/{storeId}`:** `CategoryController.getCategoriesByStoreId` has no `@PreAuthorize` or tenant ownership check beyond `/api/**` authentication.
3. **Client-Supplied Tax in `OrderServiceImpl`:** `createOrder` accepts `dto.getTax()` from the client instead of computing GST server-side from authoritative store/product tax rules.
4. **OpenAPI / Swagger UI Not Yet Wired:** `pom.xml` does not include `springdoc-openapi-starter-webmvc-ui`; adding it will auto-generate live `/swagger-ui.html` and `/v3/api-docs` specs directly from the 28 controllers.
5. **CSP `'unsafe-inline'` / `'unsafe-eval'` & In-Memory Bucket4j:** Tighten CSP directives if Vite build does not require `unsafe-eval`, and back Bucket4j with Redis for multi-instance deployments.
