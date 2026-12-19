# Database schema

Read from SQL files: 6 tables, 2 procedures, 0 functions, 0 triggers, 0 views. Parsed from the DDL text, not from a live database.

## Tables

### customers
- Defined at src/main/resources/db/schema.sql:3
- Columns: id NUMBER(10) PK, name VARCHAR2(100) not null, credit_limit NUMBER(12,2), balance NUMBER(12,2)
- Primary key: id
- Referenced by: orders(customer_id), invoices(customer_id)
- Placed in module: customer
- Used by code in: billing, customer, order, report

### stock_items
- Defined at src/main/resources/db/schema.sql:11
- Columns: sku VARCHAR2(30) PK, on_hand NUMBER(10)
- Primary key: sku
- Referenced by: order_lines(sku)
- Placed in module: inventory
- Used by code in: inventory

### orders
- Defined at src/main/resources/db/schema.sql:17
- Columns: id NUMBER(10) PK, customer_id NUMBER(10) not null, status VARCHAR2(20) not null
- Primary key: id
- References `customers` through customer_id (fk_orders_customer)
- Referenced by: order_lines(order_id), invoices(order_id), shipments(order_id)
- Index ix_orders_customer on customer_id
- Placed in module: order
- Used by code in: billing, order, report, shipping

### order_lines
- Defined at src/main/resources/db/schema.sql:25
- Columns: id NUMBER(10) PK, order_id NUMBER(10) not null, sku VARCHAR2(30) not null, quantity NUMBER(10) not null
- Primary key: id
- References `orders` through order_id (fk_lines_order)
- References `stock_items` through sku (fk_lines_stock)
- Placed in module: order
- Used by code in: inventory, order

### invoices
- Defined at src/main/resources/db/schema.sql:35
- Columns: id NUMBER(10) PK, order_id NUMBER(10) not null, customer_id NUMBER(10) not null, amount NUMBER(12,2) not null
- Primary key: id
- References `orders` through order_id (fk_invoices_order)
- References `customers` through customer_id (fk_invoices_customer)
- Placed in module: billing
- Used by code in: billing, customer, report

### shipments
- Defined at src/main/resources/db/schema.sql:45
- Columns: id NUMBER(10) PK, order_id NUMBER(10) not null, carrier VARCHAR2(40)
- Primary key: id
- References `orders` through order_id (fk_shipments_order)
- Placed in module: shipping
- Used by code in: report, shipping

## Routines, views and triggers

### sp_credit_check (procedure)
- Defined at src/main/resources/db/procedures.sql:3
- Reads: customers, invoices
- Writes: customers
- Called from code: src/main/java/com/acme/retail/customer/CustomerDao.java:14

### sp_reserve_stock (procedure)
- Defined at src/main/resources/db/procedures.sql:18
- Reads: order_lines
- Writes: stock_items
- Called from code: src/main/java/com/acme/retail/inventory/InventoryDao.java:9

## Tables the code never touches

None. Every table is reached by code or a routine.

## Foreign keys across modules

- `invoices.customer_id` -> `customers` (billing -> customer)
- `invoices.order_id` -> `orders` (billing -> order)
- `order_lines.sku` -> `stock_items` (order -> inventory)
- `orders.customer_id` -> `customers` (order -> customer)
- `shipments.order_id` -> `orders` (shipping -> order)

