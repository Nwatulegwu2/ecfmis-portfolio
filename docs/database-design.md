# ECFMIS Database Design Approach

## Database technology

ECFMIS uses PostgreSQL as its relational database and Django's ORM to interact with persisted application data.

## Data domains

At a conceptual level, the application stores information across related domains such as:

- Church and organisational records
- Users and access-related records
- Financial transactions, including income and expenses
- Ledger records
- Bank reconciliation records
- Budgets and departmental finance records
- Weekly entry and reporting data
- Subscription and administrative records

This is a domain-level overview, not a complete schema or entity-relationship specification. Detailed table definitions and real records are intentionally not published in this portfolio.

## Data integrity considerations

Financial applications need careful handling of record relationships and calculations. Development considerations include:

- Validating required fields and acceptable values
- Maintaining consistent relationships between financial records
- Applying financial rules in the backend
- Checking that reports and summaries agree with underlying records
- Using database migrations to evolve the schema
- Verifying database state after deployment or migration work

## Migration experience: Render PostgreSQL to Neon

A significant database engineering task was moving the project's PostgreSQL database from Render to Neon.

The work included:

1. Creating a PostgreSQL backup from the source environment.
2. Verifying that the backup could be inspected.
3. Restoring the backup into the Neon database.
4. Checking restored tables and representative records.
5. Reviewing Django migration state.
6. Running Django system and database checks.

## Security and privacy

This public portfolio does not contain database dumps, credentials, connection strings, environment files, real church financial records or personally identifiable records. Production credentials and environment-specific settings must remain outside version control.
