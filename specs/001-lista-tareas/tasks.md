# Tasks: Lista de tareas local

**Input**: Design documents from specs/001-lista-tareas/
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: Included per constitution (Jest + React Testing Library, coverage >= 80%).

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: [ID] [P?] [Story] Description

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Initialize Next.js 14 App Router project with TypeScript and Tailwind; generate app/layout.tsx, app/page.tsx, tailwind.config.ts, postcss.config.js, tsconfig.json, package.json
- [ ] T002 Configure Jest + React Testing Library with coverage gate in jest.config.js, jest.setup.ts, and package.json scripts
- [ ] T003 [P] Add environment files .env and .env.example with DATABASE_URL for local SQLite
- [ ] T004 [P] Add ESLint and Prettier configuration in eslint.config.mjs and .prettierrc

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**CRITICAL**: No user story work can begin until this phase is complete

- [ ] T005 Define Prisma Task model in prisma/schema.prisma and create initial migration in prisma/migrations/
- [ ] T006 Create Prisma client wrapper in lib/db.ts and ensure singleton reuse
- [ ] T007 Create validation helpers for Task input in lib/validation.ts (title required, description max length)

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Crear y ver tareas (Priority: P1) MVP

**Goal**: Create tasks with title/optional description and list them in Pending and Completed sections.

**Independent Test**: Create a task via UI, see it in Pending, reload page and see it persisted.

### Tests for User Story 1

- [ ] T008 [P] [US1] Unit test create/list in tests/unit/taskService.test.ts
- [ ] T009 [P] [US1] Integration test GET/POST in tests/integration/tasks-api.test.ts
- [ ] T010 [P] [US1] Render test for TaskList split in tests/unit/TaskList.test.tsx

### Implementation for User Story 1

- [ ] T011 [US1] Implement create/list methods in lib/taskService.ts (uses lib/db.ts, lib/validation.ts)
- [ ] T012 [US1] Implement GET/POST handlers in app/api/tasks/route.ts with validation and error responses
- [ ] T013 [P] [US1] Build TaskForm component in components/TaskForm.tsx
- [ ] T014 [P] [US1] Build TaskItem component in components/TaskItem.tsx
- [ ] T015 [US1] Build TaskList component in components/TaskList.tsx to split pending/completed
- [ ] T016 [US1] Wire UI in app/page.tsx to load tasks and submit new tasks

**Checkpoint**: User Story 1 is fully functional and testable independently

---

## Phase 4: User Story 2 - Completar tareas (Priority: P2)

**Goal**: Mark tasks as completed and move them between sections.

**Independent Test**: Mark a pending task as completed and verify it appears in Completed after reload.

### Tests for User Story 2

- [ ] T017 [P] [US2] Unit test completion toggle in tests/unit/taskService.test.ts
- [ ] T018 [P] [US2] Integration test PATCH in tests/integration/tasks-api.test.ts

### Implementation for User Story 2

- [ ] T019 [US2] Add update status method in lib/taskService.ts
- [ ] T020 [US2] Implement PATCH handler in app/api/tasks/route.ts to update status
- [ ] T021 [US2] Add complete toggle UI and state update in components/TaskItem.tsx and components/TaskList.tsx

**Checkpoint**: User Stories 1 and 2 are independently functional

---

## Phase 5: User Story 3 - Eliminar tareas (Priority: P3)

**Goal**: Remove tasks from either section.

**Independent Test**: Delete a task and verify it no longer appears, then reload and confirm it stays removed.

### Tests for User Story 3

- [ ] T022 [P] [US3] Unit test delete in tests/unit/taskService.test.ts
- [ ] T023 [P] [US3] Integration test DELETE in tests/integration/tasks-api.test.ts

### Implementation for User Story 3

- [ ] T024 [US3] Add delete method in lib/taskService.ts
- [ ] T025 [US3] Implement DELETE handler in app/api/tasks/route.ts
- [ ] T026 [US3] Add delete action in components/TaskItem.tsx and UI state update in components/TaskList.tsx

**Checkpoint**: All user stories are independently functional

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] T027 [P] Add empty-state and error UI in components/TaskList.tsx and app/page.tsx
- [ ] T028 [P] Add a11y attributes for buttons and form inputs in components/TaskForm.tsx and components/TaskItem.tsx
- [ ] T029 Run quickstart smoke test steps and update specs/001-lista-tareas/quickstart.md with any adjustments

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can proceed in parallel after Phase 2
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Starts after Phase 2, no dependency on other stories
- **User Story 2 (P2)**: Starts after Phase 2, depends on US1 API/service patterns
- **User Story 3 (P3)**: Starts after Phase 2, depends on US1 API/service patterns

### Within Each User Story

- Tests before implementation
- Service methods before API handlers
- API handlers before UI wiring

### Parallel Opportunities

- Phase 1 tasks marked [P]
- Phase 2 tasks marked [P]
- Tests within a story marked [P]
- Component tasks in US1 can run in parallel

---

## Parallel Example: User Story 1

```bash
Task: "Unit test create/list in tests/unit/taskService.test.ts"
Task: "Integration test GET/POST in tests/integration/tasks-api.test.ts"
Task: "Render test for TaskList split in tests/unit/TaskList.test.tsx"

Task: "Build TaskForm component in components/TaskForm.tsx"
Task: "Build TaskItem component in components/TaskItem.tsx"
```

---

## Parallel Example: User Story 2

```bash
Task: "Unit test completion toggle in tests/unit/taskService.test.ts"
Task: "Integration test PATCH in tests/integration/tasks-api.test.ts"
```

---

## Parallel Example: User Story 3

```bash
Task: "Unit test delete in tests/unit/taskService.test.ts"
Task: "Integration test DELETE in tests/integration/tasks-api.test.ts"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational
3. Complete Phase 3: User Story 1
4. Validate User Story 1 independently

### Incremental Delivery

1. Setup + Foundational
2. User Story 1 (MVP)
3. User Story 2
4. User Story 3
5. Polish
