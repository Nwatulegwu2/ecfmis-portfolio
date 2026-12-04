# ECFMIS Portfolio

**Enterprise Church Financial Management Information System**

ECFMIS is a personal software project led by Victor Nwatulegwu. It is a church financial management web application being developed to organise finance workflows such as transaction recording, ledger management, reconciliation, budgeting and reporting.

This repository is a **public technical portfolio**. It documents the project's architecture, engineering decisions and development experience. It is separate from the private application source repository.

## Project at a glance

| Item | Details |
|---|---|
| Role | Principal Developer |
| Project type | Personal software project |
| Status | Deployed; active development; preparing for pilot adoption |
| Backend | Python, Django, Django REST Framework |
| Frontend | React, TypeScript, JavaScript, Vite |
| Database | PostgreSQL |
| API style | REST |
| Hosting used during development | Render and Neon PostgreSQL |

## What the application is designed to support

- Recording and organising income and expenditure
- General ledger and financial records
- Bank reconciliation workflows
- Budget management
- Departmental financial management
- Financial reports and dashboards
- Opening-balance and fund-management workflows
- Authentication and role-based access
- Audit and administrative functions

The application is under active development. The list describes project capabilities and development scope; it is not a claim that every workflow is complete or that the system has been adopted at production scale.

## High-level architecture

The system uses a web frontend connected to a Django REST API, with PostgreSQL as its relational data store.

```mermaid
flowchart TB
    U[Church finance user] --> FE[React + TypeScript frontend]
    FE -->|HTTPS / REST requests| API[Django REST Framework API]
    API --> DJ[Django application logic]
    DJ --> DB[(PostgreSQL)]
```

See [System Architecture](docs/system-architecture.md) for more detail.

## Engineering work

As principal developer, I have worked on application planning, data modelling, backend endpoints, frontend interfaces, financial business rules, API integration, authentication and role-based access, database administration, testing, debugging and deployment.

Selected engineering investigations are documented here:

- [Backend Design](docs/backend-design.md)
- [Database Design](docs/database-design.md)
- [API Overview](docs/api-overview.md)
- [Technical Challenges](docs/technical-challenges.md)

## Technology and AI-assisted development transparency

ChatGPT, Claude and Gemini have been used as development assistants for requirement breakdown, code exploration, implementation support, debugging and technical investigation. These tools supported my development process; **ECFMIS does not currently claim to include integrated AI or machine-learning features**. I do not present this project as evidence of implementing LLM APIs, RAG systems, trained ML models or autonomous agents.

## Project status and scope

ECFMIS is deployed and undergoing further development, with pilot adoption being prepared. This portfolio does not claim a completed production rollout or large-scale customer adoption.

## Source code and privacy

The application source repository is maintained privately. This public repository contains portfolio documentation only. It must not contain application secrets, environment files, private source code, real church financial records, personal data or credentials.

## About the developer

**Victor Nwatulegwu**  
[LinkedIn profile](https://www.linkedin.com/in/nwatulegwu-victor-b81892207)  
[Private application repository](https://github.com/Nwatulegwu2/ecfmis) (access restricted)

---

*This portfolio is a work in progress. Documentation will be expanded as the application and its supporting evidence are reviewed.*
