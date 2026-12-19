# Candidate service boundaries

Grouped by coupling: type dependencies (fields, constructors, inheritance, object creation) and shared tables pull code together. Messaging does not, because a queue is a natural seam. Validate the groups by reading the code.

| Module | Endpoints | Tables/procs | Messaging links |
|---|---|---|---|
| billing | 1 | 3 | 2 |
| customer | 2 | 3 | 0 |
| inventory | 1 | 3 | 1 |
| order | 3 | 3 | 2 |
| report | 0 | 4 | 0 |
| shipping | 1 | 2 | 1 |

## Modules

### order
- Types (5): Order, OrderController, OrderDao, OrderLine, OrderService
- Tables placed here: `order_lines`, `orders`
- Cohesion: 67% of coupling weight stays inside the module

### billing
- Types (4): BillingService, Invoice, InvoiceController, InvoiceDao
- Tables placed here: `invoices`
- Cohesion: 75% of coupling weight stays inside the module

### customer
- Types (4): Customer, CustomerController, CustomerDao, CustomerService
- Tables placed here: `customers`, `sp_credit_check`
- Cohesion: 65% of coupling weight stays inside the module

### inventory
- Types (4): InventoryController, InventoryDao, InventoryService, StockItem
- Tables placed here: `sp_reserve_stock`, `stock_items`
- Cohesion: 74% of coupling weight stays inside the module

### shipping
- Types (4): Shipment, ShipmentController, ShipmentDao, ShippingService
- Tables placed here: `shipments`
- Cohesion: 88% of coupling weight stays inside the module

### report
- Types (2): NightlyReport, ReportDao
- Tables placed here: none
- Cohesion: 43% of coupling weight stays inside the module

## Shared tables

Tables touched from more than one module. Each needs an owner and an API or event for the others.

- `customers` (placed in customer):
  - billing, write: src/main/java/com/acme/retail/billing/InvoiceDao.java:12
  - customer, unknown: src/main/java/com/acme/retail/customer/Customer.java:5
  - customer, read: src/main/java/com/acme/retail/customer/CustomerDao.java:5
  - customer, write: src/main/java/com/acme/retail/customer/CustomerDao.java:9
  - order, read: src/main/java/com/acme/retail/order/OrderDao.java:5
  - report, read: src/main/java/com/acme/retail/report/ReportDao.java:5
  - customer, read via sp_credit_check: src/main/java/com/acme/retail/customer/CustomerDao.java:14
  - customer, write via sp_credit_check: src/main/java/com/acme/retail/customer/CustomerDao.java:14
- `orders` (placed in order):
  - billing, read: src/main/java/com/acme/retail/billing/InvoiceDao.java:9
  - order, unknown: src/main/java/com/acme/retail/order/Order.java:5
  - order, read: src/main/java/com/acme/retail/order/OrderDao.java:5
  - order, write: src/main/java/com/acme/retail/order/OrderDao.java:14
  - order, write: src/main/java/com/acme/retail/order/OrderDao.java:19
  - report, read: src/main/java/com/acme/retail/report/ReportDao.java:5
  - shipping, read: src/main/java/com/acme/retail/shipping/ShipmentDao.java:9
- `invoices` (placed in billing):
  - billing, unknown: src/main/java/com/acme/retail/billing/Invoice.java:5
  - billing, read: src/main/java/com/acme/retail/billing/InvoiceDao.java:5
  - billing, write: src/main/java/com/acme/retail/billing/InvoiceDao.java:10
  - report, read: src/main/java/com/acme/retail/report/ReportDao.java:5
  - customer, read via sp_credit_check: src/main/java/com/acme/retail/customer/CustomerDao.java:14
- `order_lines` (placed in order):
  - inventory, read: src/main/java/com/acme/retail/inventory/InventoryDao.java:13
  - order, write: src/main/java/com/acme/retail/order/OrderDao.java:15
  - order, unknown: src/main/java/com/acme/retail/order/OrderLine.java:5
  - inventory, read via sp_reserve_stock: src/main/java/com/acme/retail/inventory/InventoryDao.java:9
- `shipments` (placed in shipping):
  - report, read: src/main/java/com/acme/retail/report/ReportDao.java:5
  - shipping, unknown: src/main/java/com/acme/retail/shipping/Shipment.java:5
  - shipping, read: src/main/java/com/acme/retail/shipping/ShipmentDao.java:5
  - shipping, write: src/main/java/com/acme/retail/shipping/ShipmentDao.java:10

## Shared base types

Types extended or implemented by many others. Their inheritance links were ignored when grouping, so they do not glue modules together. Each module will need its own copy or a small shared library.

- `BaseEntity`: 6 subtypes in billing, customer, inventory, order, shipping

## Dependencies between modules

- order -> customer (weight 4): OrderService -> CustomerService
- order -> inventory (weight 4): OrderService -> InventoryService

## Foreign keys across modules

Keys from a table in one module to a table placed in another. Each needs a decision before the tables can live in separate databases.

- `invoices.customer_id` -> `customers` (billing -> customer): src/main/resources/db/schema.sql:35
- `invoices.order_id` -> `orders` (billing -> order): src/main/resources/db/schema.sql:35
- `order_lines.sku` -> `stock_items` (order -> inventory): src/main/resources/db/schema.sql:25
- `orders.customer_id` -> `customers` (order -> customer): src/main/resources/db/schema.sql:17
- `shipments.order_id` -> `orders` (shipping -> order): src/main/resources/db/schema.sql:45

## Messaging seams

- `invoice.created` (jms): billing publishes, shipping consumes
- `order.placed` (jms): order publishes, billing consumes
- `order.cancelled` (jms): order publishes, inventory consumes

