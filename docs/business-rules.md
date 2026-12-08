# Business Rules

[Back to case study](../README.md)

This document describes selected behavior from the development history. It is a domain-level summary, not an exhaustive specification or a complete authorization matrix.

## Recruitment and applications

- Students and recruiters have distinct permissions according to their roles.
- Candidate matching uses candidate information and job requirements through a backend calculation.
- Interfaces consume a common matching result rather than independently computing their own scores.
- Duplicate applications by the same candidate for the same job are prevented.
- Internship discovery includes eligibility-related filtering. The full eligibility policy is not reproduced here.

```mermaid
flowchart TD
    A[Student discovers opportunity] --> B[Review job and matching information]
    B --> C[Submit application]
    C --> D{Backend checks application rules}
    D -->|Valid| E[Persist application]
    D -->|Not valid| F[Reject request]
```

## Messaging

- Conversation access is limited to authorized participants.
- Authorization is applied to HTTP operations and real-time socket communication.
- Job-specific matching information is available only when the applicable permission checks allow it.
- Interface restrictions complement backend authorization and are not a substitute for it.

## Projects and showcases

- A project is managed as a shared entity between the profile and project showcase.
- Publishing a project to the feed is optional.
- Changes to the underlying project are reflected in its associated views.
- Removing the feed publication preserves the project itself.

```mermaid
flowchart LR
    P[Project] --> PROFILE[Professional profile]
    P --> SHOWCASE[Project showcase]
    P -. Optional publication .-> FEED[Feed]
```

## Scope

Exact matching weights, private schema details and internal permission implementation are intentionally excluded. Rules that have not been independently revalidated should not be treated as guarantees about the current deployed version.
