---
name: dotnet-clean-architecture
description: >
  Guides Clean Architecture decisions and code generation for ASP.NET Core projects.
  Use when scaffolding projects, adding features, discussing layer responsibilities,
  dependency direction, or reviewing architecture decisions in a .NET C# codebase.
---

# .NET Clean Architecture Skill

This skill encodes Hanafi's confirmed architecture decisions. Follow these exactly —
do not suggest alternatives unless explicitly asked.

---

## Layer Structure

Four layers, strictly in this dependency order:

```
Domain → Application → Infrastructure → Presentation
```

- **Domain**: Entities, value objects, domain events, enums, exceptions. Zero dependencies.
- **Application**: Use cases (CQRS handlers), interfaces (`IRepository`, `IAuthService`, etc.), DTOs, validators, mapping profiles. Depends only on Domain.
- **Infrastructure**: EF Core `DbContext`, repository implementations, Identity, external services (`AuthService`, email, Stripe). Depends on Application and Domain.
- **Presentation**: Controllers/minimal API endpoints, middleware, `GlobalExceptionHandler`, DI registration. Depends on Application only. Never references Domain entities or `ApplicationUser` directly.

### MVC-specific rule
When the project has an MVC web layer (not just an API), the MVC layer does **not** reference Domain or `ApplicationUser` directly — it works through Application DTOs only.

---

## Error Handling Strategy

Use the **Result pattern** at the Application layer for expected failures:

```csharp
// Application layer — expected failure
public sealed class Result<T>
{
    public bool IsSuccess { get; }
    public T? Value { get; }
    public string? Error { get; }
    // ...
}
```

Use **custom exceptions** for unexpected or infrastructure-layer failures:

```csharp
// Infrastructure layer — unexpected failure
public sealed class NotFoundException : Exception
{
    public NotFoundException(string message) : base(message) { }
}
```

The `GlobalExceptionHandler` (implementing `IExceptionHandler`) lives in Presentation.
It catches custom exceptions and maps them to appropriate HTTP responses.
Application-layer handlers return `Result<T>` — they never throw for business rule violations.

---

## CQRS with MediatR

Every use case is a Command or Query:

```csharp
// Query
public sealed record GetBookingByIdQuery(Guid BookingId) : IRequest<Result<BookingDto>>;

// Command
public sealed record CreateBookingCommand(
    Guid FieldId,
    DateTimeOffset StartTime,
    DateTimeOffset EndTime) : IRequest<Result<Guid>>;
```

Handler placement: all handlers live in `Application/Features/{FeatureName}/`.

Use **primary constructors** for MediatR handlers — do NOT declare redundant backing fields:

```csharp
// ✅ Correct
public sealed class GetBookingByIdHandler(IBookingRepository repository)
    : IRequestHandler<GetBookingByIdQuery, Result<BookingDto>>
{
    public async Task<Result<BookingDto>> Handle(
        GetBookingByIdQuery request,
        CancellationToken cancellationToken)
    {
        // repository is captured by closure — no backing field needed
    }
}

// ❌ Wrong — redundant backing field
public sealed class GetBookingByIdHandler(IBookingRepository repository)
    : IRequestHandler<GetBookingByIdQuery, Result<BookingDto>>
{
    private readonly IBookingRepository _repository = repository; // redundant
}
```

---

## Interfaces & Dependency Injection

- Interfaces belong in the **Application** layer (e.g., `IBookingRepository`, `IAuthService`).
- Implementations belong in **Infrastructure**.
- Never let Application reference any Infrastructure type directly.
- Register all services in `Program.cs` or dedicated extension methods in each layer.

### Auth Services — special rule
`AuthService` implementation lives in Infrastructure (not Application) to keep
`UserManager<ApplicationUser>` and Identity out of the Application layer.
`IAuthService` interface stays in Application.

---

## Validation

Use **FluentValidation** for all input validation. Validators live in Application:

```csharp
public sealed class CreateBookingCommandValidator : AbstractValidator<CreateBookingCommand>
{
    public CreateBookingCommandValidator()
    {
        RuleFor(x => x.FieldId).NotEmpty();
        RuleFor(x => x.StartTime).LessThan(x => x.EndTime);
        RuleFor(x => x.EndTime).GreaterThan(DateTimeOffset.UtcNow);
    }
}
```

Register with `services.AddValidatorsFromAssembly(typeof(ApplicationAssemblyMarker).Assembly)`.

---

## Object Mapping

Use **Mapster** (not AutoMapper):

```csharp
// In Application — mapping profile
TypeAdapterConfig<Booking, BookingDto>.NewConfig()
    .Map(dest => dest.FieldName, src => src.Field.Name);
```

Inject `IMapper` from Mapster in handlers via DI.

---

## API Documentation

Use **Scalar** for API docs (not Swagger UI):

```csharp
// Program.cs
app.MapScalarApiReference();
app.MapOpenApi();
```

---

## Project Naming Convention

```
{ProjectName}.Domain
{ProjectName}.Application
{ProjectName}.Infrastructure
{ProjectName}.Presentation   (or .Api / .Web)
```

---

## Feature Folder Structure (Application layer)

```
Application/
  Features/
    Bookings/
      Commands/
        CreateBooking/
          CreateBookingCommand.cs
          CreateBookingCommandHandler.cs
          CreateBookingCommandValidator.cs
      Queries/
        GetBookingById/
          GetBookingByIdQuery.cs
          GetBookingByIdHandler.cs
      DTOs/
        BookingDto.cs
  Interfaces/
    IBookingRepository.cs
  Common/
    Result.cs
    PagedResult.cs
```
