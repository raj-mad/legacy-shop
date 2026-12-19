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

