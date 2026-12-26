# User Flows

**Project:** Business Management Platform  
**Document Version:** 1.0  
**Status:** Initial Draft

---

## 1. Purpose

This document describes the primary user journeys and interaction flows of the Business Management Platform.

It defines how each user role interacts with the application to complete common business tasks.

The purpose is to establish clear workflows before database design, API development, and UI implementation.

## 2. User Roles

The platform supports three initial roles:

| Role          | Description                                                  |
| ------------- | ------------------------------------------------------------ |
| Administrator | Full access to system administration and business operations |
| Manager       | Access to daily business operations and reporting            |
| Employee      | Access to assigned operational functionality                 |

The backend must enforce all permissions. Hiding an interface element does not constitute authorization.

## 3. Authentication Flows

### 3.1 User Login

**Actor:** All users

**Preconditions:**

- The user has an active account.
- The user has valid login credentials.

**Main Flow:**

1. The user opens the application.
2. The system displays the login page.
3. The user enters an email address and password.
4. The frontend validates required fields.
5. The frontend sends the credentials to the authentication API.
6. The backend validates the credentials.
7. The backend establishes an authenticated session.
8. The user is redirected based on their role:
   - Administrator and Manager: Dashboard.
   - Employee: Orders.

**Alternative Flows:**

- Invalid credentials: display an authentication error.
- Inactive account: deny access.
- Missing fields: display validation errors.
- Network or server failure: display an appropriate error message.

### 3.2 User Logout

**Actor:** Authenticated user

**Main Flow:**

1. The user selects Logout.
2. The application terminates the authenticated session.
3. Authentication credentials are cleared or invalidated according to the authentication strategy.
4. The user is redirected to the login page.

## 4. Dashboard Flow

**Actor:** Administrator, Manager

**Main Flow:**

1. The user logs in.
2. The application opens the dashboard.
3. The dashboard requests business summary data.
4. The backend retrieves relevant information.
5. The dashboard displays:
   - Total customers.
   - Total products.
   - Total orders.
   - Sales summary.
   - Low-stock alerts.
   - Recent orders.
   - Sales chart for the last 30 days.
   - Orders by status chart for the last 30 days.

**Alternative Flows:**

- No business data exists: display appropriate empty states.
- Data retrieval fails: display an error and allow retry.
- User lacks permission for a metric: do not expose that information.

## 5. Customer Management Flows

### 5.1 View Customers

**Actor:** Administrator, Manager, Employee (subject to permissions)

1. The user opens the Customers page.
2. The application requests the customer list.
3. The backend checks the user's permissions.
4. The backend returns authorized customer data.
5. The application displays a paginated customer table.
6. The user can search, filter, and open customer details.

### 5.2 Create Customer

**Actor:** Administrator, Manager (subject to permissions)

1. The user opens the Customers page.
2. The user selects Add Customer.
3. The application displays the customer form.
4. The user enters customer information.
5. The frontend validates the form.
6. The user submits the form.
7. The backend validates the submitted data.
8. The backend creates the customer record.
9. The application displays a success message.
10. The customer list is refreshed.

**Alternative Flows:**

- Invalid data: display field-level validation errors.
- Duplicate or conflicting data: display an appropriate business error.
- Server failure: display an error without losing entered information.

### 5.3 Update Customer

**Actor:** Administrator, Manager (subject to permissions)

1. The user opens a customer record.
2. The user selects Edit.
3. The application loads the existing customer information.
4. The user modifies the required fields.
5. The user submits the changes.
6. The backend validates and updates the record.
7. The application displays the updated information.

### 5.4 Deactivate Customer

**Actor:** Administrator (subject to permissions)

1. The user selects a customer.
2. The user selects Deactivate.
3. The application displays a confirmation dialog.
4. The user confirms the operation.
5. The backend checks permissions.
6. The customer is marked as inactive.
7. The application refreshes the customer list.

Customers are never physically deleted. Inactive customers keep their order history and cannot be selected for new orders.

## 6. Product and Category Management Flows

### 6.1 Create Product

**Actor:** Administrator, Manager

1. The user opens Products.
2. The user selects Add Product.
3. The application displays the product form.
4. The user enters product details.
5. The user selects an existing category.
6. The frontend validates required fields and formats.
7. The user submits the form.
8. The backend validates the data and checks business constraints.
9. The backend creates the product.
10. The application displays a success message.

### 6.2 Update Product

**Actor:** Administrator, Manager

1. The user opens a product.
2. The user selects Edit.
3. The application displays existing product information.
4. The user modifies the permitted fields.
5. The backend validates and saves the changes.
6. The application displays the updated product.

### 6.3 Manage Categories

**Actor:** Administrator, Manager (subject to permissions)

1. The user opens Category Management.
2. The user views existing categories.
3. The user can create or update a category.
4. The backend validates category information.
5. The application refreshes the category list.

A category containing products cannot be deleted without first handling its associated products.

## 7. Inventory Management Flows

### 7.1 View Inventory

**Actor:** Administrator, Manager, Employee (subject to permissions)

1. The user opens Inventory.
2. The application requests current stock information.
3. The backend returns authorized inventory data.
4. The application displays product quantities and stock status.
5. The user can filter low-stock products.

### 7.2 Adjust Stock

**Actor:** Administrator, Manager (subject to permissions)

1. The user selects a product.
2. The user opens the stock adjustment action.
3. The application displays the current stock quantity.
4. The user selects an adjustment type:
   - Stock increase.
   - Stock decrease.
5. The user enters the quantity and adjustment reason.
6. The user submits the adjustment.
7. The backend validates the quantity and permissions.
8. The backend updates the stock quantity and records an inventory movement in a database transaction.
9. The application displays the updated quantity and movement history.

**Alternative Flows:**

- Invalid quantity: reject the operation.
- Insufficient stock: reject a stock decrease that would produce an invalid quantity.
- Concurrent stock modification: prevent inconsistent updates.
- Database failure: roll back the transaction.

## 8. Order Management Flows

### 8.1 Create Order

**Actor:** Administrator, Manager, Employee (subject to permissions)

**Preconditions:**

- The user is authenticated.
- The customer exists.
- At least one active product is available.

**Main Flow:**

1. The user opens Orders.
2. The user selects Create Order.
3. The application displays the order creation form.
4. The user selects a customer.
5. The user adds one or more products.
6. The user specifies quantities.
7. The application displays an order summary.
8. The user submits the order.
9. The backend validates the customer, products, quantities, prices, and permissions.
10. The backend checks stock availability.
11. The backend calculates authoritative order totals.
12. The backend creates the order and order items.
13. The backend updates inventory and records stock movements.
14. All critical database operations execute within a transaction.
15. The application displays the created order.

**Alternative Flows:**

- No items selected: reject submission.
- Invalid quantity: reject submission.
- Insufficient stock: reject the order and explain the issue.
- Inactive or unavailable product: reject the affected item.
- Database failure: roll back all changes.
- Concurrent order creation: recheck stock inside the transaction to prevent overselling.

### 8.2 View Order Details

**Actor:** Authorized users

1. The user opens Orders.
2. The user selects an order.
3. The application requests order details.
4. The backend verifies access permissions.
5. The application displays the order number, customer, items, quantities, totals, status, and timestamps.

### 8.3 Update Order Status

**Actor:** Administrator, Manager (subject to permissions)

1. The user opens an order.
2. The user selects Update Status.
3. The application displays the next valid status:
   - Pending can move to Processing.
   - Processing can move to Completed.
4. The user selects a new status.
5. The backend validates the transition.
6. The backend updates the order.
7. The application displays the new status.

### 8.4 Cancel Order

**Actor:** Administrator, Manager

1. The user opens a Pending or Processing order.
2. The user selects Cancel Order.
3. The application displays a dialog that asks for a reason and explains that stock will be restored.
4. The user enters a reason and confirms.
5. The backend checks permissions and the current status.
6. The backend restores stock and changes the status to Cancelled in one transaction.
7. The application displays the cancelled order.

Completed and Cancelled orders cannot be cancelled. Inventory must never be restored twice for the same cancellation.

## 9. User and Role Management Flows

### 9.1 Create User

**Actor:** Administrator

1. The Administrator opens User Management.
2. The Administrator selects Add User.
3. The application displays the user creation form.
4. The Administrator enters account information.
5. The Administrator assigns a role.
6. The backend validates the information and permissions.
7. The backend securely creates the account.
8. The application confirms successful creation.

### 9.2 Update User Role

**Actor:** Administrator

1. The Administrator opens User Management.
2. The Administrator selects a user.
3. The Administrator selects Edit Role.
4. The Administrator assigns an allowed role.
5. The backend verifies authorization and validates the change.
6. The application displays the updated role.

The system must prevent unauthorized privilege escalation and accidental removal of the last active Administrator.

### 9.3 Deactivate User

**Actor:** Administrator

1. The Administrator selects a user.
2. The Administrator chooses Deactivate.
3. The application requests confirmation.
4. The backend validates the operation.
5. The account is deactivated.
6. The application updates the user list.

### 9.4 Set a New Password

**Actor:** Administrator

1. The Administrator selects a user.
2. The Administrator selects Set New Password.
3. The Administrator enters the new password and confirms.
4. The backend validates the password and permissions.
5. The backend stores the new password as a secure hash and ends the user's active sessions.
6. The application displays a success message.

Users cannot reset their own password in the MVP. They ask an Administrator.

## 10. Reports and Analytics Flows

**Actor:** Administrator, Manager

1. The user opens Reports.
2. The application displays available report types.
3. The user selects a report.
4. The user specifies a date range or filters.
5. The frontend validates the filters.
6. The backend retrieves and aggregates the relevant data.
7. The application displays the report.
8. The user can change filters and refresh results.

Report access must be controlled by backend permissions.

## 11. Authorization and Error Handling

All protected workflows must follow these principles:

- The backend authenticates every protected request.
- The backend checks permissions before executing protected operations.
- Unauthorized requests return an appropriate HTTP status.
- Invalid input returns structured validation errors.
- Missing resources return an appropriate not-found response.
- Unexpected failures are handled centrally.
- Sensitive information must not be exposed in error messages.

The frontend should provide clear feedback for loading, success, empty, and error states.

## 12. Cross-Cutting Business Rules

The following rules apply across multiple workflows:

1. All important business operations must be validated on the backend.
2. All monetary calculations must use appropriate decimal precision.
3. Order totals must be calculated by the backend, not trusted from the frontend.
4. Inventory changes must create corresponding movement records.
5. Critical multi-step operations must use database transactions.
6. Historical order data must remain consistent.
7. User permissions must be checked on every relevant operation.
8. Concurrent operations must not cause invalid inventory quantities.
9. All timestamps must be stored consistently and displayed in the appropriate user timezone.

## 13. MVP Workflow Priorities

| Priority | Workflow                           |
| -------- | ---------------------------------- |
| P0       | Authentication and authorization   |
| P0       | Product and category management    |
| P0       | Inventory tracking and adjustments |
| P0       | Order creation and processing      |
| P0       | Customer management                |
| P1       | Dashboard                          |
| P1       | User and role management           |
| P1       | Reports and analytics              |

P0 workflows are essential for the initial functional release.

P1 workflows must be completed before the final MVP release but can be implemented after the core operational workflows.

---

**End of Document**
