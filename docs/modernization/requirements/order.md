# Draft requirements (generated from static analysis)

## Module: order

Components: Order (entity), OrderController (controller), OrderLine (entity), OrderService (service)

### Functional (API)
- REQ-ORDER-001: The service shall expose `GET /api/orders/{id}` (handler `get`). Source: src/main/java/com/acme/retail/order/OrderController.java:11
- REQ-ORDER-002: The service shall expose `POST /api/orders` (handler `place`). Source: src/main/java/com/acme/retail/order/OrderController.java:14
- REQ-ORDER-003: The service shall expose `PUT /api/orders/{id}/cancel` (handler `cancel`). Source: src/main/java/com/acme/retail/order/OrderController.java:17

### Data
- REQ-ORDER-004: The service shall own the persisted entity/table `ORDERS`. Source: src/main/java/com/acme/retail/order/Order.java:5
- REQ-ORDER-005: The service shall read from `ORDERS`. Source: src/main/java/com/acme/retail/order/OrderDao.java:5
- REQ-ORDER-006: The service shall read from `CUSTOMERS`. Source: src/main/java/com/acme/retail/order/OrderDao.java:5
- REQ-ORDER-007: The service shall write to `ORDERS`. Source: src/main/java/com/acme/retail/order/OrderDao.java:14
- REQ-ORDER-008: The service shall write to `ORDER_LINES`. Source: src/main/java/com/acme/retail/order/OrderDao.java:15
- REQ-ORDER-009: The service shall write to `ORDERS`. Source: src/main/java/com/acme/retail/order/OrderDao.java:19
- REQ-ORDER-010: The service shall own the persisted entity/table `ORDER_LINES`. Source: src/main/java/com/acme/retail/order/OrderLine.java:5

### Integration (messaging)
- REQ-ORDER-011: The service shall publish to jms destination `order.placed`. Source: src/main/java/com/acme/retail/order/OrderService.java:34
- REQ-ORDER-012: The service shall publish to jms destination `order.cancelled`. Source: src/main/java/com/acme/retail/order/OrderService.java:40

### Open questions
- Business rules, validations and error handling are not extracted by the scanner. Read the handlers and services above and add them.
- Confirm which tables are shared with other modules before assigning data ownership.

