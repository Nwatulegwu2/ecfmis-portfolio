# ECFMIS Backend Design

## Technology

The server-side application is built with Python, Django, Django REST Framework and PostgreSQL. It exposes REST API endpoints consumed by the React/TypeScript frontend.

## Responsibilities

The backend is responsible for:

1. Receiving and validating requests from the frontend.
2. Applying application and financial business rules.
3. Reading and writing application records through Django's database layer.
4. Enforcing authentication and role-based permissions.
5. Returning structured API responses for workflows, reports and dashboards.

## Functional areas

The backend includes workflows relating to:

- Church and finance records
- Income and expenses
- General ledger
- Bank reconciliation
- Departmental finance and distributions
- Budgeting and financial reporting
- Weekly financial entry workflows
- Notifications and administration
- Subscription-related functionality

These are functional areas of an evolving application. Their presence should not be interpreted as a claim that every workflow is complete or production-hardened.

## Authentication and access control

The project uses token-based authentication and protected application routes. Backend permissions are important because frontend route protection alone is not a security boundary.

Role-based access is designed around different responsibilities of church finance and administrative users. Access should be tested at the API level as well as through the user interface.

## Engineering approach

Development has involved work across API endpoints, data models, serializers, business logic and frontend integration. Testing, direct API checks, database inspection and error investigation are used to verify changes.

AI coding assistants have supported code exploration and debugging, but generated suggestions are reviewed and tested rather than treated as automatically correct.

## Further work

Ongoing priorities include continued testing of role and permission boundaries, financial edge cases, API response performance, deployment reliability and pilot readiness.
