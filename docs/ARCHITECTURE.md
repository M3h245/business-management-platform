# System Architecture

**Project:** Business Management Platform  
**Document Version:** 1.0  
**Status:** Initial Design

---

## 1. Purpose

This document defines the technical architecture of the Business Management Platform.

It describes:

- Application architecture.
- Technology stack.
- Frontend and backend responsibilities.
- Module boundaries.
- Communication between components.
- Data access strategy.
- Authentication and authorization.
- Error handling.
- Deployment architecture.

The architecture aims to provide a maintainable, secure, testable, and extensible foundation for the MVP.

## 2. Architectural Approach

The application follows a **Modular Monolith** architecture.

The frontend and backend are maintained as separate applications within a single Git repository.

The backend is deployed as one application, internally organized into independent business modules.

### Architectural Principles

1. Separation of concerns.
2. Clear module boundaries.
3. Explicit dependencies.
4. Centralized error handling.
5. Backend-enforced business rules.
6. Independent testability of business logic.
7. Transactional consistency for critical operations.
8. Avoidance of unnecessary architectural complexity.

### Why Modular Monolith?

A Modular Monolith provides:

- Simpler deployment than microservices.
- Lower operational complexity.
- Easier debugging.
- Centralized transaction management.
- Clear separation between business domains.
- The possibility of extracting services in the future if genuinely required.

Microservices, Kubernetes, and distributed messaging are outside the current project scope.

## 3. Technology Stack

### 3.1 Frontend

| Technology            | Responsibility              |
| --------------------- | --------------------------- |
| Next.js               | React application framework |
| React                 | UI components               |
| TypeScript            | Static typing               |
| Tailwind CSS          | Styling                     |
| Zod                   | Client-side validation      |
| React Testing Library | Component testing           |
| Playwright            | End-to-end testing          |

### 3.2 Backend

| Technology                    | Responsibility               |
| ----------------------------- | ---------------------------- |
| Node.js                       | JavaScript runtime           |
| Express                       | HTTP server and routing      |
| TypeScript                    | Static typing                |
| Prisma                        | ORM and database access      |
| PostgreSQL                    | Relational database          |
| Zod                           | Request validation           |
| JWT / secure session strategy | Authentication               |
| OpenAPI / Swagger             | API documentation            |
| Vitest                        | Unit and integration testing |
| Supertest                     | HTTP API testing             |

### 3.3 Development and Infrastructure

| Technology     | Responsibility                |
| -------------- | ----------------------------- |
| Git            | Version control               |
| GitHub         | Repository and collaboration  |
| Docker         | Application containerization  |
| Docker Compose | Local development environment |
| GitHub Actions | Continuous integration        |
| Figma          | UI/UX design                  |

The exact dependency versions must be selected and documented during implementation.

## 4. High-Level System Architecture

The system consists of the following components:

1. Next.js frontend.
2. Express backend API.
3. PostgreSQL database.
4. Prisma data access layer.
5. Authentication and authorization middleware.

### System Context Diagram

```mermaid
flowchart TD
    U[User / Browser]
    F[Next.js Frontend]
    A[Express REST API]
    M[Backend Business Modules]
    P[Prisma ORM]
    D[(PostgreSQL Database)]

    U --> F
    F -->|HTTPS / JSON| A
    A --> M
    M --> P
    P --> D
```

The frontend communicates with the backend through REST APIs using JSON.

The backend owns business logic, security enforcement, and database access.

The frontend must never access PostgreSQL directly.

## 5. Repository Structure

The project uses a monorepo-style repository with separately managed frontend and backend applications.

Proposed structure:

```text
business-management-platform/
│
├── apps/
│   │
│   ├── web/
│   │   ├── public/
│   │   ├── src/
│   │   │   ├── app/
│   │   │   ├── components/
│   │   │   ├── features/
│   │   │   ├── hooks/
│   │   │   ├── lib/
│   │   │   ├── services/
│   │   │   └── types/
│   │   ├── tests/
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   └── api/
│       ├── src/
│       │   ├── config/
│       │   ├── modules/
│       │   │   ├── auth/
│       │   │   ├── users/
│       │   │   ├── customers/
│       │   │   ├── categories/
│       │   │   ├── products/
│       │   │   ├── inventory/
│       │   │   ├── orders/
│       │   │   ├── dashboard/
│       │   │   └── reports/
│       │   ├── middleware/
│       │   ├── shared/
│       │   ├── app.ts
│       │   └── server.ts
│       ├── prisma/
│       │   ├── schema.prisma
│       │   └── migrations/
│       ├── tests/
│       ├── package.json
│       └── tsconfig.json
│
├── docs/
│   ├── PROJECT_MASTER_PLAN.md
│   ├── PRD.md
│   ├── USER_FLOWS.md
│   ├── DATABASE.md
│   └── ARCHITECTURE.md
│
├── docker/
├── .github/
│   └── workflows/
├── .gitignore
├── docker-compose.yml
├── package.json
└── README.md
```

This is the target structure, not a requirement to create every directory immediately.

Directories and files should be introduced when their responsibilities are implemented.

## 6. Backend Architecture

The backend follows a layered architecture within each business module.

### 6.1 Layer Responsibilities

**Routes**

- Define HTTP endpoints.
- Connect endpoints to controllers.
- Apply appropriate authentication and authorization middleware.

**Controllers**

- Handle HTTP requests and responses.
- Extract validated request data.
- Call the appropriate service.
- Return consistent responses.
- Avoid implementing business logic.

**Services**

- Implement business rules.
- Coordinate operations across repositories or modules.
- Manage business transactions.
- Enforce domain-level constraints.

**Repositories / Data Access**

- Encapsulate database queries.
- Communicate with Prisma.
- Keep database access separate from business logic where useful.

**Validators**

- Define request schemas using Zod.
- Validate parameters, query strings, and request bodies.

**Types**

- Define module-specific TypeScript types.
- Avoid unnecessary duplication of generated Prisma types.

### 6.2 Example Backend Module

```text
modules/
└── customers/
    ├── customer.routes.ts
    ├── customer.controller.ts
    ├── customer.service.ts
    ├── customer.repository.ts
    ├── customer.schema.ts
    └── customer.types.ts
```

Each module owns its business functionality.

Modules should communicate through clearly defined service interfaces rather than accessing another module's internal implementation directly.

Not every module needs a separate repository layer if that layer provides no meaningful value.

## 7. Frontend Architecture

The frontend uses Next.js with the App Router.

The application is organized around business features.

### 7.1 Frontend Responsibilities

- Render the user interface.
- Handle navigation.
- Manage local UI state.
- Collect and validate user input.
- Communicate with the backend API.
- Display loading, success, empty, and error states.
- Enforce role-aware presentation.

The frontend is not responsible for enforcing security or authoritative business rules.

### 7.2 Frontend Directory Responsibilities

**app/**

Contains routes, layouts, and application-level pages.

**components/**

Contains reusable UI components.

**features/**

Contains business-specific frontend functionality.

**hooks/**

Contains reusable React hooks.

**lib/**

Contains shared utilities and configuration.

**services/**

Contains API communication functions.

**types/**

Contains shared frontend TypeScript types.

### 7.3 Server and Client Components

Use Next.js Server Components by default where appropriate.

Use Client Components when browser interaction or client-side state is required.

Examples:

- Static dashboard page structure: Server Component.
- Interactive filters: Client Component.
- Form input and validation interactions: Client Component.
- Interactive data tables: Client Component.

Avoid converting entire pages into Client Components unnecessarily.

## 8. Backend Module Boundaries

The backend contains the following initial modules.

| Module     | Responsibility                         |
| ---------- | -------------------------------------- |
| Auth       | Login, logout, authentication          |
| Users      | User accounts and role management      |
| Customers  | Customer management                    |
| Categories | Product category management            |
| Products   | Product information                    |
| Inventory  | Stock adjustments and movement history |
| Orders     | Order creation and processing          |
| Dashboard  | Business summary data                  |
| Reports    | Reporting and analytics                |

### Module Dependency Rules

- Auth provides authentication functionality.
- Users owns user account and role management.
- Products owns product information.
- Inventory owns stock adjustment and movement logic.
- Orders coordinates order creation and cancellation with Inventory.
- Dashboard aggregates data from relevant modules.
- Reports retrieves and aggregates business information.

Avoid circular dependencies between modules.

The Orders module must not directly modify inventory records outside the Inventory module's business operations.

## 9. API Communication

The backend exposes a versioned REST API.

Base path:

```text
/api/v1
```

Example endpoints:

```text
POST   /api/v1/auth/login
POST   /api/v1/auth/logout

GET    /api/v1/users
POST   /api/v1/users

GET    /api/v1/customers
POST   /api/v1/customers
GET    /api/v1/customers/:id
PATCH  /api/v1/customers/:id

GET    /api/v1/products
POST   /api/v1/products
GET    /api/v1/products/:id
PATCH  /api/v1/products/:id

GET    /api/v1/categories
POST   /api/v1/categories

GET    /api/v1/inventory
POST   /api/v1/inventory/adjustments

GET    /api/v1/orders
POST   /api/v1/orders
GET    /api/v1/orders/:id
PATCH  /api/v1/orders/:id/status

GET    /api/v1/dashboard/summary
GET    /api/v1/reports/sales
```

The complete endpoint contract will be defined separately in API.md.

### API Standards

- Use appropriate HTTP methods.
- Return appropriate HTTP status codes.
- Validate incoming request data.
- Use consistent response structures.
- Support pagination and filtering.
- Document endpoints using OpenAPI.
- Avoid exposing internal database errors.

## 10. Authentication and Authorization

Authentication and authorization are backend responsibilities.

### 10.1 Authentication

The application must verify user identity before granting access to protected resources.

The final implementation must select one secure authentication strategy:

- Secure server-managed sessions using HttpOnly cookies.
- JWT-based authentication using appropriately protected tokens.

The decision must account for the separate frontend/backend deployment model.

Authentication credentials must not be stored in browser localStorage by default.

### 10.2 Authorization

The application uses Role-Based Access Control (RBAC).

Initial roles:

- ADMIN
- MANAGER
- EMPLOYEE

The backend must verify permissions on every protected operation.

Frontend navigation and component visibility may reflect permissions but must never replace backend authorization.

Detailed permissions will be defined in the security design.

## 11. Error Handling

The backend must implement centralized error handling.

Expected error categories include:

- Validation errors.
- Authentication errors.
- Authorization errors.
- Resource not found.
- Business rule violations.
- Database errors.
- Unexpected internal errors.

The API should return consistent error responses.

Example:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The submitted data is invalid."
  }
}
```

Production responses must not expose stack traces, database credentials, or internal implementation details.

The frontend should translate API errors into useful messages for users.

## 12. Data Access and Transaction Management

Prisma provides database access.

The backend must use database transactions for critical operations, including:

- Order creation.
- Inventory updates.
- Order cancellation.
- Related business operations requiring atomic changes.

Transaction boundaries must be defined in the relevant service layer.

Database constraints must provide an additional layer of protection for important integrity rules.

## 13. Testing Architecture

Testing must cover each major application layer.

### Backend

- Unit tests for business services.
- Integration tests for API endpoints.
- Database integration tests for critical operations.
- Authorization tests for protected endpoints.
- Transaction and inventory consistency tests.

Tools:

- Vitest
- Supertest

### Frontend

- Component tests.
- Form validation tests.
- UI interaction tests.
- API error-state tests.

Tools:

- Vitest
- React Testing Library

### End-to-End

Playwright will test complete user workflows.

Initial E2E scenarios:

- User login.
- Customer creation.
- Product creation.
- Inventory adjustment.
- Order creation.
- Order cancellation.
- Unauthorized access attempts.

## 14. Security Architecture

Security must be considered throughout development.

Requirements:

- Passwords must be securely hashed.
- Authentication cookies, if used, must have appropriate security attributes.
- HTTPS must be used in production.
- CORS must allow only explicitly configured frontend origins.
- Request data must be validated.
- Database queries must use safe parameterized access through Prisma.
- Secrets must be stored in environment variables or a suitable secret manager.
- Rate limiting must protect sensitive endpoints such as login.
- Authorization must be enforced server-side.
- Security headers must be configured.
- Sensitive information must not be logged.

## 15. Environment Configuration

The application must support separate environments:

- Development
- Testing
- Production

Configuration must be managed through environment variables.

Examples:

```text
NODE_ENV=
PORT=
DATABASE_URL=
FRONTEND_URL=
JWT_SECRET=
```

Only variables required by the selected authentication strategy should be included.

Environment files containing secrets must never be committed to Git.

A sanitized `.env.example` must document required variables without real credentials.

## 16. Deployment Architecture

The initial deployment architecture consists of:

- One Next.js frontend application.
- One Express backend application.
- One PostgreSQL database.

Docker will provide reproducible development and deployment environments.

Docker Compose will be used initially to orchestrate local services.

Production deployment should use managed infrastructure where practical.

The frontend and backend may be deployed independently while remaining part of the same repository.

## 17. Continuous Integration

GitHub Actions will automate important quality checks.

Initial pipeline:

1. Install dependencies.
2. Run linting.
3. Run TypeScript checks.
4. Run unit tests.
5. Run integration tests.
6. Build frontend and backend.
7. Report pipeline results.

The pipeline must fail when critical quality checks fail.

Deployment automation can be added after the initial deployment process is established.

## 18. Architecture Decision Principles

Architectural decisions must be documented when they materially affect the system.

Examples:

- Authentication strategy.
- Frontend/backend communication.
- Database transaction strategy.
- Module boundaries.
- Deployment configuration.

Significant decisions should be recorded as Architecture Decision Records (ADRs).

Avoid introducing additional infrastructure or frameworks without a concrete requirement.

---

**End of Document**
