# legacy-shop

A small legacy retail monolith, written as a realistic test subject for [legacy-codebase-navigator](https://github.com/raj-mad/legacy-codebase-navigator), an MCP server that analyzes legacy codebases and drafts microservice architecture, requirements and stories.

It is not a real product. It has the problems that make real monoliths hard to split:

- one shared database, with billing updating the customers table directly
- stored procedures called from Java (`sp_credit_check`, `sp_reserve_stock`), with their SQL in `src/main/resources/db`
- JMS messaging between areas
- services calling each other directly (orders call customers and inventory)
- a shared base entity used everywhere
- a nightly report that reads the tables of four other areas

## What the pull request shows

The first pull request on this repository adds `docs/modernization/`, produced by running the navigator on this code:

| File | Content |
|---|---|
| `ARCHITECTURE.md` | The current structure and a suggested target architecture as diagrams, with data ownership, communication and migration order suggestions |
| `REQUIREMENTS.md` and `requirements/` | Draft requirements with `file:line` citations, per module, ready for Confluence or Word |
| `STORIES.md` and `stories/` | Draft stories with acceptance criteria skeletons |
| `jira-stories.csv` | One epic per module and one story per item, for Jira CSV import |

That is the intended workflow: run the navigator on a legacy repository, review the generated architecture, requirements and stories as a pull request next to the code, then import the stories into the backlog.

## Layout

```
src/main/java/com/acme/retail/
  common/     shared base entity and date helper
  customer/   customers, credit check
  order/      orders and order lines, orchestrates the others
  inventory/  stock and reservations
  billing/    invoices, updates customer balances
  shipping/   shipments
  report/     nightly report
src/main/resources/db/
  schema.sql        tables, keys and indexes
  procedures.sql    sp_credit_check and sp_reserve_stock
```

The code is illustrative and does not build as a Maven project.
