---
project_outline: "[[00-project/01-project-outline]]"
---

<!-- @slide Title -->

<!-- 5xl -->
# Player Feedback Data Warehouse

*Initial technical proposal and semester-2 implementation plan*

Author: Nyamryenchin Tuvshin  
Neptun: A0PYWU  
Supervisor: Anett LENART  
Project ID: 2026-LA-03

---

<!-- @slide Specification summary -->

## Specification summary

- Integrate Steam reviews and YouTube comments for CS2, Cyberpunk 2077 and GTA V.
- Preserve source data and load metadata in a staging layer.
- Clean and integrate data into a dimensional warehouse.
- Support incremental loading and several hundred thousand records.
- Implement at least 10 analytical SQL queries and measure optimization of at least 5.

<!-- @note -->
> The system is intended for technical users. A complex web interface, BI dashboard and mandatory AI sentiment analysis are outside the initial scope.

---

<!-- @slide User journeys -->

## Main user journeys and requirements

<!-- @columns 2 4 -->

### Data engineer

- Run extraction scripts.
- Inspect staging records and load logs.
- Run transformations and warehouse loading.
- Investigate failures and retry safely.

<!-- @col-break -->

### Analyst / researcher

- Connect to the warehouse using SQL.
- Compare games, sources, dates and languages.
- Analyze available evaluation characteristics.
- Inspect query performance.

<!-- @columns -->

<!-- @note -->
> Key quality requirements are reproducibility, traceability, scalability, secure credential handling and duplicate-free repeated loads.

---

<!-- @slide Technical architecture -->

## Initial technical proposal

### Architecture, stack and extraction

```mermaid
flowchart LR
  S["Steam reviews"] --> P["Python extraction"]
  Y["YouTube Data API"] --> P
  P --> ST["SQL Server staging"]
  ST --> E["Python + T-SQL ETL"]
  E --> W["Dimensional warehouse"]
  W --> Q["Analytical SQL"]
  P --> L["Load log"]
  E --> L
```

- Python: batch extraction, pagination, retries and loading orchestration.
- Microsoft SQL Server and T-SQL: staging, validation, warehouse loading and analytical queries.
- **Steam:** review endpoint with cursor pagination. Extractor written, real-data verification pending.
- **YouTube:** Data API `commentThreads` with page tokens, selected game-related videos. Extraction planned.
- Git and `.env`: version control, with secrets kept outside Git.

<!-- @note -->
> This is a batch-oriented pipeline, not a real-time streaming system. SQL Server is pending supervisor confirmation, and the stack is a proposal, not a claim that all components are implemented. Staging tables: `stg.steam_review` and `stg.load_log` (drafted), `stg.youtube_comment` (planned). Each row keeps source ID, load_id and loaded_at. Unnecessary personal identifiers are excluded. Video selection, API limits and data protection must be documented.

---

<!-- @slide Dimensional model -->

### Proposed dimensional model

```mermaid
flowchart TD
  G["DIM_GAME"] --> F["FACT_FEEDBACK"]
  S["DIM_SOURCE"] --> F
  D["DIM_DATE"] --> F
  L["DIM_LANGUAGE"] --> F
  T["DIM_FEEDBACK_TYPE"] --> F
```

- Grain: one row per unique source review or comment.
- Surrogate keys connect facts to dimensions. Unique business key: `(source_key, source_record_id)`.
- Measures: text length and source-specific engagement metrics. Steam recommendation and playtime are nullable for YouTube.
- **Initial preference: shared fact table**, because both sources represent individual feedback records. Alternative: separate fact tables per source.

<!-- @note -->
> Shared table: simpler cross-source SQL, nullable source-specific fields. Separate tables: fewer nullable fields, but cross-source analysis needs UNION ALL. The final choice will follow a comparison of equivalent queries, execution time, logical reads, storage and query complexity. Feedback type is added explicitly to satisfy the original project brief. Unknown language is an Unknown dimension member unless a reliable detection method is agreed. Missing values are not automatically zero or negative.

---

<!-- @slide Dimensional model constraints -->

### Proposed dimensional model: constraints

| Constraint | Proposed rule |
|---|---|
| `PRIMARY KEY` | Unique surrogate key in every fact and dimension table |
| `FOREIGN KEY` | Fact keys reference existing game, source, date, language and feedback-type dimensions |
| `UNIQUE` | `(source_key, source_record_id)` prevents duplicate feedback; dimension business keys are unique |
| `NOT NULL` | Fact dimension keys and source record ID are mandatory |
| `CHECK` | Text length, likes, replies and playtime cannot be negative when present |

- Use an Unknown dimension member for unavailable language information.
- Keep unavailable source-specific measures `NULL`; do not replace them with zero.

<!-- @note -->
> Constraints enforce data integrity even if a loading script makes a mistake. Uniqueness is on source plus record ID, because IDs can repeat across platforms. Cross-dimension rules, such as Steam records having type Review and YouTube records type Comment, are validated in the ETL, since a row-level CHECK cannot look up other tables. Test by attempting duplicates, invalid foreign keys and negative measures. Exact column names and types will be finalized during implementation.

---

<!-- @slide ETL -->

### ETL, data quality and incremental loading

```mermaid
flowchart LR
  A["Read staged batch"] --> B["Normalize and validate"]
  B --> C["Deduplicate"]
  C --> D["Load dimensions"]
  D --> E["Insert or update facts"]
  E --> F["Commit and checkpoint"]
```

- Convert timestamps to UTC and standardize data types.
- Validate required fields and types, apply documented missing-value and duplicate rules, and log rejected records.
- Insert new records and update changed records using source IDs.
- Track batch ID, time and status in the load log, and keep source/game checkpoints after successful processing.
- Roll back failed warehouse batches, resume safely, and reconcile row counts.

<!-- @note -->
> Use overlapping retrieval windows or periodic refreshes where supported to capture edits and changing engagement counts. Exact checkpoint and deletion policies depend on API capabilities. Re-running a batch must not create duplicates. The first milestone is a small, repeatable end-to-end load, then bounded, paginated batches up to several hundred thousand records. Monitor extracted, inserted, updated and rejected records.

---

<!-- @slide Analysis and testing -->

### Analytical queries and performance validation

- 10 queries: trends, game/source comparison, language distribution, Steam recommendation share, activity peaks, playtime relationship and growth.
- First optimization candidates: monthly trends, game comparison, language distribution, activity peaks and month-over-month growth.
- Compare baseline and optimized execution plans, elapsed time and logical reads.
- Investigate indexes, columnstore and partitioning where justified.
- Test row reconciliation, uniqueness, null rules, foreign keys and repeated loads.

<!-- @note -->
> Use the same dataset and equivalent query results for before/after comparisons. Positive/negative analysis applies to Steam recommendation data unless a separate YouTube classification method is agreed. Raw source volumes do not represent equivalent platform coverage.

---

<!-- @slide Implementation plan -->

## Semester-2 implementation plan

| Phase | Planned deliverable |
|---|---|
| Weeks 1–2 | Confirm database, verify Steam prototype and staging |
| Weeks 3–4 | Compare dimensional models; build schema and constraints |
| Weeks 5–6 | Implement Steam ETL and incremental loading |
| Weeks 7–8 | Implement YouTube extraction and integrate all games |
| Weeks 9–10 | Expand data volume; test constraints, logging and recovery |
| Weeks 11–12 | Complete 10 analytical queries and optimize 5 |
| Weeks 13–14 | Final testing, reproducibility documentation and presentation |

<!-- @note -->
> Indicative 14-week schedule, subject to the actual semester calendar. API collection may run in parallel with development. The first milestone is a verified end-to-end Steam pipeline.

---

<!-- @slide Risks -->

## Open risks and next steps

| Risk | Mitigation / decision |
|---|---|
| API quotas and unavailable comments | Rate control, resumable extraction and logging |
| Irrelevant or biased YouTube coverage | Document video selection and coverage |
| Missing language or sentiment labels | Unknown language; clarify evaluation scope |
| Changed or duplicate feedback | Stable source IDs, refresh strategy and tests |
| Insufficient volume or slow queries | Monitor volume and benchmark at increasing scale |

### Immediate next steps

Confirm SQL Server and evaluation requirements with the supervisor, verify Steam extraction with real data, and build a small end-to-end warehouse prototype.

<!-- @note -->
> Current status: Git and credential handling are done according to the functional specification. Steam extraction and staging code are written but not verified. Remaining components are planned. Review platform terms, retention and data protection before large-scale collection.

---
