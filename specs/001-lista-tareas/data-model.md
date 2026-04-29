# Data Model

## Entity: Task

Represents a single task item in the list.

### Fields

- **id**: string (unique identifier, e.g., UUID)
- **title**: string (required, trimmed, non-empty)
- **description**: string | null (optional, max length defined in validation)
- **status**: "pending" | "completed"
- **createdAt**: datetime
- **completedAt**: datetime | null

### Validation Rules

- title is required, trimmed, and must be at least 1 character.
- description is optional; when present, enforce a max length (define in validation).
- status must be one of: pending, completed.
- completedAt is required only when status is completed.

### State Transitions

- pending -> completed (sets completedAt)
- completed -> pending (clears completedAt) if undo is supported
- any -> deleted (removes record)
