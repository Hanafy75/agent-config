---
name: feature-scaffold
description: >
  Scaffolds a complete new feature in this project following Clean Architecture conventions.
  Use when adding a new entity, a new API resource, or a new use case. Generates all required
  files across Domain, Application, Infrastructure, and Presentation layers with correct
  structure, naming, and boilerplate already applied.
---

# Feature Scaffold Skill

When asked to add a new feature or entity, generate all the files below in order.
Do not skip any layer. Fill in the domain logic from the user's description.

---

## Step 1 — Clarify Before Generating

Ask (or infer from context):
1. What is the entity name? (e.g. `Booking`, `Field`, `User`)
2. What properties does it have?
3. What use cases are needed? (CRUD? Custom operations?)
4. Any relationships to existing entities?
5. **Data access pattern** — always ask this explicitly:
   > "Should I use the **Repository Pattern** (`I{EntityName}Repository`) or **direct `IAppDbContext`** for this feature?"

Do NOT default to either pattern. Wait for the answer before generating steps 3, 6, and 8.
For all other questions: if the user provides enough context, proceed directly without asking.

---

## Step 2 — Generate Files in This Order

### 1. Domain Entity

```
Domain/Entities/{EntityName}.cs
```

```csharp
public sealed class {EntityName}
{
    public Guid Id { get; private set; }
    // ... properties with private setters

    private {EntityName}() { } // EF Core constructor

    public static {EntityName} Create(/* params */)
    {
        return new {EntityName}
        {
            Id = Guid.NewGuid(),
            // ...
        };
    }
}
```

Rules:
- Private setters on all properties.
- Static factory method named `Create`.
- Parameterless private constructor for EF Core.

### 2. Application DTOs

```
Application/Features/{EntityName}s/DTOs/{EntityName}Dto.cs
```

```csharp
public sealed record {EntityName}Dto(
    Guid Id,
    // ... mapped properties
);
```

### 3. Data Access Setup

**If Repository Pattern chosen:**

Create `Application/Common/Interfaces/I{EntityName}Repository.cs`:
```csharp
public interface I{EntityName}Repository
{
    Task<{EntityName}?> GetByIdAsync(Guid id, CancellationToken ct = default);
    Task<IReadOnlyList<{EntityName}>> GetAllAsync(CancellationToken ct = default);
    Task AddAsync({EntityName} entity, CancellationToken ct = default);
    Task UpdateAsync({EntityName} entity, CancellationToken ct = default);
    Task DeleteAsync({EntityName} entity, CancellationToken ct = default);
}
```

**If IAppDbContext chosen:**

Add the set to `Application/Common/Interfaces/IAppDbContext.cs`:
```csharp
DbSet<{EntityName}> {EntityName}s { get; }
```
And to `Infrastructure/Persistence/AppDbContext.cs`:
```csharp
public DbSet<{EntityName}> {EntityName}s => Set<{EntityName}>();
```

### 4. Commands & Queries (one per use case)

```
Application/Features/{EntityName}s/Commands/Create{EntityName}/
  Create{EntityName}Command.cs
  Create{EntityName}CommandHandler.cs
  Create{EntityName}CommandValidator.cs

Application/Features/{EntityName}s/Queries/Get{EntityName}ById/
  Get{EntityName}ByIdQuery.cs
  Get{EntityName}ByIdHandler.cs
```

Each handler uses primary constructor — no backing fields.
Each command/query has a FluentValidation validator.
All handlers return `Result<T>` — never throw for business failures.

### 5. EF Core Configuration

```
Infrastructure/Persistence/Configurations/{EntityName}Configuration.cs
```

Fluent API only — no data annotations.
Include all property constraints, relationships, and indexes.

### 6. Data Access Implementation

**If Repository Pattern chosen:**

Create `Infrastructure/Repositories/{EntityName}Repository.cs`:
```csharp
public sealed class {EntityName}Repository(AppDbContext context)
    : I{EntityName}Repository
{
    public async Task<{EntityName}?> GetByIdAsync(Guid id, CancellationToken ct = default)
        => await context.{EntityName}s.FindAsync([id], ct);

    public async Task<IReadOnlyList<{EntityName}>> GetAllAsync(CancellationToken ct = default)
        => await context.{EntityName}s.AsNoTracking().ToListAsync(ct);

    public async Task AddAsync({EntityName} entity, CancellationToken ct = default)
    {
        await context.{EntityName}s.AddAsync(entity, ct);
        await context.SaveChangesAsync(ct);
    }
    // UpdateAsync, DeleteAsync...
}
```

**If IAppDbContext chosen:**

Handlers inject `IAppDbContext` directly:
```csharp
public sealed class Get{EntityName}ByIdHandler(IAppDbContext db)
    : IRequestHandler<Get{EntityName}ByIdQuery, Result<{EntityName}Dto>>
{
    public async Task<Result<{EntityName}Dto>> Handle(Get{EntityName}ByIdQuery request, CancellationToken ct)
    {
        var entity = await db.{EntityName}s
            .AsNoTracking()
            .FirstOrDefaultAsync(x => x.Id == request.Id, ct);

        if (entity is null)
            return Result<{EntityName}Dto>.Failure("Not found.", 404);

        return Result<{EntityName}Dto>.Success(new {EntityName}Dto(entity.Id /*, ... */));
    }
}
```

### 7. Controller

```
Presentation/Controllers/{EntityName}sController.cs
```

```csharp
[ApiController]
[Route("api/[controller]")]
public sealed class {EntityName}sController(ISender sender) : ControllerBase
{
    [HttpGet("{id:guid}")]
    [ProducesResponseType<{EntityName}Dto>(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> GetById(Guid id, CancellationToken ct)
    {
        var result = await sender.Send(new Get{EntityName}ByIdQuery(id), ct);
        return result.IsSuccess ? Ok(result.Value) : NotFound(result.Error);
    }

    [HttpPost]
    [ProducesResponseType(StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> Create(Create{EntityName}Command command, CancellationToken ct)
    {
        var result = await sender.Send(command, ct);
        return result.IsSuccess
            ? CreatedAtAction(nameof(GetById), new { id = result.Value }, null)
            : BadRequest(result.Error);
    }
}
```

### 8. DI Registration

**If Repository Pattern chosen:**
```csharp
// In Infrastructure/DependencyInjection.cs
services.AddScoped<I{EntityName}Repository, {EntityName}Repository>();
```

**If IAppDbContext chosen:**
Nothing to register — `IAppDbContext` is already wired:
```csharp
services.AddScoped<IAppDbContext>(sp => sp.GetRequiredService<AppDbContext>());
```

---

## Step 3 — After Generating

Remind the user to:
1. Verify the `DbSet<{EntityName}>` is added to both `IAppDbContext` and `AppDbContext`.
2. Create and apply the EF Core migration:
   ```
   dotnet ef migrations add Add_{EntityName}s --project Clinic-system.Infrastructure --startup-project Clinic-system.Api
   dotnet ef database update --project Clinic-system.Infrastructure --startup-project Clinic-system.Api
   ```
