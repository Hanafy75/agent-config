# Architecture Rules

<!-- activation: always -->

## Layer Dependency Rules

These are hard constraints. Violations must be flagged and fixed immediately.

```
Domain ← Application ← Infrastructure
                     ← Presentation
```

- Domain has zero external dependencies.
- Application references Domain only.
- Infrastructure references Application and Domain.
- Presentation references Application only — never Domain entities or Infrastructure types directly.

## Forbidden Patterns

- `DbContext` or EF Core types in Application or Presentation.
- `UserManager`, `RoleManager`, or any Identity type in Application or Presentation.
- `HttpContext` in Application or Domain.
- Direct `new` instantiation of Infrastructure services in Application — always use interfaces.
- Returning `IQueryable<T>` from repository methods.
- Business logic in controllers or API endpoints.
- Data annotations (`[Required]`, `[MaxLength]`) on Domain entities — use Fluent API in EF config.

## Required Patterns

- Every use case = one Command or Query + one Handler.
- Every Command/Query has a corresponding FluentValidation Validator.
- All async methods accept `CancellationToken`.
- All public API responses use the Result pattern (Application layer) or throw typed exceptions (Infrastructure).
- `GlobalExceptionHandler` is the single place HTTP error responses are shaped.
