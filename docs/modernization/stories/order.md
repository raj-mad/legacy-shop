# Draft stories (refine with business context before backlog entry)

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

