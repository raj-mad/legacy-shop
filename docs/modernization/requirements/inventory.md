# Draft requirements (generated from static analysis)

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

