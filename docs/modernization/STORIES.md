# Draft stories (refine with business context before backlog entry)

## Epic: Re-platform billing as a Spring Boot microservice

### S1. Bootstrap the billing service
As a platform engineer, I want a Spring Boot skeleton with CI, config and health checks so that the module can be built and deployed independently.
- Given the repo is cloned, when CI runs, then build, tests and health endpoint pass.

### S2. Preserve GET /api/invoices/{id}
As an API consumer, I want `GET /api/invoices/{id}` to behave as it does today so that existing clients keep working.
- Given the legacy behavior in `get` (src/main/java/com/acme/retail/billing/InvoiceController.java:11), when the same request is sent, then status, body and side effects match.
- TODO: add business rules and error cases found while reading the handler.

### S3. Define data ownership for INVOICES, ORDERS, CUSTOMERS
As a data owner, I want clear ownership and an access path for these tables so that the service does not depend on a shared database.
- Given the tables used by this module, when other modules need the data, then they go through an API or event rather than direct SQL.

### S4. Consume `order.placed` (jms)
As an integration owner, I want the consumer behavior for `order.placed` preserved so that downstream systems are unaffected.
- Source: src/main/java/com/acme/retail/billing/BillingService.java:15. TODO: capture message schema, ordering and retry expectations.

### S5. Publish `invoice.created` (jms)
As an integration owner, I want the producer behavior for `invoice.created` preserved so that downstream systems are unaffected.
- Source: src/main/java/com/acme/retail/billing/BillingService.java:18. TODO: capture message schema, ordering and retry expectations.

## Epic: Re-platform customer as a Spring Boot microservice

### S1. Bootstrap the customer service
As a platform engineer, I want a Spring Boot skeleton with CI, config and health checks so that the module can be built and deployed independently.
- Given the repo is cloned, when CI runs, then build, tests and health endpoint pass.

### S2. Preserve GET /api/customers/{id}
As an API consumer, I want `GET /api/customers/{id}` to behave as it does today so that existing clients keep working.
- Given the legacy behavior in `get` (src/main/java/com/acme/retail/customer/CustomerController.java:11), when the same request is sent, then status, body and side effects match.
- TODO: add business rules and error cases found while reading the handler.

### S3. Preserve POST /api/customers
As an API consumer, I want `POST /api/customers` to behave as it does today so that existing clients keep working.
- Given the legacy behavior in `create` (src/main/java/com/acme/retail/customer/CustomerController.java:16), when the same request is sent, then status, body and side effects match.
- TODO: add business rules and error cases found while reading the handler.

### S4. Define data ownership for CUSTOMERS, sp_credit_check, customers, invoices
As a data owner, I want clear ownership and an access path for these tables so that the service does not depend on a shared database.
- Given the tables used by this module, when other modules need the data, then they go through an API or event rather than direct SQL.
- TODO: port or replace stored procedure `sp_credit_check` (called at src/main/java/com/acme/retail/customer/CustomerDao.java:14). It is defined at src/main/resources/db/procedures.sql:3, reads customers, invoices, writes customers.

## Epic: Re-platform inventory as a Spring Boot microservice

### S1. Bootstrap the inventory service
As a platform engineer, I want a Spring Boot skeleton with CI, config and health checks so that the module can be built and deployed independently.
- Given the repo is cloned, when CI runs, then build, tests and health endpoint pass.

### S2. Preserve GET /api/stock/{sku}
As an API consumer, I want `GET /api/stock/{sku}` to behave as it does today so that existing clients keep working.
- Given the legacy behavior in `get` (src/main/java/com/acme/retail/inventory/InventoryController.java:11), when the same request is sent, then status, body and side effects match.
- TODO: add business rules and error cases found while reading the handler.

### S3. Define data ownership for STOCK_ITEMS, sp_reserve_stock, ORDER_LINES, order_lines, stock_items
As a data owner, I want clear ownership and an access path for these tables so that the service does not depend on a shared database.
- Given the tables used by this module, when other modules need the data, then they go through an API or event rather than direct SQL.
- TODO: port or replace stored procedure `sp_reserve_stock` (called at src/main/java/com/acme/retail/inventory/InventoryDao.java:9). It is defined at src/main/resources/db/procedures.sql:18, reads order_lines, writes stock_items.

### S4. Consume `order.cancelled` (jms)
As an integration owner, I want the consumer behavior for `order.cancelled` preserved so that downstream systems are unaffected.
- Source: src/main/java/com/acme/retail/inventory/InventoryService.java:17. TODO: capture message schema, ordering and retry expectations.

## Epic: Re-platform order as a Spring Boot microservice

### S1. Bootstrap the order service
As a platform engineer, I want a Spring Boot skeleton with CI, config and health checks so that the module can be built and deployed independently.
- Given the repo is cloned, when CI runs, then build, tests and health endpoint pass.

### S2. Preserve GET /api/orders/{id}
As an API consumer, I want `GET /api/orders/{id}` to behave as it does today so that existing clients keep working.
- Given the legacy behavior in `get` (src/main/java/com/acme/retail/order/OrderController.java:11), when the same request is sent, then status, body and side effects match.
- TODO: add business rules and error cases found while reading the handler.

### S3. Preserve POST /api/orders
As an API consumer, I want `POST /api/orders` to behave as it does today so that existing clients keep working.
- Given the legacy behavior in `place` (src/main/java/com/acme/retail/order/OrderController.java:14), when the same request is sent, then status, body and side effects match.
- TODO: add business rules and error cases found while reading the handler.

### S4. Preserve PUT /api/orders/{id}/cancel
As an API consumer, I want `PUT /api/orders/{id}/cancel` to behave as it does today so that existing clients keep working.
- Given the legacy behavior in `cancel` (src/main/java/com/acme/retail/order/OrderController.java:17), when the same request is sent, then status, body and side effects match.
- TODO: add business rules and error cases found while reading the handler.

### S5. Define data ownership for ORDERS, CUSTOMERS, ORDER_LINES
As a data owner, I want clear ownership and an access path for these tables so that the service does not depend on a shared database.
- Given the tables used by this module, when other modules need the data, then they go through an API or event rather than direct SQL.

### S6. Publish `order.placed` (jms)
As an integration owner, I want the producer behavior for `order.placed` preserved so that downstream systems are unaffected.
- Source: src/main/java/com/acme/retail/order/OrderService.java:34. TODO: capture message schema, ordering and retry expectations.

### S7. Publish `order.cancelled` (jms)
As an integration owner, I want the producer behavior for `order.cancelled` preserved so that downstream systems are unaffected.
- Source: src/main/java/com/acme/retail/order/OrderService.java:40. TODO: capture message schema, ordering and retry expectations.

## Epic: Re-platform report as a Spring Boot microservice

### S1. Bootstrap the report service
As a platform engineer, I want a Spring Boot skeleton with CI, config and health checks so that the module can be built and deployed independently.
- Given the repo is cloned, when CI runs, then build, tests and health endpoint pass.

### S2. Define data ownership for ORDERS, CUSTOMERS, INVOICES, SHIPMENTS
As a data owner, I want clear ownership and an access path for these tables so that the service does not depend on a shared database.
- Given the tables used by this module, when other modules need the data, then they go through an API or event rather than direct SQL.

## Epic: Re-platform shipping as a Spring Boot microservice

### S1. Bootstrap the shipping service
As a platform engineer, I want a Spring Boot skeleton with CI, config and health checks so that the module can be built and deployed independently.
- Given the repo is cloned, when CI runs, then build, tests and health endpoint pass.

### S2. Preserve GET /api/shipments/{id}
As an API consumer, I want `GET /api/shipments/{id}` to behave as it does today so that existing clients keep working.
- Given the legacy behavior in `get` (src/main/java/com/acme/retail/shipping/ShipmentController.java:11), when the same request is sent, then status, body and side effects match.
- TODO: add business rules and error cases found while reading the handler.

### S3. Define data ownership for SHIPMENTS, ORDERS
As a data owner, I want clear ownership and an access path for these tables so that the service does not depend on a shared database.
- Given the tables used by this module, when other modules need the data, then they go through an API or event rather than direct SQL.

### S4. Consume `invoice.created` (jms)
As an integration owner, I want the consumer behavior for `invoice.created` preserved so that downstream systems are unaffected.
- Source: src/main/java/com/acme/retail/shipping/ShippingService.java:15. TODO: capture message schema, ordering and retry expectations.

