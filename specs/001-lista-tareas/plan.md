# Implementation Plan: Lista de tareas local

**Branch**: `001-fix-invoice-export` | **Date**: 2026-04-29 | **Spec**: specs/001-lista-tareas/spec.md
**Input**: Feature specification from specs/001-lista-tareas/spec.md

**Note**: This plan follows the /speckit.plan workflow.

## Summary

Build a single-user task list that runs in the browser, supports create/complete/delete, and persists locally. Use Next.js 14 (App Router) with strict TypeScript, Prisma, SQLite, and Tailwind; expose CRUD via internal routes or server actions with input validation and tests per constitution.

## Technical Context

**Language/Version**: TypeScript (strict) on Next.js 14 App Router  
**Primary Dependencies**: Next.js 14, React, Prisma ORM, Tailwind CSS, Jest, React Testing Library  
**Storage**: SQLite via Prisma (local file)  
**Testing**: Jest + React Testing Library (coverage >= 80%)  
**Target Platform**: Evergreen browsers with a local Next.js runtime  
**Project Type**: Web application  
**Performance Goals**: Create task < 1s; toggle complete < 2s  
**Constraints**: No external server dependencies; single-user; local persistence  
**Scale/Scope**: Single user, local device; expected small task sets (<10k)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- Stack matches: Next.js 14 App Router, TypeScript strict, Prisma, SQLite, Tailwind.
- Code rules satisfied: no any, typed props, separation of concerns.
- Testing gates: Jest + RTL, coverage >= 80%, unit tests for services and integration for API routes.
- Security: validate inputs at API boundary.

Status: PASS (no violations).

## Project Structure

### Documentation (this feature)

```text
specs/001-lista-tareas/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

```text
app/
├── layout.tsx
├── page.tsx
└── api/
    └── tasks/
        └── route.ts

components/
├── TaskForm.tsx
├── TaskList.tsx
└── TaskItem.tsx

lib/
├── db.ts
├── taskService.ts
└── validation.ts

prisma/
└── schema.prisma

tests/
├── integration/
│   └── tasks-api.test.ts
└── unit/
    └── taskService.test.ts
```

**Structure Decision**: Single Next.js App Router project with server-side data access (Prisma + SQLite) and client UI components. API routes provide a clear boundary for validation and integration tests.

## Complexity Tracking

No constitution violations.
