# New Feature Workflow

Invoke with: `/new-feature`

A step-by-step guide to adding a complete new feature to this project.

---

## Step 1 — Define the Feature

Ask the user:
- What entity or resource is this feature for?
- What operations are needed? (Create / Read / Update / Delete / Custom)
- Any business rules or validation constraints?
- Any relationships to existing entities?

Summarize the answers back to the user before proceeding.

---

## Step 2 — Domain First

Create the Domain entity using the static factory pattern.
All properties must have private setters.
If there are business rules (e.g. a booking cannot start in the past), enforce them in the `Create` method.

---

## Step 3 — Application Layer

1. Create the DTO(s).
2. Create the repository interface.
3. For each operation: create Command or Query + Handler + Validator.
4. Add the Mapster mapping configuration.

Confirm with the user before moving to Infrastructure.

---

## Step 4 — Infrastructure Layer

1. Create the EF Core entity configuration (Fluent API only).
2. Create the repository implementation.
3. Add `DbSet<T>` to `AppDbContext`.
4. Register the repository in the DI extension.

---

## Step 5 — Presentation Layer

1. Create the controller with all endpoints.
2. Annotate every endpoint with `[ProducesResponseType]`.
3. Ensure all routes follow the project's naming convention.

---

## Step 6 — Migration

Run:
```
dotnet ef migrations add Add_{EntityName}s_Table --project Infrastructure --startup-project Presentation
dotnet ef database update --project Infrastructure --startup-project Presentation
```

---

## Step 7 — Checklist

Before closing the feature:

- [ ] Domain entity has private setters and static factory method
- [ ] Every command/query has a validator
- [ ] All handlers return `Result<T>` — no thrown exceptions for business failures
- [ ] Repository uses `.AsNoTracking()` on reads
- [ ] CancellationToken passed through every async call
- [ ] Controller uses `ISender` only — no direct service injection
- [ ] Migration created and applied
- [ ] DI registration added
