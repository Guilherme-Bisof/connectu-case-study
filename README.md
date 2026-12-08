# ConnectU | Technical Case Study

**Professional and academic networking platform**

ConnectU is an independent software product designed to connect students, recruiters and career opportunities. It brings professional profiles, recruitment workflows, project showcases and real-time messaging into a single application.

This repository documents the engineering behind the product. The application source code is maintained separately in a private repository.

## Core capabilities

| Area | Implemented functionality |
| --- | --- |
| Identity | Authentication and role-based access control |
| Profiles | Professional and academic profiles, skills and projects |
| Recruitment | Job posting management, candidate matching and applications |
| Networking | Feed, discovery and project showcases |
| Messaging | Real-time conversations with participant-based authorization |
| Career development | Course suggestions |

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Backend | Node.js, Express, REST APIs |
| Data | PostgreSQL, Prisma ORM |
| Security | JWT, role-based access control |
| Real-time communication | Socket.IO |
| Infrastructure | Vercel, Render, Neon, Cloudinary |
| Engineering workflow | Git, GitHub, automated tests, migrations |

## Architecture overview

```mermaid
flowchart TD
    U[Student or recruiter] --> F[Next.js frontend]
    F -->|HTTP / REST| B[Express backend]
    F <-->|Real-time events| S[Socket.IO]
    S --- B
    B --> P[Prisma ORM]
    P --> D[(PostgreSQL)]
    B --> M[Media storage]
```

The diagram represents the logical architecture rather than a complete deployment topology. The backend centralizes business rules and access decisions, while the frontend handles presentation and interaction.

## Selected engineering challenges

### Consistent candidate matching

The matching calculation was centralized in the backend to eliminate inconsistent results between interfaces. Applications are protected against duplicate submissions.

### Authorization across communication channels

Messaging authorization was revised to enforce conversation membership across HTTP requests and real-time communication. Access to job-specific matching information is limited by the relevant permissions.

### Unified project management

Profile projects and project showcases were consolidated into a shared project entity. Publishing a project is optional, and removing its feed publication does not delete the underlying project.

## Quality and validation

Development includes automated backend and frontend tests, database migrations, build and lint checks, and targeted regression testing. See the testing strategy for the scope of these checks and the distinction between historical validation and current release evidence.

## Technical documentation

| Document | Contents |
| --- | --- |
| [Architecture](docs/architecture.md) | Application boundaries, data flow and infrastructure |
| [Business rules](docs/business-rules.md) | Recruitment, permissions, messaging and project lifecycle |
| [Technical decisions](docs/technical-decisions.md) | Selected engineering problems, decisions and trade-offs |
| [Testing strategy](docs/testing-strategy.md) | Test coverage goals, regression scenarios and evidence |

## Demonstration

Screenshots and public demonstrations are not included in this initial documentation release. Any future screenshots will use synthetic or anonymized data and exclude sensitive information.

## Running the application

This is a documentation-only repository. It does not contain the private application source code, environment configuration or a runnable build. The Markdown documents and diagrams can be viewed directly on GitHub.

## Project status

ConnectU is in active development. This case study describes selected implemented functionality and historical engineering work; it is not a certification of production readiness, security or scalability.

## Author

**Guilherme Bisof** | Software Developer, focused on backend engineering

[GitHub](https://github.com/Guilherme-Bisof) · [LinkedIn](https://www.linkedin.com/in/guilhermebisof/) · [Portfolio](https://guilhermebisof.site/)
