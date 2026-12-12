# VeriShift AI — Data Migration Validation & Reconciliation Platform

<img width="1774" height="887" alt="image" src="https://github.com/user-attachments/assets/4235d407-428c-4d65-9bbf-aebe7952cb49" />

## Product Concept, Architecture, MVP Scope, and Development Roadmap

**Confirmed product name:** VeriShift AI  
**Confirmed product name:** VeriShift AI  
**Tagline:** Intelligent Data Migration. Verified Results.  
**Product category:** Data migration validation, data reconciliation, and AI-assisted data quality  
**Initial use case:** Legacy RDBMS-to-Snowflake migration validation  
**Status:** Product concept / MVP planning  
**Document purpose:** Preserve the idea and use it as the starting point for future architecture and implementation discussions.

---

## 1. Executive Summary

Build an AI-powered data migration validation platform inspired by tools such as iCEDQ. The platform connects to multiple source and target databases, discovers schemas and tables, suggests source-to-target mappings, compares data using deterministic validation logic, and generates clear reconciliation reports.

A key initial use case is validating migrations from legacy databases such as Oracle, SQL Server, Teradata, DB2, and PostgreSQL into Snowflake.

The product should answer questions such as:

- Did all source records arrive in Snowflake?
- Are the source and target tables structurally compatible?
- Which source columns map to which target columns?
- Which records match, are missing, are extra, or contain different values?
- Which columns have the most mismatches?
- Can the system show a safe sample of mismatched records?
- What are the likely causes of the differences?
- Can a user request a comparison in natural language?

**Core design principle:** The comparison engine must make match/mismatch decisions deterministically using SQL and Python. AI should assist with mapping, rule suggestions, explanations, and reporting—not invent or decide the underlying validation results.

---

## 2. Product Vision and Positioning

### Product positioning

**AI-Powered Data Migration Validation & Reconciliation Platform**

The product is more than a simple database comparison script. It should provide a repeatable workflow for migration teams, data engineers, QA teams, and data platform teams.

### Potential differentiators

1. AI-assisted schema and column mapping across heterogeneous databases.
2. Snowflake-focused migration validation.
3. Automated generation of comparison configurations and validation rules.
4. Explainable mismatch investigation.
5. Natural-language interaction for initiating and understanding comparisons.
6. Agentic workflows with human approval and auditability.
7. Reusable migration test cases and reports across projects.

Existing data-quality and reconciliation platforms already address parts of this problem. The product must differentiate through usability, AI-assisted configuration, explainability, and practical Snowflake migration workflows.

---

## 3. High-Level Architecture

```text
+------------------------+        +------------------------+
| Legacy Source Database |        | Snowflake Target       |
| Oracle                 |        | Target database        |
| SQL Server             |        | Target schemas         |
| Teradata               |        | Migrated tables        |
| DB2 / PostgreSQL       |        |                        |
+-----------+------------+        +------------+-----------+
            |                                  |
            +----------------+-----------------+
                             |
                  Database Connectivity Layer
                             |
                   Metadata Discovery Service
                             |
                AI-Assisted Schema/Column Mapping
                             |
                 Human Review / Mapping Approval
                             |
                  Deterministic Comparison Engine
                             |
             +---------------+----------------+
             |               |                |
          Row Counts      Key Matching     Column Values
             |               |                |
             +---------------+----------------+
                             |
               Mismatch Analysis and Profiling
                             |
                 AI Explanation / Report Assistant
                             |
             +---------------+----------------+
             |               |                |
          Dashboard       Excel Report      PDF / HTML
```

### Main components

- **Frontend:** Project setup, connection configuration, mapping review, comparison execution, dashboards, and report downloads.
- **Backend API:** Authentication, project management, connection management, comparison orchestration, and report APIs.
- **Connector layer:** Database-specific connection and metadata adapters.
- **Metadata service:** Reads schemas, tables, columns, data types, keys, constraints, and optional descriptions.
- **Mapping service:** Suggests source-target table and column relationships.
- **Comparison engine:** Performs deterministic counts, key checks, row-level comparisons, hashes, and aggregates.
- **AI assistant:** Explains results, suggests mappings and rules, and answers questions about completed runs.
- **Reporting service:** Produces HTML, Excel, and PDF reports.
- **Metadata repository:** Stores projects, connections metadata, mapping decisions, comparison configurations, run history, and results.

---

## 4. Example: Oracle-to-Snowflake Comparison

Suppose a company migrates an Oracle `CUSTOMERS` table into Snowflake.

### Oracle source

| CUSTOMER_ID | CUSTOMER_NAME | CITY | CREDIT_LIMIT |
|---:|---|---|---:|
| 101 | John Smith | Atlanta | 5000 |
| 102 | David Lee | Dallas | 7000 |
| 103 | Mary Jones | Chicago | 9000 |

### Snowflake target

| CUSTOMER_ID | CUSTOMER_NAME | CITY | CREDIT_LIMIT |
|---:|---|---|---:|
| 101 | John Smith | Atlanta | 5000 |
| 102 | David Lee | Dallas | 7500 |
| 103 | Mary Jones | Chicago | 9000 |

### Illustrative reconciliation result

| Metric | Result |
|---|---:|
| Source rows | 3 |
| Target rows | 3 |
| Matching rows | 2 |
| Rows with value mismatches | 1 |
| Missing target keys | 0 |
| Extra target keys | 0 |

### Column-level result

| Column | Result |
|---|---|
| CUSTOMER_ID | Match |
| CUSTOMER_NAME | Match |
| CITY | Match |
| CREDIT_LIMIT | Mismatch |

### Mismatch sample

| Primary key | Column | Oracle source | Snowflake target |
|---:|---|---:|---:|
| 102 | CREDIT_LIMIT | 7000 | 7500 |

The report should explain that `CUSTOMER_ID = 102` has a `CREDIT_LIMIT` difference of 500 and recommend checking transformation logic, rounding, source-to-target mapping, or source/target data timing.

This is an illustrative example, not a live database comparison.

---

## 5. Core Product Modules

| Module | Responsibilities |
|---|---|
| 1. Database connectivity | Connect to multiple source and target databases; test connections; manage credentials securely |
| 2. Metadata discovery | Discover databases, schemas, tables, columns, types, keys, constraints, and row-count estimates |
| 3. AI schema mapping | Suggest matching tables and columns using names, descriptions, types, sample profiles, and relationships |
| 4. Comparison configuration | Define keys, column mappings, exclusions, transformations, tolerances, filters, and comparison scope |
| 5. Reconciliation engine | Compare counts, keys, values, aggregates, duplicates, and checksums |
| 6. Mismatch analysis | Identify missing, extra, duplicate, and changed records; provide controlled samples |
| 7. AI analysis assistant | Explain mismatches, suggest possible causes, and answer questions about results |
| 8. Reporting | Generate dashboards and downloadable HTML, Excel, and PDF reports |
| 9. Governance and operations | Manage users, permissions, audit logs, execution history, schedules, and approvals |

---

## 6. AI-Assisted Schema and Column Mapping

Source and target column names may differ after migration.

| Source column | Target column | AI suggestion |
|---|---|---|
| CUST_ID | CUSTOMER_ID | Likely match |
| CUST_NM | CUSTOMER_NAME | Likely match |
| CR_LMT | CREDIT_LIMIT | Likely match |
| DOB | DATE_OF_BIRTH | Likely match |

### Mapping signals

AI-assisted mapping can use:

- Column names and abbreviations.
- Table names and descriptions.
- Data types, precision, and scale.
- Nullability and key status.
- Business glossary definitions.
- Relationships and foreign keys.
- Carefully selected, masked sample values.
- Existing mappings from previously validated migration projects.

### Mapping workflow

1. Discover source and target metadata.
2. Generate candidate table and column matches.
3. Calculate a confidence score using explainable signals.
4. Present suggested mappings to the user.
5. Require approval for uncertain or high-impact mappings.
6. Save approved mappings as reusable project configuration.
7. Run validation only against an approved comparison configuration.

AI suggestions must never silently change the comparison definition.

---

## 7. Deterministic Data Comparison Engine

This is the most important technical component.

### Validation layer 1: Table-level checks

- Table exists in source and target.
- Source and target row counts.
- Count differences and percentages.
- Optional filtered counts for a migration batch or date range.

### Validation layer 2: Schema-level checks

- Column names and mapped names.
- Data types.
- String lengths.
- Numeric precision and scale.
- Nullability.
- Primary and foreign keys.
- Default values and relevant constraints.

### Validation layer 3: Key-level checks

Using primary keys or configured business keys:

- Keys present in source but missing in target.
- Keys present in target but missing in source.
- Duplicate keys in source.
- Duplicate keys in target.
- Null key values.
- Composite key matching.

Tables without reliable keys need a configurable fallback strategy, such as composite business keys or normalized row fingerprints. The tool should clearly label the limitations of fallback matching.

### Validation layer 4: Column-level checks

For each matched key:

- Compare mapped column values.
- Identify exact matches and mismatches.
- Handle null-to-null, null-to-value, and value-to-null.
- Apply approved transformations or tolerances.
- Report mismatch counts and percentages per column.

### Validation layer 5: Hash/checksum validation

- Normalize values consistently.
- Generate row-level hashes where appropriate.
- Compare partition-level or chunk-level checksums.
- Use hashes to narrow down areas requiring detailed comparison.
- Do not treat a hash-only result as a complete explanation of mismatches.

### Validation layer 6: Detailed mismatch samples

- Retrieve a limited number of mismatched records.
- Show source and target values side by side.
- Include primary/business key and column name.
- Mask sensitive fields.
- Apply user permissions and sample limits.

---

## 8. Illustrative SQL Comparison Pattern

A full outer join can identify missing keys and value differences when both databases are accessible through a supported query mechanism or when equivalent queries are executed separately and results are reconciled.

```sql
SELECT
    s.CUSTOMER_ID,
    s.CREDIT_LIMIT AS SOURCE_VALUE,
    t.CREDIT_LIMIT AS TARGET_VALUE
FROM SOURCE_CUSTOMERS s
FULL OUTER JOIN TARGET_CUSTOMERS t
    ON s.CUSTOMER_ID = t.CUSTOMER_ID
WHERE
       s.CUSTOMER_ID IS NULL
    OR t.CUSTOMER_ID IS NULL
    OR s.CREDIT_LIMIT <> t.CREDIT_LIMIT
    OR (s.CREDIT_LIMIT IS NULL AND t.CREDIT_LIMIT IS NOT NULL)
    OR (s.CREDIT_LIMIT IS NOT NULL AND t.CREDIT_LIMIT IS NULL);
```

This is a conceptual SQL pattern. In a real implementation, source and target queries may execute independently because the databases may not share a query engine. The application can reconcile key/value result sets, or use database-native federation where approved.

### Production comparison concerns

The engine must explicitly handle:

- Decimal precision and rounding.
- Timestamp and timezone conversion.
- Date/time precision differences.
- Case sensitivity and collation.
- Trailing spaces and string normalization.
- Null semantics.
- Floating-point tolerances.
- Character encoding.
- Binary and semi-structured data.
- Approved source-to-target transformation rules.
- Source and target snapshot consistency.

For large tables, push computation down to the databases, process by partition or key ranges, and avoid pulling entire datasets into application memory.

---

## 9. AI and Agentic AI Capabilities

AI should improve configuration and investigation while deterministic logic remains responsible for validation.

### AI features

1. **AI schema matching:** Suggest equivalent tables and columns even when names differ.
2. **AI transformation analysis:** Explain likely reasons for mismatches based on metadata, approved rules, and comparison evidence.
3. **Natural-language rule creation:** Convert business instructions into a proposed comparison configuration.
4. **AI report assistant:** Answer questions such as “Which tables have the highest mismatch percentage?”
5. **Migration recommendations:** Suggest additional validation rules based on schema and data profiles.
6. **Report summarization:** Summarize validation status, exceptions, and investigation priorities.

### Example natural-language request

> Compare Oracle CUSTOMER and Snowflake CUSTOMER_DIM using CUSTOMER_ID as the key. Ignore audit columns and show 20 mismatched records.

### Proposed workflow

1. Parse the request.
2. Identify source and target connections.
3. Discover relevant table metadata.
4. Suggest column mappings and excluded audit columns.
5. Display the comparison configuration for approval.
6. Execute deterministic validation.
7. Retrieve permitted mismatch samples.
8. Generate a report.
9. Use AI to explain the actual measured results.

### Example AI-generated explanation

“99.8% of the compared records match. The remaining differences are concentrated in CREDIT_LIMIT and DATE_OF_BIRTH. Three source records are missing from the target. Review the relevant transformation rules and migration batch.”

Only generate statements supported by actual comparison results. Include links or identifiers to the underlying run and evidence.

---

## 10. Recommended Technology Stack

| Layer | Recommended technology |
|---|---|
| Backend API | Python + FastAPI |
| Database abstraction | SQLAlchemy where supported |
| Oracle connector | `oracledb` |
| SQL Server connector | `pyodbc` or an appropriate SQL Server driver |
| PostgreSQL connector | `psycopg` |
| Teradata connector | Teradata Python driver |
| Snowflake connector | `snowflake-connector-python` |
| Metadata repository | PostgreSQL |
| Comparison engine | Python + database-side SQL execution |
| AI / LLM | Enterprise-approved LLM provider |
| Agent orchestration | LangGraph |
| MCP server/client | FastMCP or official MCP SDK |
| Frontend | React |
| Reporting | Pandas, Excel generation, HTML, PDF |
| Deployment | Docker; Azure or AWS |
| Observability | Structured logs, metrics, tracing, audit records |

Connector licensing, driver compatibility, and supported database versions should be verified before selecting the production connector for each platform.

### Architectural recommendation

Execute counts, filters, aggregates, and comparison preparation inside the databases whenever possible. Transfer only the necessary keys, hashes, aggregates, and approved mismatch samples to the application.

---

## 11. Enterprise Requirements

These requirements should be part of the design, even if some are implemented after the MVP.

- Secure credential storage using a secrets manager.
- Encryption in transit and at rest.
- Role-based access control.
- Least-privilege database accounts.
- Read-only access by default.
- PII detection and masking.
- No unrestricted production data sent to external LLMs.
- Audit trail for connections, mappings, approvals, and executions.
- Configurable sample limits.
- Query timeouts and workload controls.
- Restartable and resumable jobs.
- Incremental and scheduled validation.
- Source/target snapshot or batch consistency strategy.
- Multi-project and multi-customer isolation.
- Human approval for AI-generated mappings and rules.
- Reproducible reports linked to a specific comparison run.

---

## 12. Development Roadmap

### Phase 1 — Core reconciliation MVP

- Oracle and Snowflake connections.
- Connection testing.
- Schema and table discovery.
- Manual source-to-target table and column mapping.
- Primary-key-based comparison.
- Row counts and missing/extra key detection.
- Column-level mismatch detection.
- Sample mismatch report.
- Basic HTML or Excel output.

**MVP success criterion:** A user can configure one Oracle table and one Snowflake table, compare them using a key, and receive a trustworthy report.

### Phase 2 — Advanced validation

- Composite keys.
- Duplicate detection.
- Tables without primary keys.
- Hash-based comparison.
- Partitioned and chunked execution.
- Incremental comparison.
- Data type and value normalization.
- Configurable transformation rules.
- Better large-table performance.

### Phase 3 — GenAI integration

- AI table and column mapping suggestions.
- Mapping confidence and explanations.
- Natural-language comparison requests.
- AI-generated validation rule proposals.
- Mismatch explanations.
- AI report assistant.

### Phase 4 — Agentic capabilities

- LangGraph workflow orchestration.
- MCP tools for metadata discovery and comparison execution.
- Approval gates for sensitive actions.
- Scheduled migration validation.
- Automated report generation.
- Controlled investigation workflows.

### Phase 5 — Enterprise readiness and expansion

- SQL Server, Teradata, PostgreSQL, DB2, and additional connectors.
- Multi-project and multi-customer support.
- RBAC, audit, secrets management, and governance.
- Docker deployment and CI/CD.
- Monitoring, alerting, and operational dashboards.
- Reusable migration templates.

---

## 13. Suggested Initial Product Screens

1. **Login / Workspace:** Users, projects, and permissions.
2. **Project Setup:** Name the migration project and select source/target platforms.
3. **Connection Manager:** Configure and test database connections.
4. **Schema Explorer:** Browse schemas, tables, columns, and keys.
5. **Mapping Studio:** Review AI-suggested table and column mappings.
6. **Comparison Setup:** Select keys, filters, exclusions, tolerances, and rules.
7. **Execution Monitor:** View progress, status, timings, and errors.
8. **Reconciliation Dashboard:** View table-level and column-level results.
9. **Mismatch Explorer:** Inspect missing, extra, duplicate, and changed records.
10. **AI Investigation Assistant:** Ask questions about a completed run.
11. **Report Center:** Download HTML, Excel, and PDF reports.
12. **Audit / Run History:** Review prior configurations, approvals, and executions.

---

## 14. Suggested Initial Repository Structure

```text
verishift-ai/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── connectors/
│   │   │   ├── base.py
│   │   │   ├── oracle.py
│   │   │   └── snowflake.py
│   │   ├── metadata/
│   │   ├── mapping/
│   │   ├── comparison/
│   │   │   ├── row_count.py
│   │   │   ├── key_validation.py
│   │   │   ├── column_comparison.py
│   │   │   ├── checksum.py
│   │   │   └── normalization.py
│   │   ├── reporting/
│   │   ├── ai/
│   │   ├── agents/
│   │   └── main.py
│   ├── tests/
│   └── requirements.txt
├── frontend/
│   └── ...
├── docs/
│   ├── architecture.md
│   ├── comparison-rules.md
│   └── security.md
├── docker/
├── .env.example
├── README.md
└── docker-compose.yml
```

This is a suggested starting structure, not a finalized codebase.

---

## 15. Suggested Metadata Repository Entities

A PostgreSQL metadata repository could initially contain:

| Entity | Purpose |
|---|---|
| `projects` | Migration projects and workspace details |
| `connections` | Connection metadata; secrets should be stored in a secrets manager, not plaintext |
| `schemas` | Discovered source and target schemas |
| `tables` | Discovered tables and table metadata |
| `columns` | Column metadata, types, nullability, and key information |
| `table_mappings` | Source-to-target table mapping decisions |
| `column_mappings` | Source-to-target column mappings and approval status |
| `comparison_configs` | Keys, filters, exclusions, tolerances, and rules |
| `comparison_runs` | Run status, timestamps, metrics, and execution metadata |
| `table_results` | Table-level reconciliation summaries |
| `column_results` | Column-level match and mismatch statistics |
| `mismatch_samples` | Masked, limited sample evidence |
| `audit_events` | User actions, approvals, and execution events |

---

## 16. Product Decisions to Finalize

Use these as the initial product requirements.

| Decision | Recommended starting point |
|---|---|
| First database pair | Oracle → Snowflake |
| Later connectors | SQL Server, Teradata, PostgreSQL, DB2 |
| Initial comparison scope | One table at a time, with an architecture that supports schema-wide runs later |
| Initial key strategy | Primary key, then approved composite/business key |
| Initial report | Interactive dashboard + Excel |
| AI role | Mapping suggestions, rule proposals, explanations, natural-language reporting |
| Validation authority | Deterministic SQL/Python engine |
| Deployment | Local Docker development, then cloud-ready architecture |
| Security default | Read-only database access, secrets manager, masked samples |

---

## 17. Interview and Portfolio Value

This project can demonstrate a combination of enterprise data engineering and modern GenAI skills:

- Multi-database connectivity and metadata discovery.
- Oracle/Teradata/SQL Server to Snowflake migration knowledge.
- Python backend engineering and FastAPI.
- Data reconciliation, profiling, and quality engineering.
- SQL optimization and large-table processing.
- Snowflake architecture and migration validation.
- LLM-assisted schema matching and explainability.
- LangGraph orchestration and MCP integration.
- Security, governance, observability, and production design.

### Portfolio project description

“Designed an AI-assisted data migration validation platform that connects legacy relational databases to Snowflake, discovers schemas, recommends source-to-target mappings, and performs deterministic key-based and column-level reconciliation. The platform generates detailed mismatch reports and uses GenAI to explain discrepancies and assist migration teams with investigation.”

Do not claim production deployment, performance figures, or customer adoption until those have actually been achieved.

---

## 18. Next Steps for Future Work

Recommended implementation sequence:

1. Finalize MVP requirements and Oracle-to-Snowflake use cases.
2. Design connector interfaces and secure connection management.
3. Implement metadata discovery for Oracle and Snowflake.
4. Build a deterministic comparison engine for one table.
5. Add missing/extra key and column mismatch detection.
6. Generate a reproducible Excel/HTML report.
7. Build a simple React dashboard.
8. Add AI-assisted mapping and mismatch explanations.
9. Add LangGraph and MCP only after the core comparison workflow is reliable.
10. Expand to more database connectors and enterprise governance.

**Important:** Preserve this document as the product's baseline specification. Future changes should update the MVP scope, architecture, implementation status, and decisions rather than restarting the design from scratch.
