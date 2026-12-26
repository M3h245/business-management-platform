# Database Design

**Project:** Business Management Platform  
**Document Version:** 1.0  
**Database:** PostgreSQL  
**ORM:** Prisma  
**Status:** Initial Design

---

## 1. Purpose

This document defines the database structure, entities, relationships, constraints, and data integrity rules for the Business Management Platform.

The database design follows relational database principles and prioritizes:

- Data consistency.
- Referential integrity.
- Transaction safety.
- Maintainability.
- Query efficiency.
- Future extensibility.

PostgreSQL is the primary database, and Prisma is used as the ORM.

## 2. Database Design Principles

The database design follows these principles:

1. Use normalized relational structures.
2. Use primary keys for all entities.
3. Enforce referential integrity through foreign keys.
4. Use unique constraints to prevent duplicate business identifiers.
5. Use appropriate indexes for frequently queried fields.
6. Use decimal types for monetary values.
7. Use database transactions for critical business operations.
8. Preserve historical order information.
9. Record all inventory movements.
10. Store timestamps consistently in UTC.

## 3. Entity Overview

The initial database consists of the following entities:

| Entity            | Purpose                                       |
| ----------------- | --------------------------------------------- |
| User              | Application accounts and access roles         |
| Customer          | Business customer information                 |
| Category          | Product classification                        |
| Product           | Product details and current stock             |
| Order             | Customer orders                               |
| OrderItem         | Products and quantities belonging to an order |
| InventoryMovement | Historical inventory changes                  |

## 4. Entity Definitions

### 4.1 User

Stores application user accounts.

| Field        | Type         | Constraints            |
| ------------ | ------------ | ---------------------- |
| id           | UUID         | Primary Key            |
| fullName     | VARCHAR(150) | NOT NULL               |
| email        | VARCHAR(255) | UNIQUE, NOT NULL       |
| passwordHash | VARCHAR(255) | NOT NULL               |
| role         | UserRole     | NOT NULL               |
| isActive     | BOOLEAN      | NOT NULL, DEFAULT TRUE |
| createdAt    | TIMESTAMPTZ  | NOT NULL               |
| updatedAt    | TIMESTAMPTZ  | NOT NULL               |

UserRole values:

- ADMIN
- MANAGER
- EMPLOYEE

Business rules:

- Email addresses must be unique.
- Passwords must be stored as secure hashes.
- Only authorized Administrators can manage user roles.
- Deactivated users cannot authenticate.
- User records referenced by historical operations must not be physically deleted.

### 4.2 Customer

Stores customer information.

| Field     | Type         | Constraints            |
| --------- | ------------ | ---------------------- |
| id        | UUID         | Primary Key            |
| fullName  | VARCHAR(150) | NOT NULL               |
| email     | VARCHAR(255) | NULL                   |
| phone     | VARCHAR(30)  | NULL                   |
| address   | TEXT         | NULL                   |
| isActive  | BOOLEAN      | NOT NULL, DEFAULT TRUE |
| createdAt | TIMESTAMPTZ  | NOT NULL               |
| updatedAt | TIMESTAMPTZ  | NOT NULL               |

Business rules:

- Customers may have multiple orders.
- Customers are deactivated through isActive and are never physically deleted.
- Inactive customers cannot be used in new orders.
- Email is not globally unique because multiple customers may share an email address.

### 4.3 Category

Stores product categories.

| Field       | Type         | Constraints      |
| ----------- | ------------ | ---------------- |
| id          | UUID         | Primary Key      |
| name        | VARCHAR(100) | UNIQUE, NOT NULL |
| description | TEXT         | NULL             |
| createdAt   | TIMESTAMPTZ  | NOT NULL         |
| updatedAt   | TIMESTAMPTZ  | NOT NULL         |

Business rules:

- A category may contain multiple products.
- Products may belong to one category.
- A category containing products cannot be deleted without first handling its associated products.

### 4.4 Product

Stores product information and current inventory quantity.

| Field             | Type          | Constraints            |
| ----------------- | ------------- | ---------------------- |
| id                | UUID          | Primary Key            |
| categoryId        | UUID          | Foreign Key, NOT NULL  |
| name              | VARCHAR(150)  | NOT NULL               |
| description       | TEXT          | NULL                   |
| sku               | VARCHAR(100)  | UNIQUE, NOT NULL       |
| price             | NUMERIC(12,2) | NOT NULL               |
| stockQuantity     | INTEGER       | NOT NULL, DEFAULT 0    |
| minimumStockLevel | INTEGER       | NOT NULL, DEFAULT 0    |
| isActive          | BOOLEAN       | NOT NULL, DEFAULT TRUE |
| createdAt         | TIMESTAMPTZ   | NOT NULL               |
| updatedAt         | TIMESTAMPTZ   | NOT NULL               |

Business rules:

- SKU must be unique.
- Price cannot be negative.
- Stock quantity cannot be negative.
- Minimum stock level cannot be negative.
- Products are deactivated through isActive and are never physically deleted.
- Inactive products cannot be added to new orders.
- Stock changes must be recorded in InventoryMovement.

The stockQuantity field represents the current inventory balance. InventoryMovement provides the historical record of how that balance changed.

### 4.5 Order

Stores customer orders.

| Field       | Type          | Constraints           |
| ----------- | ------------- | --------------------- |
| id          | UUID          | Primary Key           |
| orderNumber | INTEGER       | UNIQUE, NOT NULL, auto-increment |
| customerId  | UUID          | Foreign Key, NOT NULL |
| createdById | UUID          | Foreign Key, NOT NULL |
| status      | OrderStatus   | NOT NULL              |
| totalAmount | NUMERIC(12,2) | NOT NULL              |
| createdAt   | TIMESTAMPTZ   | NOT NULL              |
| updatedAt   | TIMESTAMPTZ   | NOT NULL              |

OrderStatus values:

- PENDING
- PROCESSING
- COMPLETED
- CANCELLED

Business rules:

- orderNumber is generated by the database and shown to users as ORD-1042. Gaps between numbers are allowed.
- Every order belongs to one customer.
- Every order has at least one order item.
- Order totals are calculated by the backend.
- Historical orders must be preserved.
- Order cancellation must follow inventory restoration rules.
- A new order starts as PENDING.
- Allowed transitions: PENDING to PROCESSING, PROCESSING to COMPLETED, PENDING to CANCELLED, and PROCESSING to CANCELLED.
- COMPLETED and CANCELLED are final.

### 4.6 OrderItem

Stores individual products included in an order.

| Field     | Type          | Constraints           |
| --------- | ------------- | --------------------- |
| id        | UUID          | Primary Key           |
| orderId   | UUID          | Foreign Key, NOT NULL |
| productId | UUID          | Foreign Key, NOT NULL |
| quantity  | INTEGER       | NOT NULL              |
| unitPrice | NUMERIC(12,2) | NOT NULL              |
| subtotal  | NUMERIC(12,2) | NOT NULL              |
| createdAt | TIMESTAMPTZ   | NOT NULL              |

Business rules:

- Each order item belongs to exactly one order.
- Each order item references one product.
- Quantity must be greater than zero.
- unitPrice stores the product price at the time of the order.
- subtotal is calculated from quantity multiplied by unitPrice.
- Historical order prices must not change when the product's current price changes.
- Order items belonging to historical orders must be preserved.

### 4.7 InventoryMovement

Stores every inventory quantity adjustment.

| Field         | Type                  | Constraints           |
| ------------- | --------------------- | --------------------- |
| id            | UUID                  | Primary Key           |
| productId     | UUID                  | Foreign Key, NOT NULL |
| createdById   | UUID                  | Foreign Key, NOT NULL |
| orderItemId   | UUID                  | Foreign Key, NULL     |
| type          | InventoryMovementType | NOT NULL              |
| quantityDelta | INTEGER               | NOT NULL              |
| reason        | TEXT                  | NOT NULL              |
| createdAt     | TIMESTAMPTZ           | NOT NULL              |

InventoryMovementType values:

- INITIAL_STOCK
- ADJUSTMENT
- SALE
- SALE_REVERSAL

Business rules:

- Every inventory movement belongs to one product.
- Every movement records the responsible user.
- quantityDelta represents the signed change in stock.
- Positive values increase stock.
- Negative values decrease stock.
- quantityDelta cannot be zero.
- SALE movements must reference the relevant order item.
- SALE_REVERSAL movements must reference the original order item.
- Every stock adjustment must have a reason.
- Inventory movements must not be physically deleted during normal business operations.
- A sale reversal must not be recorded more than once for the same order item.

Examples:

| Movement Type | Quantity Delta | Meaning              |
| ------------- | -------------: | -------------------- |
| INITIAL_STOCK |           +100 | Initial inventory    |
| ADJUSTMENT    |            +20 | Stock increase       |
| ADJUSTMENT    |             -5 | Stock decrease       |
| SALE          |             -3 | Three units sold     |
| SALE_REVERSAL |             +3 | Three units restored |

## 5. Entity Relationships

The primary relationships are:

- One User can create multiple Orders.
- One User can record multiple InventoryMovements.
- One Customer can have multiple Orders.
- One Category can contain multiple Products.
- One Product can appear in multiple OrderItems.
- One Order can contain multiple OrderItems.
- One Product can have multiple InventoryMovements.
- One OrderItem can be associated with its corresponding inventory sale and reversal movements.

## 6. Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    USER ||--o{ ORDER : creates
    USER ||--o{ INVENTORY_MOVEMENT : records
    CUSTOMER ||--o{ ORDER : places
    CATEGORY ||--o{ PRODUCT : contains
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : included_in
    PRODUCT ||--o{ INVENTORY_MOVEMENT : tracks
    ORDER_ITEM o|--o{ INVENTORY_MOVEMENT : references

    USER {
        uuid id PK
        string fullName
        string email UK
        string passwordHash
        enum role
        boolean isActive
        datetime createdAt
        datetime updatedAt
    }

    CUSTOMER {
        uuid id PK
        string fullName
        string email
        string phone
        text address
        boolean isActive
        datetime createdAt
        datetime updatedAt
    }

    CATEGORY {
        uuid id PK
        string name UK
        text description
        datetime createdAt
        datetime updatedAt
    }

    PRODUCT {
        uuid id PK
        uuid categoryId FK
        string name
        string sku UK
        decimal price
        int stockQuantity
        int minimumStockLevel
        boolean isActive
        datetime createdAt
        datetime updatedAt
    }

    ORDER {
        uuid id PK
        int orderNumber UK
        uuid customerId FK
        uuid createdById FK
        enum status
        decimal totalAmount
        datetime createdAt
        datetime updatedAt
    }

    ORDER_ITEM {
        uuid id PK
        uuid orderId FK
        uuid productId FK
        int quantity
        decimal unitPrice
        decimal subtotal
        datetime createdAt
    }

    INVENTORY_MOVEMENT {
        uuid id PK
        uuid productId FK
        uuid createdById FK
        uuid orderItemId FK
        enum type
        int quantityDelta
        text reason
        datetime createdAt
    }
```

## 7. Data Integrity and Transaction Management

Inventory and order operations are critical business processes.

### 7.1 Order Creation Transaction

The following operations must execute within one database transaction:

1. Validate the customer.
2. Validate all products.
3. Verify product availability.
4. Calculate order item subtotals.
5. Calculate the order total.
6. Create the Order record.
7. Create OrderItem records.
8. Decrease product stock quantities.
9. Create corresponding SALE inventory movements.

If any operation fails, the transaction must roll back.

### 7.2 Inventory Adjustment Transaction

The following operations must execute atomically:

1. Validate the product.
2. Validate the requested quantity.
3. Verify sufficient stock for decreases.
4. Update the product stock quantity.
5. Create an InventoryMovement record.

### 7.3 Order Cancellation Transaction

Order cancellation must:

1. Verify the current order status.
2. Verify that the order is PENDING or PROCESSING.
3. Restore inventory for applicable order items.
4. Create SALE_REVERSAL movements and store the cancellation reason in their reason field.
5. Update the order status.
6. Complete all operations in one transaction.

A cancellation must not restore stock more than once.

### 7.4 Concurrent Inventory Updates

The backend must protect inventory operations against concurrent modifications.

The implementation must use appropriate database transaction isolation, row-level locking, or conditional atomic updates to prevent:

- Negative stock quantities.
- Overselling.
- Lost updates.
- Duplicate stock restoration.

## 8. Indexing Strategy

The following indexes should be considered:

| Table             | Indexed Fields       | Purpose                  |
| ----------------- | -------------------- | ------------------------ |
| User              | email                | Login and uniqueness     |
| Customer          | fullName             | Customer search          |
| Product           | sku                  | Product lookup           |
| Product           | categoryId           | Category filtering       |
| Product           | isActive             | Active product filtering |
| Order             | customerId           | Customer order history   |
| Order             | createdAt            | Date-based reports       |
| Order             | status               | Order filtering          |
| OrderItem         | orderId              | Order detail retrieval   |
| OrderItem         | productId            | Product sales history    |
| InventoryMovement | productId, createdAt | Inventory history        |
| InventoryMovement | orderItemId          | Sale and reversal lookup |

Indexes should be validated against actual query patterns and execution plans.

## 9. Deletion and Historical Data Strategy

The application should prefer soft deletion or deactivation for important business records.

Recommended rules:

- Users: deactivate accounts.
- Customers: deactivate, never physically delete.
- Products: deactivate, never physically delete.
- Categories: prevent deletion while products reference them.
- Orders: preserve historical records.
- Inventory movements: preserve the complete movement history.

Foreign key deletion behavior must be explicitly configured rather than relying on ORM defaults.

## 10. Database Constraints

The database must enforce critical integrity rules wherever practical.

Examples:

- Unique user email.
- Unique product SKU.
- Unique order number.
- Unique category name.
- Non-negative product price.
- Non-negative stock quantity.
- Non-negative minimum stock level.
- Positive order item quantity.
- Non-negative order item unit price.
- Non-zero inventory movement quantity.
- Valid foreign key references.

Business rules that involve multiple records must also be enforced through transactional backend logic.

## 11. Prisma Implementation Considerations

The Prisma schema should:

- Define UUID primary keys.
- Use explicit relation definitions.
- Use PostgreSQL enums for controlled status and role values.
- Use Decimal for monetary fields.
- Use DateTime for timestamps.
- Define indexes and unique constraints.
- Configure appropriate deletion behavior.
- Keep database migrations under version control.

The database schema must be changed through Prisma migrations rather than untracked manual production changes.

## 12. Future Database Extensions

Potential future entities include:

- Supplier
- PurchaseOrder
- Warehouse
- AuditLog
- BusinessSettings
- Notification

These entities are intentionally excluded from the initial MVP.

They should only be introduced when a real product requirement justifies them.

---

**End of Document**
