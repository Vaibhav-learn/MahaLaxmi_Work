# Feature Specification: Plasto Distribution Agency Management System

**Feature Branch**: `main`
**Created**: 2026-12-16
**Status**: MVP specification
**Input**: Agency operations, worker attendance, live location, stores, stock, orders, invoices, and dashboard requirements

## Scope Baseline

- **Discovery method**: Existing specification review, repository structure review, and current backend model inspection
- **Total MVP domains discovered**: 10
- **Items in scope**: 10
- **Goal**: Deliver a working, deployed MVP for agency operations
- **MVP priority**: Security, accurate stock and order handling, field-worker workflows, and an admin operations view

The MVP is an internal distribution-management application for an agency selling plastic products to retail stores. It centralizes staff, areas, stores, products, stock, attendance, location, orders, invoices, and operational summaries.

## User Scenarios and Testing

### User Story 1 - Admin Operates the Agency (Priority: P1)

An administrator signs in and manages workers, areas, stores, products, stock movements, and orders. The administrator can approve pending stores, review stock availability, control order status, and download an order invoice.

**Why this priority**: Agency operations cannot function until the administrator can control master data and order flow.

**Independent Test**: An administrator can create or manage records, approve a store, receive an order, approve it, dispatch it, and download the resulting invoice.

**Acceptance Scenarios**:

1. **Given** valid administrator credentials, **When** the administrator signs in, **Then** the dashboard and administration operations are available.
2. **Given** a worker-created pending store, **When** the administrator approves it, **Then** the store becomes selectable for future orders.
3. **Given** an order and sufficient stock, **When** the administrator dispatches it, **Then** the order is marked dispatched and stock is deducted atomically.
4. **Given** a delivered or dispatched order, **When** the administrator requests a return, **Then** stock is returned and the order has an auditable return result.

---

### User Story 2 - Worker Attends and Shares Location (Priority: P1)

A sales worker signs in from a phone browser, checks in with GPS, shares position while on duty, checks out, and sees the current attendance status.

**Why this priority**: Attendance and field location are core agency monitoring requirements.

**Independent Test**: A checked-in worker can submit one check-in, periodic location updates, and one check-out for the same day.

**Acceptance Scenarios**:

1. **Given** a worker has not checked in today, **When** the worker submits valid GPS coordinates, **Then** attendance is recorded for that worker and date.
2. **Given** a worker has already checked in today, **When** another check-in is submitted, **Then** the request is rejected.
3. **Given** an active check-in without a check-out, **When** the worker submits a location update, **Then** the latest location is stored and made available to administrators.
4. **Given** an active check-in, **When** the worker checks out, **Then** the check-out time and coordinates are recorded and further location updates are rejected.

---

### User Story 3 - Administrator Monitors Workers and Routes (Priority: P1)

An administrator views current worker presence and latest locations on a live map, identifies stale locations, and selects a worker and date to view that day's route.

**Why this priority**: Live worker visibility allows the agency to manage field activity and attendance.

**Independent Test**: With two or more location points for a worker, an administrator can see the latest marker and the dated route history.

**Acceptance Scenarios**:

1. **Given** an active worker is checked in and has sent a location, **When** an administrator opens the live map, **Then** the worker appears with name and last-seen time.
2. **Given** a worker's last location is ten or more minutes old, **When** the map is viewed, **Then** the worker is visually marked as stale.
3. **Given** location points recorded for a worker on one date, **When** the administrator selects that worker and date, **Then** the route is shown chronologically.

---

### User Story 4 - Worker Adds Stores and Places Orders (Priority: P1)

A field worker views approved stores in the assigned area, adds a potential new store, chooses products, reviews a server-calculated total, and submits an order.

**Why this priority**: Store capture and order placement are the primary field-sales workflows.

**Independent Test**: A worker can add a pending store and place an order for an approved store in the assigned area.

**Acceptance Scenarios**:

1. **Given** an approved store in the worker's area, **When** the worker places an order, **Then** the order is created for that worker and store.
2. **Given** a new retail-store form, **When** a worker submits it, **Then** the store is created with pending approval status.
3. **Given** product quantities and prices, **When** the worker submits the order, **Then** totals are calculated by the server and unit prices are frozen in the order.
4. **Given** an inactive or unavailable product, **When** the worker selects it, **Then** the product cannot be added to a new order.

---

### User Story 5 - Administrator and Office Staff Manage Operational Records (Priority: P2)

An office worker assists with administration according to assigned permissions. The administrator retains the authority to manage sensitive records, approve orders, change order status, and control stock movements.

**Why this priority**: Office support reduces the administrator's operational workload without weakening control over financial and stock-sensitive actions.

**Independent Test**: An office worker can access allowed store or operations records, while restricted stock and status operations remain denied.

**Acceptance Scenarios**:

1. **Given** an active office worker, **When** the worker opens allowed operational screens, **Then** assigned or office-visible records are returned.
2. **Given** an office worker, **When** the worker attempts to change stock or move an order status, **Then** the request is denied unless explicitly granted as an allowed workflow.
3. **Given** an inactive account, **When** it attempts any protected operation, **Then** access is denied.

---

### User Story 6 - Users Receive a Clear Operational Dashboard (Priority: P2)

Administrators view a consolidated summary of today's sales, order count, order status, worker presence, low stock, and the best-performing worker for the month.

**Why this priority**: A concise dashboard helps the agency identify operational exceptions and sales performance quickly.

**Independent Test**: The dashboard can be viewed without employee, location, stock, or order detail screens and contains values derived from current records.

**Acceptance Scenarios**:

1. **Given** orders and attendance for today, **When** the administrator opens the dashboard, **Then** current sales, count, status totals, and presence totals are shown.
2. **Given** products at or below their low-stock threshold, **When** the dashboard loads, **Then** low-stock records are identified.
3. **Given** monthly orders, **When** the dashboard calculates the top worker, **Then** the result is based on a consistent agency-defined sales measure.

---

### Edge Cases

- Insufficient stock must prevent approval and identify the short product and quantities.
- Invalid order-status transitions must be rejected without changing the order or stock.
- Concurrent dispatch requests must not create duplicate stock deductions.
- A worker must not view another worker's orders or sensitive product purchase prices.
- Cancelling a dispatched or delivered order must follow the return workflow rather than silently reversing stock.
- Location submissions outside valid coordinate ranges must be rejected.
- Deactivated accounts must be denied access even if an existing token is presented.
- Duplicate check-in attempts must not create duplicate attendance records.
- Offline PWA operation is not supported in the MVP.

## Requirements

### Functional Requirements

- **REQ-001**: The system MUST allow users to sign in with a phone/login identifier and password.
- **REQ-002**: The system MUST support the `admin`, `office_worker`, and `outside_worker` roles, while departments are restricted to `operation`, `hr`, and `finance`.
- **REQ-003**: The system MUST reject every protected request made by a deactivated account.
- **REQ-004**: The system MUST enforce authorization on the server for every protected operation.
- **REQ-005**: Administrators MUST be able to create, edit, activate, and deactivate worker records.
- **REQ-006**: Administrators MUST be able to create and manage areas and assign workers to areas.
- **REQ-007**: Administrators MUST be able to approve pending stores and edit store details.
- **REQ-008**: An outside worker MUST be able to add a store only as pending and view approved stores in the assigned area.
- **REQ-009**: Administrators and office staff MUST be able to manage stores within the permissions granted to their role.
- **REQ-010**: Administrators MUST be able to create and edit products.
- **REQ-011**: Outside workers MUST receive product records without purchase prices.
- **REQ-012**: The system MUST record stock only through stock movements and must never edit a stock quantity directly.
- **REQ-013**: Administrators MUST be able to record purchase-in and adjustment movements.
- **REQ-014**: Current stock MUST equal the sum of all stock movements for the product.
- **REQ-015**: The system MUST prevent stock from falling below zero.
- **REQ-016**: The system MUST identify products whose current stock is at or below the configured low-stock threshold.
- **REQ-017**: Workers MUST be able to create orders only for approved stores.
- **REQ-018**: The system MUST calculate order and line totals from product prices on the server.
- **REQ-019**: The system MUST copy the selling price into each order item and preserve it if a product price later changes.
- **REQ-020**: The system MUST restrict an outside worker to viewing and canceling only orders the worker owns.
- **REQ-021**: Administrators MUST control valid order-status transitions.
- **REQ-022**: The allowed status flow MUST be `placed -> approved -> packed -> dispatched -> delivered`.
- **REQ-023**: The system MUST allow cancellation only from `placed` or `approved` status.
- **REQ-024**: Approving an order MUST fail if available stock is insufficient for one or more items.
- **REQ-025**: Dispatching an order MUST create the matching negative stock movements in the same transaction as the status change.
- **REQ-026**: The system MUST allow an administrator to record returns for delivered or dispatched orders.
- **REQ-027**: Returning stock MUST create positive return movements and must not make inventory negative or duplicate an existing return.
- **REQ-028**: An outside worker MUST be able to check in once per calendar day.
- **REQ-029**: Check-out MUST require an existing open attendance record for the worker and date.
- **REQ-030**: The system MUST accept location updates only while the worker is checked in and has not checked out.
- **REQ-031**: The system MUST store location history with worker, coordinates, accuracy, and UTC timestamp.
- **REQ-032**: Administrators MUST be able to view latest locations and route history for a worker and date.
- **REQ-033**: The system MUST mark a worker stale when the latest location update is ten or more minutes old.
- **REQ-034**: The system MUST provide live location updates to connected administrators.
- **REQ-035**: The system MUST generate one on-demand PDF invoice containing agency, order, store, item, total, and worker details.
- **REQ-036**: The system MUST not calculate tax or payment balances in the MVP.
- **REQ-037**: The system MUST provide summary counts and totals for today's activity, monthly sales, worker presence, low stock, and order status.
- **REQ-038**: The system MUST use pagination for list endpoints.
- **REQ-039**: The system MUST use UTC timestamps and display business times in IST on the frontend.
- **REQ-040**: The system MUST validate input, coordinates, quantities, and identifiers at API boundaries.
- **REQ-041**: The system MUST use decimal money values and must not return password hashes.

### Non-Functional Requirements

- **NFR-001**: All secrets MUST be supplied through environment variables, and no real secret may be committed.
- **NFR-002**: CORS MUST be restricted to the configured frontend origin.
- **NFR-003**: Operations affecting more than one table MUST run in one database transaction.
- **NFR-004**: The worker interface MUST remain usable on modern mobile browsers with large primary actions.
- **NFR-005**: The administrator interface MUST support desktop use and responsive review on smaller screens.
- **NFR-006**: Logged-in sessions SHOULD expire within twelve hours unless explicitly re-authenticated.
- **NFR-007**: Committed application code MUST not use print statements for diagnostics.
- **NFR-008**: Location, attendance, and order activity MUST be recorded with UTC timestamps.
- **NFR-009**: Database changes MUST use migrations.
- **NFR-010**: Core business rules MUST be isolated in service or domain logic rather than embedded only in route handlers.

### Key Entities

- **User**: Staff account with name, login identifier, phone, role, optional department, optional assigned area, active status, and password state.
- **Area**: Geographic service area used for worker assignment and store visibility.
- **Store**: Retail customer with owner, contact, address, area, coordinates, approval status, and creator.
- **Product**: Sellable item with company, category, SKU, unit, purchase price, selling price, low-stock threshold, and active status.
- **Stock Movement**: Immutable quantity change for purchase, sale, return, or adjustment, optionally linked to an order.
- **Order**: Customer order with store, worker, status, server-calculated total, note, and unique order number.
- **Order Item**: Product quantity and frozen unit price belonging to an order.
- **Attendance**: One daily check-in/check-out record for a worker, including GPS coordinates.
- **Location**: A timestamped worker position accepted while the worker is actively checked in.

## Success Criteria

### Measurable Outcomes

- **SC-001**: A tester can complete the primary administrator order flow from store approval through invoice download in under five minutes.
- **SC-002**: A tester can complete worker check-in, store selection, order placement, and check-out in under three minutes for a single order.
- **SC-003**: 95 percent of valid stock, attendance, and order test cases pass without manual database correction.
- **SC-004**: Insufficient stock prevents 100 percent of invalid order approvals.
- **SC-005**: A dispatched order creates exactly one negative movement per order item.
- **SC-006**: An inactive account cannot access any protected endpoint, including endpoints called with a previously issued token.
- **SC-007**: An outside worker receives no purchase-price data and cannot retrieve another worker's order data.
- **SC-008**: Route history correctly includes all accepted location points for the selected worker and date.
- **SC-009**: The generated invoice contains the order number, date, store, items, totals, and worker name.
- **SC-010**: The MVP dashboard becomes available and shows accurate current data after the seed dataset is loaded.

## API Contract

- Base path: `/api/v1`
- Request and response bodies use JSON unless explicitly returning a PDF or WebSocket message.
- Standard error shape: `{ "detail": "message" }`
- Authentication: JWT access token and bcrypt password hashing
- List endpoints support `?page=&page_size=`

### Authentication

- `POST /auth/login`
- `GET /auth/me`

### Staff and Areas

- `GET /workers`, `POST /workers`, `GET /workers/{id}`, `PATCH /workers/{id}`
- `PATCH /workers/{id}/deactivate`
- `GET /areas`, `POST /areas`

### Stores

- `GET /stores`
- `POST /stores`
- `PATCH /stores/{id}`
- `PATCH /stores/{id}/approve`

### Products and Stock

- `GET /products`, `POST /products`, `PATCH /products/{id}`
- `POST /stock/movements`, `GET /stock/movements`
- `GET /stock/low`

### Orders

- `POST /orders`
- `GET /orders`
- `GET /orders/{id}`
- `PATCH /orders/{id}/status`
- `POST /orders/{id}/cancel`
- `POST /orders/{id}/return`
- `GET /orders/{id}/invoice`

### Attendance and Location

- `POST /attendance/check-in`
- `POST /attendance/check-out`
- `GET /attendance`
- `GET /attendance/today`
- `POST /locations`
- `GET /locations/latest`
- `GET /locations/history`
- `WS /ws/locations`

### Dashboard

- `GET /dashboard/summary`

## MVP Data Rules

| Domain | Main rules |
|---|---|
| Users | UUID or integer IDs may be used if consistency is maintained; unique phone/login, bcrypt hash, UTC timestamps |
| Areas | Unique names |
| Stores | Approved or pending; only approved stores are available for ordinary order placement |
| Products | Unique SKU; decimal purchase/selling prices; active status; low-stock threshold |
| Stock | Derived from movements; no direct quantity field |
| Orders | Unique order number; server-calculated total; status flow enforced |
| Order items | Positive quantity; selling price frozen when the order is placed |
| Attendance | One record per worker and date |
| Locations | Latitude/longitude, optional accuracy, UTC recording time |

## Frontend Experience

### Administrator

1. Login
2. Dashboard
3. Live map
4. Attendance
5. Workers
6. Stores
7. Products and stock
8. Orders and invoice download

### Outside Worker

1. Login
2. Today's attendance and location status
3. Assigned-area stores
4. Add pending store
5. Create order
6. Own orders and invoice access

The worker interface will be mobile-first and use prominent check-in/check-out controls. Location sharing starts after check-in and stops after check-out. A PWA cannot guarantee tracking while the screen is off or the app is suspended.

## Technical Constraints

- Backend: Python 3.11+, FastAPI
- Database: PostgreSQL
- ORM and migrations: SQLAlchemy 2.x, Alembic
- Authentication: JWT access tokens and bcrypt
- Real-time: FastAPI WebSockets
- Frontend: React, Vite, Tailwind CSS, and shadcn/ui
- Map: Leaflet and OpenStreetMap
- Charts: Recharts
- PDF: WeasyPrint or ReportLab
- Optional check-in photos: Cloudinary
- Deployment: Docker; backend and database on Render or Railway; frontend on Vercel

These choices are fixed for the MVP unless the specification is explicitly revised.

## Seed Data

- One admin account
- Multiple office and outside-worker accounts
- Four areas
- Fifteen stores distributed across areas
- Thirty products across four companies and five categories
- Initial purchase-in stock for products
- Twenty-five orders in mixed statuses
- Seven days of attendance for workers
- Route points for at least three workers

## Testing Requirements

The automated test suite MUST verify at least:

1. Stock is calculated correctly from movements.
2. Approval rejects insufficient stock and identifies short products.
3. Dispatch creates matching movements atomically.
4. Invalid status transitions are rejected.
5. Server-calculated totals and frozen unit prices are correct.
6. Workers cannot access other workers' orders or purchase prices.
7. Double check-in is rejected and location updates require an open attendance record.
8. Deactivated users cannot access protected endpoints.

## Build Slices

Each slice will include the relevant model, migration, API behavior, tests, and UI where applicable:

1. Project setup, database connection, migrations, Docker Compose
2. Authentication, users, roles, departments, and areas
3. Stores
4. Products and stock movements
5. Orders and status flow
6. Attendance
7. Locations and WebSocket
8. Dashboard and invoice PDF
9. Frontend authentication and administration screens
10. Worker PWA, seed data, documentation, and deployment

## Assumptions

- "Outside worker" is the field-sales role represented by `outside_worker` in the current backend model; it may be referred to as "worker" in business language.
- Office-worker access is operational-support access and does not include stock or order-status authority by default.
- Standard PWA location sharing is best-effort; reliable background or screen-off tracking is not included.
- Agency display identity and invoice header details are stored or configured during implementation.
- The MVP is intended for one agency and one geographic operating model.

## Out of Scope

GST, taxes, payments, dues aging, credit limits, sales targets, incentives, payroll, leave, suppliers, purchase orders, multiple warehouses or godowns, native mobile applications, offline synchronization, notifications, activity logs, and roles or departments beyond the MVP model.
