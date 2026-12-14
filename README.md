# Hi, I'm Kashyap 👋

**Data Engineer at Parexel** · Data observability, ingestion, and data quality on Azure Databricks

## About me

I work on two things at Parexel right now: helping teams catch data problems earlier with Monte Carlo, and planning the move from Azure Data Factory to Databricks Lakeflow Connect. Before that, I led a change data capture (CDC) migration to Oracle GoldenGate and built reconciliation checks to show where the source and the lakehouse disagreed.

I came to data engineering through two software engineering internships at Fidelity. What I like about this work is that getting data from one place to another is only half the job. The other half is making sure people can trust it when it gets there.

## Experience

### Parexel International · Data Engineer · Feb 2025 to present

- **Ingestion:** Own the cutover plan for moving ingestion from Azure Data Factory to Lakeflow Connect. Built per-source checklists covering permissions, schema and data-type checks, downstream validation, and rollback. Supported the first production cutovers and led two subsequent ones.
- **Observability:** Onboarded three domain teams to Monte Carlo in the first month. Set up integrations with Databricks, Oracle, PostgreSQL, and Azure DevOps. Converted notebook-based checks into custom SQL monitors so teams could act on alerts instead of relying on job pass or fail status.
- **Data quality:** Built a config-driven reconciliation framework that generates type-aware SQL to compare Oracle and Databricks in both directions and logs results to Delta Lake. Added a column-drift check and built a separate Python validator that uses hashes to narrow mismatches from a whole table down to individual cells.
- **CDC:** Led the migration from Striim Cloud to Oracle GoldenGate with support from two engineers. Validated the new pipeline against the existing one before switching over and kept downstream jobs compatible through a planned release.
- **Catalog automation:** Built a PySpark notebook that drafted Databricks catalog descriptions from schema definitions, without sending row data. It generated SQL scripts for domain owners to review before deployment.

### Fidelity Investments · Software Engineer Intern · Jun 2024 to Aug 2024

- Migrated feature flags to LaunchDarkly and ran QA-authored API test cases in Postman.
- Worked with two other interns to clean up records used by a planning assistant and verified the ingested records in Neo4j.

### Fidelity Investments · Full Stack Developer Intern · Jun 2023 to Aug 2023

- Built an Angular and TypeScript service-health dashboard that pulled from existing status APIs and showed internal application health across five environments on one page.

## Projects

- **[Clinical Metrics Orchestrator](https://github.com/notWizzy/clinical-metrics-orchestrator):** Built a Docker Compose pipeline to learn Airflow and dbt. Airflow orchestrates PySpark ingestion into PostgreSQL, then dbt cleans and aggregates the data. I verified the row counts directly in PostgreSQL: 500,515 synthetic patient rows in bronze and 475,305 in silver after deduplication and null filtering.
- **[Errex](https://github.com/notWizzy/errex):** Built a Go CLI called `wtf` that captures a failing command's error output and uses a local model through Ollama to explain what happened, why it happened, and what to try next.
- **[Connect Four AI](https://github.com/notWizzy/connect-four):** Built a Python and Tkinter game that lets you compare Minimax and Alpha-Beta Pruning by changing the search depth and tracking compute time and nodes explored.

## Tech I use

- **Data engineering:** Python, SQL, PySpark, Azure Databricks, Delta Lake, Azure Data Factory, Lakeflow Connect, Oracle GoldenGate, Striim Cloud, Monte Carlo
- **Personal projects:** Airflow, dbt, PostgreSQL, Docker, Go, Ollama
- **Earlier work:** Angular, TypeScript, LaunchDarkly, Postman, Neo4j

## Education

**University of North Carolina at Charlotte** · B.S. Computer Science, Cum Laude · 2024

## Connect

[LinkedIn](https://www.linkedin.com/in/kashyap-patel-318b791a0/) · [GitHub](https://github.com/notWizzy)
