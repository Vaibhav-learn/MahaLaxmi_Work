# MahaLaxmi_Work
# Plasto Distribution Agency Management System

A full-stack agency operations MVP for managing:

- Staff roles and departments
- Workers and assigned areas
- Retail stores and approval workflow
- Plastic products and stock movements
- Orders, status transitions, cancellations, and returns
- Worker attendance and GPS location
- Live worker location and route history
- PDF invoices
- Administrative dashboard summaries

The complete behavioral specification is maintained in [SPEC.md](SPEC.md).

For visual reference, see:

- [System diagrams](docs/DIAGRAMS.md)
- [Architecture diagrams](.github/modernize/assessment/engines/facts/architecture-diagram.md)
- [System use cases image](docs/images/01-system-use-cases.png)
- [Class diagram image](docs/images/02-class-diagram.png)
- [Database ER diagram image](docs/images/03-database-er-diagram.png)
- [Authentication flow image](docs/images/04-authentication-flow.png)
- [Store approval image](docs/images/05-store-approval.png)
- [Order lifecycle image](docs/images/06-order-lifecycle.png)
- [Dispatch and stock flow image](docs/images/07-dispatch-stock-flow.png)
- [Attendance and location flow image](docs/images/08-attendance-location-flow.png)
- [Application architecture image](docs/images/09-application-architecture.png)
- [Deployment architecture image](docs/images/10-deployment-architecture.png)

## Project Status

The repository currently contains an initial FastAPI backend foundation:

- SQLAlchemy models for users, areas, stores, products, and stock movements
- Pydantic schemas and API route modules
- JWT and password-security helpers
- Database configuration and migration setup
- Authentication, worker, area, store, product, and inventory endpoints

The frontend application and several later MVP areas, including orders, attendance, locations, dashboard, and seed data, are not implemented yet.

## Architecture

| Area | Planned Technology |
|---|---|
| Backend API | Python 3.11+, FastAPI, Pydantic |
| Database | PostgreSQL |
| ORM and migrations | SQLAlchemy 2.x, Alembic |
| Authentication | JWT access tokens and bcrypt |
| Real-time location | FastAPI WebSockets |
| Frontend | React, Vite, Tailwind CSS, shadcn/ui |
| Maps | Leaflet and OpenStreetMap |
| Charts | Recharts |
| Invoices | WeasyPrint or ReportLab |
| Deployment | Docker, Render or Railway, Vercel |

## MVP Roles

| Role | Purpose |
|---|---|
| `admin` | Full agency administration and operational control |
| `office_worker` | Internal office and operations support |
| `outside_worker` | Field sales worker using a phone browser |

Departments are limited to:

- `operation`
- `hr`
- `finance`

The field-sales role is currently named `outside_worker` in the backend model and `worker` in plain project language.

## Core Business Rules

- Only the backend decides whether a user may perform an operation.
- Deactivated users cannot access protected endpoints.
- Workers cannot view other workers' orders or product purchase prices.
- Stock is the sum of immutable stock movements.
- Stock cannot go below zero.
- Server code calculates order totals and freezes unit prices.
- Orders follow `placed -> approved -> packed -> dispatched -> delivered`.
- Only administrators move order status forward.
- Dispatch creates stock deductions atomically.
- Cancelled or returned dispatched items restore stock through recorded return movements.
- Attendance allows one open record per worker per day.
- Location updates require an active, non-completed attendance record.
- Timestamps are stored in UTC and displayed in IST.

## Repository Structure

```text
.
|-- backend/
|   |-- app/
|   |   |-- api/
|   |   |   |-- routes/
|   |   |   `-- deps.py
|   |   |-- core/
|   |   |-- models/
|   |   |-- schemas/
|   |   `-- services/
|   |-- alembic/
|   `-- tests/
|-- .github/
|   `-- workflows/
|-- requirements-dev.txt
|-- requirements.txt
|-- README.md
`-- SPEC.md
```

## Backend Setup

### Prerequisites

- Python 3.11 or newer
- PostgreSQL
- PowerShell or another terminal

### Create a Virtual Environment

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements-dev.txt
```

### Configure the Environment

Create the backend environment file from the committed example and replace placeholder values:

```powershell
Copy-Item backend\.env.example backend\.env
```

Do not commit real credentials or `backend/.env`.

### Run Database Migrations

```powershell
cd backend
alembic upgrade head
```

### Start the API

```powershell
cd backend
uvicorn app.main:app --reload
```

The API is available under `/api/v1`. FastAPI documentation is available at the `/docs` route when the application is running.

## API Areas

The current backend route groups include:

- Authentication
- Workers
- Areas
- Stores
- Products
- Inventory and stock movements

Planned route groups include:

- Orders
- Attendance
- Location history and live WebSockets
- Dashboard summaries
- PDF invoices

## Testing

Backend tests are planned with pytest. Install development dependencies and run tests from the repository root:

```powershell
pytest
```

Required coverage includes stock calculations, insufficient stock, atomic dispatch, status transitions, server-calculated totals, role restrictions, attendance, location permissions, and deactivated-account access.

## GitHub Pages

The workflow at `.github/workflows/deploy-frontend.yml` is configured to build `frontend/` and deploy it to GitHub Pages on `main` or manual trigger.

The frontend directory has not been added yet. Add and configure the frontend before relying on this deployment workflow.

## Location-Sharing Limitation

The worker PWA is planned to send locations while checked in. A PWA cannot reliably provide continuous tracking with the screen off or app suspended. A native mobile application is required for reliable background tracking and is outside the MVP.

## Development Workflow

Build each vertical slice in this order:

1. Project setup, PostgreSQL, Docker, and migrations
2. Authentication and staff/area management
3. Stores
4. Products and stock movements
5. Orders and status transitions
6. Attendance
7. Live and historical locations
8. Dashboard and invoices
9. Administrator frontend
10. Worker PWA, seed data, documentation, and deployment

Keep business rules in service/domain code rather than only in route handlers. Create an Alembic migration for every schema change.

## Security

- Store passwords only as bcrypt hashes.
- Keep JWT secrets and database credentials in environment variables.
- Restrict CORS to the frontend origin.
- Validate all coordinates, quantities, identifiers, and request bodies.
- Never return password hashes.
- Use database transactions for multi-record changes.
