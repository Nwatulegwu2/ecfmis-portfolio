# ECFMIS — Selected Technical Challenges

This document records three engineering areas encountered during development. It focuses on the problem-solving process and avoids claiming outcomes that have not been measured or verified.

## 1. PostgreSQL database migration

### Context
The application database was hosted on Render. A change in the database hosting arrangement required moving PostgreSQL data to Neon while preserving application records and the ability to operate.

### Work undertaken
- Prepared a PostgreSQL backup from the source environment.
- Checked that the backup was readable and contained table data.
- Restored the backup into the Neon PostgreSQL database.
- Verified the presence of restored tables and representative records.
- Reviewed Django migration history and pending migration operations.
- Ran Django system and database checks.

### What this demonstrates
Practical experience with PostgreSQL backup and restore workflows, database configuration, Django migration state and post-migration validation.

## 2. Dashboard response-time investigation

### Context
The dashboard was returning successfully but taking too long to load. The visible delay needed to be separated into frontend/network waiting and backend/database execution.

### Investigation
- Measured the dashboard API request duration.
- Recorded the number of database queries.
- Measured cumulative database execution time.
- Identified expensive query patterns for further inspection.
- Compared financial calculation outputs before and after proposed query changes.

One recorded diagnostic run returned HTTP 200, took approximately 26.16 seconds overall and reported approximately 26.03 seconds of cumulative database execution across 86 queries. These figures describe that diagnostic run, not a current service-level guarantee.

### Current position
The investigation identified database execution as a major contributor to the observed delay. Performance work is ongoing. This portfolio does not claim a final resolution or a quantified speed improvement.

### What this demonstrates
A measurement-led approach to debugging, use of backend instrumentation and attention to preserving financial output correctness while investigating performance.

## 3. Financial workflow consistency

### Context
Financial records, ledger activity, departmental figures, reconciliation and dashboard summaries need to remain consistent. Optimising or changing calculation logic must not silently alter financial results.

### Work undertaken
The development process has included comparing original and revised calculation outputs for church-position and departmental figures, checking API results and investigating how records feed into reports.

### What this demonstrates
Careful treatment of financial business rules, regression checking and validating outputs rather than relying only on whether code executes successfully.

## Lessons applied

- Back up and verify data before database changes.
- Validate application state after migrations.
- Measure performance before deciding where to optimise.
- Compare financial outputs when changing calculation logic.
- Treat permissions and financial data integrity as core application requirements.
- Be transparent about what is deployed, what is still being developed and what has not yet been proven.
