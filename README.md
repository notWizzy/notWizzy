# Hi, I'm Kashyap 👋

**Data Engineer at Parexel** · real-time CDC, data reconciliation, and observability on Azure Databricks

---

### 🙍‍♂️ About me

I'm a Data Engineer at Parexel, working on the pipelines that replicate finance data from Oracle EBS into ADLS Gen2 and Azure Databricks through full loads and real-time CDC. Most of my work is proving that what lands in the lakehouse matches the source: reconciliation across 500+ tables (~6B records across four environments), weekly schema-drift checks, and row-level hash validation when counts look off. I'm also leading Monte Carlo data observability onboarding for domain teams.

I came to data engineering from software engineering through two internships at Fidelity, and I build pipelines the way I learned to build software: modular, tested, and fault-tolerant. I use AI coding agents every day (GitHub Copilot agent mode with Claude and GPT models, plus Databricks Assistant) for code generation, multi-step edits, and code review.

---

### 📌 Experience

**Parexel International** · Data Engineer · Feb 2025 – Present

*Data integrity*
- Prevented silent data loss across 500+ Oracle EBS tables (~6B records, 4 environments) replicated to Azure Databricks via real-time CDC, as primary engineer of a reconciliation framework that caught 10–12 discrepancies weekly under Striim Cloud.
- Designed config-driven reconciliation notebooks that generate each table's comparison SQL (time-window filters, type-aware casting and COALESCE), with retry logic for Oracle TCP timeouts and results logged to a Delta metrics table.
- Extended validation beyond row counts with a Merkle-tree-style Python validator that hashes rows, date-based partitions, and whole tables on shared columns, drilling into only mismatched partitions to pinpoint the exact rows that differ.
- Automated schema-drift detection with a weekly Databricks job that diffs source vs. target DDL per table and logs drift to Delta, catching column drops that CDC silently ignores and critical new columns that need a truncate-and-reload backfill.
- Migrated CDC from Striim Cloud to Oracle GoldenGate as one of 3 engineers, championing strict schema standardization over backward compatibility and coordinating with downstream teams; discrepancies have stayed near zero since.

*Observability*
- Cut incident triage from hours to minutes by leading Monte Carlo onboarding for 3 domain teams in the first month, spanning Databricks, PostgreSQL, Power BI, Azure Data Factory, and Azure DevOps, with anomaly alerts by email.
- Configured table, custom-SQL, and PII monitors across bronze, silver, and gold production layers, rewriting complex Databricks job notebooks as pure-SQL monitors and flagging PII that appears in critical schemas or anywhere it shouldn't be.
- Reduced CDC monitoring latency from minutes to ~20 seconds by automating manual UI checks via the Databricks API.

*Automation*
- Replaced 20,000+ manual metadata operations with an LLM pipeline (PySpark + OpenAI API) that sends only table DDL, never row data, and writes ALTER scripts for domain-owner review; piloted on a few tables first to control cost.
- Designed a Python backfill automation, built with GitHub Copilot, that used the Striim API to create full-load applications, capture SCNs, and add each table to the paused CDC process before resuming it.

**Fidelity Investments** · Software Engineer Intern · Jun 2024 – Aug 2024
- Raised Planning Intelligence Engine accuracy 15% by building data transformation workflows for Neo4j knowledge-graph ingestion, resolving dataset inconsistencies that degraded downstream planning decisions.
- Reduced release risk by migrating legacy feature flags to LaunchDarkly and writing 50+ unit tests plus Postman collections that validated REST and GraphQL APIs prior to deployment.
- Eliminated cross-team release dependencies by decomposing a tightly coupled UI into independently deployable micro-frontends.

**Fidelity Investments** · Full Stack Developer Intern · Jun 2023 – Aug 2023
- Replaced manual service-health outreach with a real-time AngularJS dashboard polling status APIs across 5 environments, catching 3–5 outages daily and cutting detection time from minutes to seconds.

---

### ⭐ Projects

**[Clinical Metrics Orchestrator](https://github.com/notWizzy/clinical-metrics-orchestrator)**: containerized medallion ELT pipeline · `PySpark` `dbt` `Airflow` `PostgreSQL` `Docker`
- Built an end-to-end medallion ELT pipeline over 500K+ synthetic patient records (PySpark ingestion, dbt transformations, Airflow orchestration, all in Docker Compose), completing full refresh cycles in ~20 seconds.
- Removed 25,000+ null and duplicate records (~5% of raw volume) with dbt deduplication and null filters, verifying the drop against deliberately injected flaw rates and checking every table's row count directly in PostgreSQL.

**Errex**: AI-powered terminal debugger · `Go` `Ollama` `LLM Prompt Engineering`
- Built a Go CLI that captures a failing command's output and routes it to a local LLM via Ollama, returning a structured diagnosis and exact remediation commands directly in the terminal.
- Wrote a constrained prompt that enforces a strict three-part diagnostic format, replacing verbose, generic model responses with actionable fixes.
- Structured the code into modular packages for CLI orchestration (Cobra), LLM inference (Ollama HTTP client), and terminal rendering (Lip Gloss), with GitHub Actions CI validating builds on every push.

---

### 🛠️ Tech I use

- **Data:** Apache Spark (PySpark, Spark SQL), Azure Databricks, Delta Lake, ADLS Gen2, Azure Data Factory, CDC (Oracle GoldenGate, Striim Cloud), Apache Airflow, dbt, Monte Carlo
- **Languages:** Python, SQL, Java, JavaScript, TypeScript
- **Databases:** Oracle, PostgreSQL, Neo4j, MongoDB
- **AI:** GitHub Copilot agent mode (Claude, GPT), Databricks Assistant, OpenAI API, Ollama
- **DevOps & tools:** Git, GitHub Actions, Azure DevOps, Docker, Jenkins, Postman, LaunchDarkly, Jira, Confluence
- **Web:** React, AngularJS, Node.js, Express

---

### 🎓 Education

B.S. Computer Science, Cum Laude · University of North Carolina at Charlotte · 2024

---

### 📫 Connect

- 🔗 LinkedIn: https://www.linkedin.com/in/kashyap-patel-318b791a0/
- 🧑‍💻 GitHub: https://github.com/notWizzy
- ✉️ Email: kashyap76315@icloud.com
