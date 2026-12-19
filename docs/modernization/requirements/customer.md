# Draft requirements (generated from static analysis)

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

