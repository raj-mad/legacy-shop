# Modernization pack

Drafts generated from static analysis by [legacy-codebase-navigator](https://github.com/raj-mad/legacy-codebase-navigator). They describe what the code does today and suggest a way to split it. Verify every statement against the code and the business before it goes on a roadmap.

| File | What it is | Where it goes |
|---|---|---|
| `ARCHITECTURE.md` | Current structure and a suggested target architecture as Mermaid diagrams, with data ownership, communication and migration order suggestions | Keep in the repository. GitHub and GitLab render the diagrams |
| `BOUNDARIES.md` | The module grouping behind the architecture, with shared tables and messaging seams | Keep in the repository |
| `SCHEMA.md` | Tables, keys, and what each stored procedure, view and trigger reads and writes, found in the SQL files | Keep in the repository. Use it to plan data ownership |
| `REQUIREMENTS.md` | Draft requirements with source citations, all modules | Confluence, a Word document, or your requirements tool |
| `requirements/<module>.md` | The same requirements, one file per module | One Confluence page per module |
| `STORIES.md` | Draft stories with acceptance criteria skeletons, all modules | Reference |
| `stories/<module>.md` | The same stories, one file per module | Reference for a module team |
| `jira-stories.csv` | One epic per module and one story per item | Jira CSV import, see below |

Modules found: billing, customer, inventory, order, report, shipping.

## Using the files

- **Jira.** Open Jira settings, choose Import issues from CSV, and upload `jira-stories.csv`. Map Issue Type, Summary, Description, Epic Name, Epic Link and Labels to the fields of the same name. Epics are created first, and each story links to its epic by name.
- **Confluence.** Create a page, choose the Markdown import option, and paste or upload a file from `requirements/`. Mermaid diagrams need a Mermaid macro or an image export.
- **Word.** Convert with pandoc: `pandoc REQUIREMENTS.md -o REQUIREMENTS.docx`.

## Regenerating

Run the `export_modernization_pack` tool again. The files are overwritten with fresh output and nothing outside this folder is touched.
