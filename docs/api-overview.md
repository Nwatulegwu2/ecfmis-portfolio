# ECFMIS API Overview

## Purpose

The ECFMIS backend exposes REST API endpoints for the React/TypeScript frontend. The API provides access to application workflows while the Django backend handles validation, business rules, authentication and permissions.

## API areas

| API area | Purpose |
|---|---|
| Authentication | User sign-in and token lifecycle |
| Church and administration | Organisational and administrative records |
| Expenses and income | Financial transaction workflows |
| Ledger | General-ledger records and related views |
| Reconciliation | Bank reconciliation workflows |
| Departments and distributions | Departmental finance and fund allocation |
| Weekly entries | Periodic financial entry workflows |
| Reports and dashboard | Financial summaries and reporting data |
| Notifications | User-facing notification information |
| Subscriptions | Subscription and plan-related management |

This is a functional overview, not a complete endpoint catalogue. Exact request and response schemas are not reproduced here because the application source repository is private and the API is still evolving.

## API design considerations

- Authenticate protected operations.
- Validate request data on the server.
- Enforce role and object-level permissions where required.
- Return predictable response structures and appropriate HTTP status codes.
- Keep financial calculations and authoritative business rules on the backend.
- Test successful requests as well as unauthorised and invalid requests.

## Verification

During development, API behaviour has been checked through application testing, direct endpoint requests, backend logs and database inspection. Dashboard timing work has also included measuring request duration and database query execution.

## Documentation status

A versioned OpenAPI/Swagger specification and a public interactive API reference are not being claimed in this portfolio. They can be added when a reviewed, sanitised API specification is ready for publication.
