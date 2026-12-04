# ECFMIS System Architecture

## Overview

ECFMIS uses a client–server architecture. A browser-based React application communicates with a Django REST Framework backend, which applies application rules and reads from or writes to a PostgreSQL database.

## Main components

### Frontend
The frontend uses React, TypeScript, JavaScript and Vite. It provides the user-facing finance and administration screens, handles navigation and sends requests to the backend API.

### Backend API
The backend uses Python, Django and Django REST Framework. It exposes REST endpoints, validates incoming data, applies business rules and returns responses to the frontend.

### Database
PostgreSQL stores the application's structured records. Django's ORM is used by the application to work with persisted data.

### Hosting
The project has been deployed using Render and uses Neon as its PostgreSQL database service. Environment-specific configuration is kept outside source control.

## Request flow

```mermaid
sequenceDiagram
    actor User
    participant UI as React / TypeScript
    participant API as Django REST API
    participant DB as PostgreSQL
    User->>UI: Open a finance screen
    UI->>API: Send authenticated API request
    API->>API: Validate request and permissions
    API->>DB: Read or update records
    DB-->>API: Return database result
    API-->>UI: Return structured response
    UI-->>User: Display result
```

## Design considerations

- Keep user-interface concerns separate from server-side business rules.
- Validate data at the API boundary.
- Enforce permissions on the backend rather than relying only on hidden frontend controls.
- Use a relational database for structured financial records and relationships.
- Keep credentials and deployment configuration out of committed source files.
- Test financial calculations and reports for consistency.

## Current status

The application is deployed and undergoing further development, and is being prepared for pilot adoption. This is a high-level architecture description; it intentionally excludes private implementation details and infrastructure secrets.
