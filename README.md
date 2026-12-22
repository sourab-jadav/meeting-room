## Architecture & Tech Stack

This project is structured as a single-repository TypeScript application with an explicit emphasis on enforcing domain invariants at the database layer, keeping operational overhead low, and avoiding unnecessary frontend complexity during backend-focused milestones.

| Layer | Choice | Rationale & Trade-offs |
| :--- | :--- | :--- |
| **Language** | TypeScript | Shares a single language across client and server; static typing catches mismatched identifiers (e.g., slot IDs vs. user IDs) before runtime. |
| **Framework** | Next.js 15 (App Router) | Consolidates HTML rendering and JSON API routes into one deployable unit. Separating React and Express introduces two runtimes, duplicated configuration, and CORS overhead. |
| **UI & Styling** | React 19 + | plain HTML/inline styles (v1) |
| **Database** | PostgreSQL | Supports partial unique indexes and `RESTRICT` foreign keys to enforce invariants directly in storage—capabilities SQLite cannot express in the same way. |
| **Query Layer** | Drizzle ORM | Keeps queries close to SQL with first-class support for partial unique indexes. Prisma would push core index definitions into raw SQL. |
| **Password Hashing** | Argon2id (`@node-rs/argon2`) | Uses a modern, memory-hard key derivation function; plaintext passwords are never persisted. |
| **Sessions** | PostgreSQL table + `HttpOnly` cookie | Keeps authentication self-contained with minimal dependencies, no third-party auth provider, and straightforward auditability. |
| **Validation & Tests** | Vitest | Fast, TypeScript-native test runner capable of executing integration tests against a real PostgreSQL test database. |

# Database Design

## 1. Table structure

```text
users ──1───n── sessions        (a user has many login sessions)
  │
  │ 1
  │
  n
bookings ──n───1── slots ──n───1── resources
```

## 2. Seven rules, expressed as SQL

| # | Rule | Database mechanism |
|---|---|---|
| 1 | One confirmed booking per slot | Partial unique index `bookings_slot_confirmed_uq` |
| 2 | A booked slot cannot be deleted | `bookings.slot_id` FK `ON DELETE RESTRICT` (+ service guard; blocks any referencing booking, not only confirmed) |
| 3 | A booked slot cannot be edited | Service guard only — **not** a database rule |
| 4 | A resource with slots/bookings cannot be deleted | `slots.resource_id` FK `ON DELETE RESTRICT` (+ service guard) |
| 5 | Only future slots can be booked | Service guard (`422 slot_in_past`); time itself is in `starts_at` |
| 6 | Cancelling frees the slot | `status` enum + partial index ignoring `cancelled` |
| 7 | Times stored as UTC instants | `timestamp with time zone` on every time column |
