# Architecture

[Back to case study](../README.md)

## Overview

ConnectU separates the user interface, application backend and relational persistence. HTTP APIs support application operations, while Socket.IO supports real-time conversations. The diagram is conceptual and intentionally omits private infrastructure details.

```mermaid
flowchart LR
    A[Students and recruiters] --> UI[React / Next.js]
    UI --> API[Express REST API]
    UI <-->|Real-time| RT[Socket.IO]
    API --> RULES[Business rules and authorization]
    RT --> RULES
    RULES --> ORM[Prisma]
    ORM --> DB[(PostgreSQL)]
    RULES --> MEDIA[Media storage]
```

## Application boundaries

| Boundary | Responsibility |
| --- | --- |
| Frontend | Views, user interaction, presentation state and API consumption |
| HTTP backend | Request handling, authorization and business operations |
| Real-time backend | Conversation events and participant authorization |
| Persistence | Relational entities, relationships and schema migrations |
| Media | Storage of application media through a dedicated service |

The system uses JWT-based authentication and role-based access control. Authorization must also be evaluated for the particular resource involved; a role alone does not establish permission to access every conversation or job-related detail.

## Domain overview

The following diagram shows selected conceptual relationships, not an exact copy of the Prisma schema or database constraints.

```mermaid
erDiagram
    STUDENT ||--o{ APPLICATION : submits
    JOB ||--o{ APPLICATION : receives
    RECRUITER ||--o{ JOB : manages
    STUDENT ||--o{ PROJECT : owns
    PROJECT ||--o| PUBLICATION : may_have
    CONVERSATION ||--o{ MESSAGE : contains
```

## Infrastructure

The project has used Vercel for frontend hosting, Render for backend hosting, Neon for PostgreSQL and Cloudinary for media storage. This list describes the development and hosting stack, not a verified snapshot of the current production deployment.

## Architectural evolution

The original implementation used PHP and MySQL. The application later evolved toward a React/Next.js frontend and an Express backend backed by PostgreSQL and Prisma. This evolution introduced clearer separation between presentation, backend operations and data persistence.

## Boundaries and limitations

No private API endpoints, infrastructure addresses, credentials, deployment configuration, internal identifiers or database exports are published here. Horizontal scaling, performance targets, availability guarantees and production load behavior are not claimed without evidence.
