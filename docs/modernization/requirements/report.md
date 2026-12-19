# Draft requirements (generated from static analysis)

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

