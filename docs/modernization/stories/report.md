# Draft stories (refine with business context before backlog entry)

## Epic: Re-platform report as a Spring Boot microservice

### S1. Bootstrap the report service
As a platform engineer, I want a Spring Boot skeleton with CI, config and health checks so that the module can be built and deployed independently.
- Given the repo is cloned, when CI runs, then build, tests and health endpoint pass.

### S2. Define data ownership for ORDERS, CUSTOMERS, INVOICES, SHIPMENTS
As a data owner, I want clear ownership and an access path for these tables so that the service does not depend on a shared database.
- Given the tables used by this module, when other modules need the data, then they go through an API or event rather than direct SQL.

