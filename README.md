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
