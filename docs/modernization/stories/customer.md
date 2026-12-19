# Draft stories (refine with business context before backlog entry)

## Epic: Re-platform customer as a Spring Boot microservice

### S1. Bootstrap the customer service
As a platform engineer, I want a Spring Boot skeleton with CI, config and health checks so that the module can be built and deployed independently.
- Given the repo is cloned, when CI runs, then build, tests and health endpoint pass.

### S2. Preserve GET /api/customers/{id}
As an API consumer, I want `GET /api/customers/{id}` to behave as it does today so that existing clients keep working.
- Given the legacy behavior in `get` (src/main/java/com/acme/retail/customer/CustomerController.java:11), when the same request is sent, then status, body and side effects match.
- TODO: add business rules and error cases found while reading the handler.

### S3. Preserve POST /api/customers
As an API consumer, I want `POST /api/customers` to behave as it does today so that existing clients keep working.
- Given the legacy behavior in `create` (src/main/java/com/acme/retail/customer/CustomerController.java:16), when the same request is sent, then status, body and side effects match.
- TODO: add business rules and error cases found while reading the handler.

### S4. Define data ownership for CUSTOMERS, sp_credit_check, customers, invoices
As a data owner, I want clear ownership and an access path for these tables so that the service does not depend on a shared database.
- Given the tables used by this module, when other modules need the data, then they go through an API or event rather than direct SQL.
- TODO: port or replace stored procedure `sp_credit_check` (called at src/main/java/com/acme/retail/customer/CustomerDao.java:14). It is defined at src/main/resources/db/procedures.sql:3, reads customers, invoices, writes customers.

