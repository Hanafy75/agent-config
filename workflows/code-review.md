# Code Review Workflow

Invoke with: `/code-review`

A systematic review of code changes for Clean Architecture compliance, correctness, and .NET best practices.

---

## Step 1 — Architecture Check

Verify dependency direction:

- [ ] Domain has no external dependencies
- [ ] Application references Domain only — no EF Core, Identity, or HTTP types
- [ ] Infrastructure references Application and Domain — no Presentation types
- [ ] Presentation references Application only — no Domain entities directly

Flag any violation immediately. These are blocking issues.

---

## Step 2 — Error Handling Check

- [ ] Application handlers return `Result<T>` — not throwing for expected failures
- [ ] Custom exceptions (NotFoundException, etc.) only thrown in Infrastructure
- [ ] `GlobalExceptionHandler` is the only place HTTP responses are shaped for exceptions
- [ ] No silent swallowing of exceptions (empty catch blocks)

---

## Step 3 — EF Core Check

- [ ] No `DbContext` or `IQueryable` in Application or Presentation
- [ ] Read queries use `.AsNoTracking()`
- [ ] List queries use `.Select()` projection — not loading full entities
- [ ] `CancellationToken` passed to every EF Core async method
- [ ] Entity configuration uses Fluent API — no data annotations on entities

---

## Step 4 — Code Quality Check

- [ ] Handlers use primary constructors — no redundant backing fields
- [ ] Every async method accepts `CancellationToken`
- [ ] No hardcoded strings that should be constants or config values
- [ ] Public members have XML doc comments
- [ ] No unused using statements or dead code

---

## Step 5 — API Check (if touching controllers)

- [ ] All endpoints annotated with `[ProducesResponseType]`
- [ ] Routes use type constraints (`{id:guid}`, `{page:int}`)
- [ ] Controllers inject only `ISender` — not services directly
- [ ] Correct HTTP status codes used (201 + Location for create, 204 for update/delete)

---

## Step 6 — Summary

Report findings in three sections:
1. **Blocking** — architecture violations, missing error handling, data leaks
2. **Important** — EF Core issues, missing cancellation tokens, bad status codes
3. **Minor** — naming, doc comments, style

List each finding with the file name and line reference.
