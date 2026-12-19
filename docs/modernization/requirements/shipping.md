# Draft requirements (generated from static analysis)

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

