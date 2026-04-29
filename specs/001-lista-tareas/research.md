# Research

## Decision: Interpret "local database" as local SQLite file via Prisma

- **Decision**: Persist tasks in a local SQLite file accessed by Prisma on the Next.js runtime.
- **Rationale**: The constitution mandates Prisma + SQLite. This keeps persistence local to the device while avoiding external services.
- **Alternatives considered**: IndexedDB or LocalStorage (rejected because Prisma + SQLite are required by constitution).

## Decision: Use internal API routes for CRUD

- **Decision**: Expose create/read/update/delete via Next.js App Router API routes.
- **Rationale**: Provides a clear validation boundary and supports integration tests required by the constitution.
- **Alternatives considered**: Client-only state with direct storage access (rejected because we need validation and testable API routes).

## Decision: "No server dependencies" means no external backend

- **Decision**: Run the app locally with no external services; the Next.js runtime and SQLite file live on the same machine.
- **Rationale**: Satisfies the requirement of no external server dependencies while honoring the mandated stack.
- **Alternatives considered**: Hosted backend (rejected as it violates the no-server-dependency intent).
