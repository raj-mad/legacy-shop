# Draft stories (refine with business context before backlog entry)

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

