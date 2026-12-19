# Draft requirements (generated from static analysis)

## Module: billing

Components: BillingService (service), Invoice (entity), InvoiceController (controller)

### Functional (API)
- REQ-BILLIN-001: The service shall expose `GET /api/invoices/{id}` (handler `get`). Source: src/main/java/com/acme/retail/billing/InvoiceController.java:11

### Data
- REQ-BILLIN-002: The service shall own the persisted entity/table `INVOICES`. Source: src/main/java/com/acme/retail/billing/Invoice.java:5
- REQ-BILLIN-003: The service shall read from `INVOICES`. Source: src/main/java/com/acme/retail/billing/InvoiceDao.java:5
- REQ-BILLIN-004: The service shall read from `ORDERS`. Source: src/main/java/com/acme/retail/billing/InvoiceDao.java:9
- REQ-BILLIN-005: The service shall write to `INVOICES`. Source: src/main/java/com/acme/retail/billing/InvoiceDao.java:10
- REQ-BILLIN-006: The service shall write to `CUSTOMERS`. Source: src/main/java/com/acme/retail/billing/InvoiceDao.java:12

### Integration (messaging)
- REQ-BILLIN-007: The service shall consume from jms destination `order.placed`. Source: src/main/java/com/acme/retail/billing/BillingService.java:15
- REQ-BILLIN-008: The service shall publish to jms destination `invoice.created`. Source: src/main/java/com/acme/retail/billing/BillingService.java:18

### Open questions
- Business rules, validations and error handling are not extracted by the scanner. Read the handlers and services above and add them.
- Confirm which tables are shared with other modules before assigning data ownership.

## Module: customer

Components: Customer (entity), CustomerController (controller), CustomerService (service)

### Functional (API)
- REQ-CUSTOM-001: The service shall expose `GET /api/customers/{id}` (handler `get`). Source: src/main/java/com/acme/retail/customer/CustomerController.java:11
- REQ-CUSTOM-002: The service shall expose `POST /api/customers` (handler `create`). Source: src/main/java/com/acme/retail/customer/CustomerController.java:16

### Data
- REQ-CUSTOM-003: The service shall own the persisted entity/table `CUSTOMERS`. Source: src/main/java/com/acme/retail/customer/Customer.java:5
- REQ-CUSTOM-004: The service shall read from `CUSTOMERS`. Source: src/main/java/com/acme/retail/customer/CustomerDao.java:5
- REQ-CUSTOM-005: The service shall write to `CUSTOMERS`. Source: src/main/java/com/acme/retail/customer/CustomerDao.java:9
- REQ-CUSTOM-006: The service shall invoke stored procedure `sp_credit_check` (defined at src/main/resources/db/procedures.sql:3). Source: src/main/java/com/acme/retail/customer/CustomerDao.java:14
- REQ-CUSTOM-007: The service shall read from `customers` through `sp_credit_check`. Source: src/main/java/com/acme/retail/customer/CustomerDao.java:14
- REQ-CUSTOM-008: The service shall read from `invoices` through `sp_credit_check`. Source: src/main/java/com/acme/retail/customer/CustomerDao.java:14
- REQ-CUSTOM-009: The service shall write to `customers` through `sp_credit_check`. Source: src/main/java/com/acme/retail/customer/CustomerDao.java:14

### Open questions
- Business rules, validations and error handling are not extracted by the scanner. Read the handlers and services above and add them.
- Confirm which tables are shared with other modules before assigning data ownership.

## Module: inventory

Components: InventoryController (controller), InventoryService (service), StockItem (entity)

### Functional (API)
- REQ-INVENT-001: The service shall expose `GET /api/stock/{sku}` (handler `get`). Source: src/main/java/com/acme/retail/inventory/InventoryController.java:11

### Data
- REQ-INVENT-002: The service shall read from `STOCK_ITEMS`. Source: src/main/java/com/acme/retail/inventory/InventoryDao.java:5
- REQ-INVENT-003: The service shall invoke stored procedure `sp_reserve_stock` (defined at src/main/resources/db/procedures.sql:18). Source: src/main/java/com/acme/retail/inventory/InventoryDao.java:9
- REQ-INVENT-004: The service shall read from `STOCK_ITEMS`. Source: src/main/java/com/acme/retail/inventory/InventoryDao.java:13
- REQ-INVENT-005: The service shall read from `ORDER_LINES`. Source: src/main/java/com/acme/retail/inventory/InventoryDao.java:13
- REQ-INVENT-006: The service shall own the persisted entity/table `STOCK_ITEMS`. Source: src/main/java/com/acme/retail/inventory/StockItem.java:5
- REQ-INVENT-007: The service shall read from `order_lines` through `sp_reserve_stock`. Source: src/main/java/com/acme/retail/inventory/InventoryDao.java:9
- REQ-INVENT-008: The service shall write to `stock_items` through `sp_reserve_stock`. Source: src/main/java/com/acme/retail/inventory/InventoryDao.java:9

### Integration (messaging)
- REQ-INVENT-009: The service shall consume from jms destination `order.cancelled`. Source: src/main/java/com/acme/retail/inventory/InventoryService.java:17

### Open questions
- Business rules, validations and error handling are not extracted by the scanner. Read the handlers and services above and add them.
- Confirm which tables are shared with other modules before assigning data ownership.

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

## Module: report

Components: NightlyReport (other)

### Data
- REQ-REPORT-001: The service shall read from `ORDERS`. Source: src/main/java/com/acme/retail/report/ReportDao.java:5
- REQ-REPORT-002: The service shall read from `CUSTOMERS`. Source: src/main/java/com/acme/retail/report/ReportDao.java:5
- REQ-REPORT-003: The service shall read from `INVOICES`. Source: src/main/java/com/acme/retail/report/ReportDao.java:5
- REQ-REPORT-004: The service shall read from `SHIPMENTS`. Source: src/main/java/com/acme/retail/report/ReportDao.java:5

### Open questions
- Business rules, validations and error handling are not extracted by the scanner. Read the handlers and services above and add them.
- Confirm which tables are shared with other modules before assigning data ownership.

## Module: shipping

Components: Shipment (entity), ShipmentController (controller), ShippingService (service)

### Functional (API)
- REQ-SHIPPI-001: The service shall expose `GET /api/shipments/{id}` (handler `get`). Source: src/main/java/com/acme/retail/shipping/ShipmentController.java:11

### Data
- REQ-SHIPPI-002: The service shall own the persisted entity/table `SHIPMENTS`. Source: src/main/java/com/acme/retail/shipping/Shipment.java:5
- REQ-SHIPPI-003: The service shall read from `SHIPMENTS`. Source: src/main/java/com/acme/retail/shipping/ShipmentDao.java:5
- REQ-SHIPPI-004: The service shall read from `ORDERS`. Source: src/main/java/com/acme/retail/shipping/ShipmentDao.java:9
- REQ-SHIPPI-005: The service shall write to `SHIPMENTS`. Source: src/main/java/com/acme/retail/shipping/ShipmentDao.java:10

### Integration (messaging)
- REQ-SHIPPI-006: The service shall consume from jms destination `invoice.created`. Source: src/main/java/com/acme/retail/shipping/ShippingService.java:15

### Open questions
- Business rules, validations and error handling are not extracted by the scanner. Read the handlers and services above and add them.
- Confirm which tables are shared with other modules before assigning data ownership.

