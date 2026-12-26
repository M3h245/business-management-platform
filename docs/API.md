# API Specification

**Project:** Business Management Platform  
**Document Version:** 1.0  
**API Version:** v1  
**Base URL:** `/api/v1`  
**Status:** Initial Design

---

## 1. Purpose

This document defines the REST API contract for the Business Management Platform.

It specifies:

- API endpoints.
- HTTP methods.
- Request parameters.
- Request and response structures.
- HTTP status codes.
- Authentication requirements.
- Authorization requirements.
- Validation rules.
- Pagination and filtering conventions.
- Error response formats.

The API is implemented using Node.js and Express with TypeScript.

PostgreSQL is accessed through Prisma.

## 2. General API Conventions

### 2.1 Base URL

All API endpoints use the following base path:

```text
/api/v1
```

Example:

```text
GET /api/v1/products
```

### 2.2 Content Type

Requests containing JSON bodies must use:

```http
Content-Type: application/json
```

Responses use:

```http
Content-Type: application/json
```

### 2.3 Naming Conventions

- Use plural nouns for collection endpoints.
- Use lowercase resource names.
- Use kebab-case for multiword URL segments.
- Use camelCase for JSON properties.
- Use UUIDs as resource identifiers.

### 2.4 HTTP Methods

| Method | Purpose                                |
| ------ | -------------------------------------- |
| GET    | Retrieve resources                     |
| POST   | Create resources or execute operations |
| PATCH  | Partially update resources             |
| DELETE | Delete resources when permitted        |

### 2.5 Response Structure

Successful responses should follow a consistent structure.

Single resource:

```json
{
  "success": true,
  "data": {
    "id": "resource-uuid"
  }
}
```

Collection:

```json
{
  "success": true,
  "data": [],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 0,
    "totalPages": 0
  }
}
```

## 3. Authentication and Authorization

### 3.1 Authentication

The initial API design uses secure server-managed sessions with HttpOnly cookies.

The session cookie must use appropriate security attributes:

- HttpOnly
- Secure in production
- SameSite configured according to the deployment model

The frontend must not store authentication credentials in localStorage.

Cross-origin deployments must use explicitly configured CORS and credential policies.

### 3.2 User Roles

The system defines three roles:

| Role     | Description                       |
| -------- | --------------------------------- |
| ADMIN    | Full administrative access        |
| MANAGER  | Business operations and reporting |
| EMPLOYEE | Restricted operational access     |

### 3.3 Authorization Rules

All protected endpoints must enforce permissions on the backend.

| Resource / Operation | ADMIN | MANAGER | EMPLOYEE          |
| -------------------- | ----- | ------- | ----------------- |
| View dashboard       | Yes   | Yes     | No                |
| View customers       | Yes   | Yes     | Yes               |
| Create customers     | Yes   | Yes     | No                |
| Update customers     | Yes   | Yes     | No                |
| Deactivate customers | Yes   | No      | No                |
| View products        | Yes   | Yes     | Yes               |
| Create products      | Yes   | Yes     | No                |
| Update products      | Yes   | Yes     | No                |
| Deactivate products  | Yes   | No      | No                |
| View categories      | Yes   | Yes     | Yes               |
| Manage categories    | Yes   | Yes     | No                |
| View inventory       | Yes   | Yes     | Yes               |
| Adjust inventory     | Yes   | Yes     | No                |
| View orders          | Yes   | Yes     | Yes               |
| Create orders        | Yes   | Yes     | Yes               |
| Update order status  | Yes   | Yes     | No                |
| Cancel orders        | Yes   | Yes     | No                |
| Manage users         | Yes   | No      | No                |
| Manage roles         | Yes   | No      | No                |
| Set user password    | Yes   | No      | No                |
| View reports         | Yes   | Yes     | No                |

Employees can view all customers and all orders in the MVP.

These are initial MVP permissions. They must be implemented and tested explicitly.

## 4. Authentication Endpoints

### 4.1 Login

```http
POST /api/v1/auth/login
```

Request:

```json
{
  "email": "admin@example.com",
  "password": "StrongPassword123"
}
```

Success response — `200 OK`:

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user-uuid",
      "fullName": "System Administrator",
      "email": "admin@example.com",
      "role": "ADMIN"
    }
  }
}
```

The server establishes the session and sends the session cookie through an appropriate Set-Cookie header.

Error responses:

- `400 Bad Request`: Invalid request data.
- `401 Unauthorized`: Invalid credentials.
- `403 Forbidden`: Account inactive.
- `429 Too Many Requests`: Rate limit exceeded.

### 4.2 Logout

```http
POST /api/v1/auth/logout
```

Success response — `200 OK`:

```json
{
  "success": true,
  "data": {
    "message": "Logged out successfully."
  }
}
```

The server invalidates the session and clears the session cookie.

### 4.3 Get Current User

```http
GET /api/v1/auth/me
```

Success response — `200 OK`:

```json
{
  "success": true,
  "data": {
    "id": "user-uuid",
    "fullName": "System Administrator",
    "email": "admin@example.com",
    "role": "ADMIN"
  }
}
```

Error response:

- `401 Unauthorized`: No valid authenticated session.

## 5. User Management Endpoints

All user management endpoints require ADMIN authorization.

### 5.1 List Users

```http
GET /api/v1/users
```

Query parameters:

- `page`
- `limit`
- `search`
- `role`
- `isActive`

Success response — `200 OK`:

```json
{
  "success": true,
  "data": [
    {
      "id": "user-uuid",
      "fullName": "John Smith",
      "email": "john@example.com",
      "role": "MANAGER",
      "isActive": true
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 1,
    "totalPages": 1
  }
}
```

### 5.2 Create User

```http
POST /api/v1/users
```

Request:

```json
{
  "fullName": "John Smith",
  "email": "john@example.com",
  "password": "StrongPassword123",
  "role": "MANAGER"
}
```

Success response — `201 Created`.

The response must never include the password or password hash.

### 5.3 Get User

```http
GET /api/v1/users/:id
```

Success response — `200 OK`.

### 5.4 Update User

```http
PATCH /api/v1/users/:id
```

Request:

```json
{
  "fullName": "John Smith",
  "role": "EMPLOYEE"
}
```

Success response — `200 OK`.

### 5.5 Deactivate User

```http
PATCH /api/v1/users/:id/status
```

Request:

```json
{
  "isActive": false
}
```

Success response — `200 OK`.

Business rules:

- Users must not change their own role through this endpoint.
- The system must prevent deactivation of the last active Administrator.
- An inactive user cannot authenticate.

### 5.6 Set User Password

```http
PATCH /api/v1/users/:id/password
```

Request:

```json
{
  "password": "NewStrongPassword123"
}
```

Success response — `200 OK`.

Business rules:

- Only an Administrator can set a new password for a user.
- The password must be stored as a secure hash and never returned in a response.
- The user's active sessions must be invalidated.

## 6. Customer Endpoints

### 6.1 List Customers

```http
GET /api/v1/customers
```

Query parameters:

- `page`
- `limit`
- `search`
- `isActive`

Success response — `200 OK`:

```json
{
  "success": true,
  "data": [
    {
      "id": "customer-uuid",
      "fullName": "Jane Doe",
      "email": "jane@example.com",
      "phone": "+391234567890",
      "isActive": true
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 1,
    "totalPages": 1
  }
}
```

### 6.2 Create Customer

```http
POST /api/v1/customers
```

Request:

```json
{
  "fullName": "Jane Doe",
  "email": "jane@example.com",
  "phone": "+391234567890",
  "address": "Pavia, Italy"
}
```

Success response — `201 Created`.

### 6.3 Get Customer

```http
GET /api/v1/customers/:id
```

Success response — `200 OK`.

### 6.4 Update Customer

```http
PATCH /api/v1/customers/:id
```

Request:

```json
{
  "phone": "+390123456789",
  "address": "Milan, Italy"
}
```

Success response — `200 OK`.

### 6.5 Deactivate Customer

```http
PATCH /api/v1/customers/:id/status
```

Request:

```json
{
  "isActive": false
}
```

Success response — `200 OK`.

Customers are never physically deleted.

## 7. Category Endpoints

### 7.1 List Categories

```http
GET /api/v1/categories
```

Success response — `200 OK`.

### 7.2 Create Category

```http
POST /api/v1/categories
```

Request:

```json
{
  "name": "Electronics",
  "description": "Electronic products"
}
```

Success response — `201 Created`.

### 7.3 Get Category

```http
GET /api/v1/categories/:id
```

Success response — `200 OK`.

### 7.4 Update Category

```http
PATCH /api/v1/categories/:id
```

Request:

```json
{
  "name": "Consumer Electronics",
  "description": "Consumer electronic products"
}
```

Success response — `200 OK`.

### 7.5 Delete Category

```http
DELETE /api/v1/categories/:id
```

Success response — `200 OK`.

The operation must be rejected when products still reference the category.

## 8. Product Endpoints

### 8.1 List Products

```http
GET /api/v1/products
```

Query parameters:

- `page`
- `limit`
- `search`
- `categoryId`
- `isActive`
- `lowStock`

Success response — `200 OK`:

```json
{
  "success": true,
  "data": [
    {
      "id": "product-uuid",
      "name": "Wireless Mouse",
      "sku": "WM-001",
      "categoryId": "category-uuid",
      "price": "29.99",
      "stockQuantity": 50,
      "minimumStockLevel": 10,
      "isActive": true
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 1,
    "totalPages": 1
  }
}
```

Monetary values are serialized as decimal strings to avoid floating-point precision issues. All amounts are in euros (EUR).

### 8.2 Create Product

```http
POST /api/v1/products
```

Request:

```json
{
  "name": "Wireless Mouse",
  "description": "Wireless computer mouse",
  "sku": "WM-001",
  "categoryId": "category-uuid",
  "price": "29.99",
  "minimumStockLevel": 10,
  "initialStock": 50
}
```

Success response — `201 Created`.

Business rules:

- SKU must be unique.
- Category must exist.
- Price cannot be negative.
- Initial stock cannot be negative.
- Initial stock must be recorded as an INITIAL_STOCK inventory movement.

### 8.3 Get Product

```http
GET /api/v1/products/:id
```

Success response — `200 OK`.

### 8.4 Update Product

```http
PATCH /api/v1/products/:id
```

Request:

```json
{
  "name": "Wireless Mouse Pro",
  "price": "34.99",
  "minimumStockLevel": 15
}
```

Success response — `200 OK`.

The stock quantity must not be changed through this endpoint. Inventory changes must use inventory operations.

### 8.5 Deactivate Product

```http
PATCH /api/v1/products/:id/status
```

Request:

```json
{
  "isActive": false
}
```

Success response — `200 OK`.

Products are never physically deleted.

## 9. Inventory Endpoints

### 9.1 List Inventory

```http
GET /api/v1/inventory
```

Query parameters:

- `page`
- `limit`
- `search`
- `categoryId`
- `lowStock`

Success response — `200 OK`:

```json
{
  "success": true,
  "data": [
    {
      "productId": "product-uuid",
      "productName": "Wireless Mouse",
      "sku": "WM-001",
      "stockQuantity": 50,
      "minimumStockLevel": 10,
      "isLowStock": false
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 1,
    "totalPages": 1
  }
}
```

### 9.2 Adjust Inventory

```http
POST /api/v1/inventory/adjustments
```

Request:

```json
{
  "productId": "product-uuid",
  "type": "INCREASE",
  "quantity": 20,
  "reason": "New stock received"
}
```

Supported adjustment types:

- INCREASE
- DECREASE

Success response — `201 Created`:

```json
{
  "success": true,
  "data": {
    "productId": "product-uuid",
    "previousQuantity": 50,
    "newQuantity": 70,
    "movement": {
      "type": "ADJUSTMENT",
      "quantityDelta": 20,
      "reason": "New stock received"
    }
  }
}
```

Business rules:

- Quantity must be a positive integer.
- Reason is required.
- Stock cannot become negative.
- Product must exist and be active.
- Inventory update and movement creation must be transactional.

### 9.3 Inventory Movement History

```http
GET /api/v1/inventory/movements
```

Query parameters:

- `page`
- `limit`
- `productId`
- `type`
- `startDate`
- `endDate`

Success response — `200 OK`.

## 10. Order Endpoints

### 10.1 List Orders

```http
GET /api/v1/orders
```

Query parameters:

- `page`
- `limit`
- `search`
- `customerId`
- `status`
- `startDate`
- `endDate`

Success response — `200 OK`.

### 10.2 Create Order

```http
POST /api/v1/orders
```

Request:

```json
{
  "customerId": "customer-uuid",
  "items": [
    {
      "productId": "product-uuid",
      "quantity": 2
    },
    {
      "productId": "another-product-uuid",
      "quantity": 1
    }
  ]
}
```

The client must not submit authoritative product prices or order totals.

The backend retrieves current product prices and calculates all monetary values.

Success response — `201 Created`:

```json
{
  "success": true,
  "data": {
    "id": "order-uuid",
    "orderNumber": 1042,
    "customerId": "customer-uuid",
    "status": "PENDING",
    "totalAmount": "89.97",
    "items": [
      {
        "productId": "product-uuid",
        "quantity": 2,
        "unitPrice": "29.99",
        "subtotal": "59.98"
      }
    ]
  }
}
```

Business rules:

- Customer must exist and be active.
- At least one order item is required.
- Products must exist and be active.
- Quantities must be positive integers.
- Stock availability must be checked transactionally.
- Order creation and stock deduction must be atomic.
- Prices must be stored as order-time snapshots.
- Duplicate product IDs in the request must be consolidated or rejected according to a consistent validation rule.

### 10.3 Get Order Details

```http
GET /api/v1/orders/:id
```

Success response — `200 OK`.

### 10.4 Update Order Status

```http
PATCH /api/v1/orders/:id/status
```

Request:

```json
{
  "status": "COMPLETED"
}
```

Success response — `200 OK`.

Allowed transitions:

- PENDING to PROCESSING.
- PROCESSING to COMPLETED.

Any other change returns `409 Conflict`. CANCELLED cannot be set here; use the cancel endpoint.

### 10.5 Cancel Order

```http
POST /api/v1/orders/:id/cancel
```

Request:

```json
{
  "reason": "Customer requested cancellation"
}
```

Success response — `200 OK`.

Business rules:

- Only permitted users can cancel orders.
- The order must be PENDING or PROCESSING.
- Reason is required. It is stored in the reason field of the SALE_REVERSAL movements.
- Applicable stock must be restored.
- SALE_REVERSAL inventory movements must be recorded.
- Cancellation and inventory restoration must occur in one transaction.
- Repeated cancellation requests must not restore stock more than once.

## 11. Dashboard Endpoints

### 11.1 Dashboard Summary

```http
GET /api/v1/dashboard/summary
```

Success response — `200 OK`:

```json
{
  "success": true,
  "data": {
    "totalCustomers": 120,
    "totalProducts": 85,
    "totalOrders": 240,
    "pendingOrders": 12,
    "lowStockProducts": 5,
    "totalSales": "12500.00",
    "ordersByStatus": {
      "PENDING": 10,
      "PROCESSING": 8,
      "COMPLETED": 55,
      "CANCELLED": 3
    }
  }
}
```

The response must be calculated from persisted business data. `totalSales` includes completed orders only.

`ordersByStatus` counts the orders created in the last 30 days, grouped by their current status. All four statuses are always returned, with `0` when there are none. The other values, including `pendingOrders`, are all-time totals.

The dashboard has no date filter; date filtering belongs to Reports. The other dashboard sections use existing endpoints:

- Sales chart: `GET /api/v1/reports/sales` with `groupBy=day` and a `startDate` and `endDate` covering the last 30 days.
- Recent orders: `GET /api/v1/orders?page=1&limit=5`, newest first.
- Low-stock products: `GET /api/v1/inventory?lowStock=true`.

Dashboard access is restricted to ADMIN and MANAGER in the initial MVP.

## 12. Reports Endpoints

### 12.1 Sales Report

```http
GET /api/v1/reports/sales
```

Query parameters:

- `startDate`
- `endDate`
- `groupBy`

Supported grouping:

- day
- month

Success response — `200 OK`:

```json
{
  "success": true,
  "data": {
    "totalSales": "12500.00",
    "totalOrders": 240,
    "averageOrderValue": "52.08",
    "series": [
      {
        "period": "2026-01",
        "sales": "3500.00",
        "orders": 65
      }
    ]
  }
}
```

Only completed orders should contribute to recognized sales metrics unless the report explicitly defines another measure.

### 12.2 Best-Selling Products

```http
GET /api/v1/reports/best-selling-products
```

Query parameters:

- `startDate`
- `endDate`
- `limit`

Success response — `200 OK`.

### 12.3 Inventory Report

```http
GET /api/v1/reports/inventory
```

Query parameters:

- `categoryId`
- `lowStock`

Success response — `200 OK`.

## 13. Pagination, Sorting, and Filtering

Collection endpoints should support pagination.

Default values:

```text
page=1
limit=20
```

Maximum page size:

```text
limit=100
```

Example:

```http
GET /api/v1/products?page=2&limit=20&search=mouse
```

Rules:

- Page must be a positive integer.
- Limit must be between 1 and 100.
- Invalid filters must return validation errors.
- Sorting must use an explicit allowlist of supported fields.
- Pagination metadata must be included in collection responses.

## 14. Standard Error Responses

All API errors should follow this structure:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The submitted data is invalid.",
    "details": []
  }
}
```

The `details` field may contain field-level validation information.

### HTTP Status Codes

| Status | Meaning                                  |
| ------ | ---------------------------------------- |
| 200    | Successful request                       |
| 201    | Resource created                         |
| 204    | Successful request without response body |
| 400    | Invalid request                          |
| 401    | Authentication required                  |
| 403    | Insufficient permissions                 |
| 404    | Resource not found                       |
| 409    | Business conflict                        |
| 422    | Semantically invalid request             |
| 429    | Rate limit exceeded                      |
| 500    | Internal server error                    |

Use status codes consistently. For example, insufficient inventory can return `409 Conflict`.

## 15. Validation Requirements

All incoming data must be validated on the backend using Zod.

Validation must cover:

- Request body.
- Route parameters.
- Query parameters.
- UUID formats.
- Email formats.
- Numeric ranges.
- Enum values.
- String lengths.
- Required fields.
- Date ranges.

Frontend validation improves usability but does not replace backend validation.

## 16. API Security Requirements

- All protected endpoints require authentication.
- Authorization must be enforced server-side.
- Sensitive endpoints must have rate limiting.
- Session cookies must use appropriate security attributes.
- CSRF protection must be implemented when required by the cookie-based authentication model.
- CORS must use an explicit origin allowlist.
- Request payloads must be validated.
- Passwords and session identifiers must never appear in API responses.
- Internal errors must not expose sensitive implementation details.
- Production endpoints must use HTTPS.

## 17. API Documentation and Versioning

OpenAPI will be used to document the API.

The documentation should include:

- Endpoint descriptions.
- Request schemas.
- Response schemas.
- Authentication requirements.
- Role permissions.
- HTTP status codes.
- Validation rules.
- Example requests and responses.

The initial API version is:

```text
/api/v1
```

Breaking API changes should be handled through an explicit versioning strategy.

## 18. Implementation Notes

This document defines the initial API contract.

During implementation:

1. Endpoint behavior must remain consistent with PRD and USER_FLOWS.
2. Business rules must remain in backend services.
3. Controllers must not contain complex business logic.
4. Database transactions must protect critical operations.
5. API tests must verify permissions and error handling.
6. OpenAPI documentation must remain synchronized with implementation.
7. Any significant contract change must be reflected in this document.

---

**End of Document**
