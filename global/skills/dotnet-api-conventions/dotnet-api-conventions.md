---
name: dotnet-api-conventions
description: >
  Covers ASP.NET Core Web API conventions including EF Core patterns, JWT authentication,
  REST endpoint design, controller structure, and response shaping. Use when building or
  reviewing API endpoints, EF Core queries, authentication flows, or HTTP response patterns
  in an ASP.NET Core project.
---

# .NET API Conventions Skill

Hanafi's confirmed conventions for ASP.NET Core Web API projects.

---

## EF Core Patterns

### DbContext placement
`AppDbContext` lives in Infrastructure. It never leaks into Application or Presentation.

### Repository pattern
Always use a repository interface in Application, implemented in Infrastructure.
Do not expose `IQueryable` outside Infrastructure — return concrete types or DTOs.

```csharp
// Application/Interfaces/IBookingRepository.cs
public interface IBookingRepository
{
    Task<Booking?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default);
    Task<IReadOnlyList<Booking>> GetAllAsync(CancellationToken cancellationToken = default);
    Task AddAsync(Booking booking, CancellationToken cancellationToken = default);
    Task UpdateAsync(Booking booking, CancellationToken cancellationToken = default);
    Task DeleteAsync(Booking booking, CancellationToken cancellationToken = default);
}
```

### Query conventions
- Use `.AsNoTracking()` on all read-only queries.
- Use `.FirstOrDefaultAsync()` (not `.SingleOrDefaultAsync()`) unless uniqueness must be enforced at query level.
- Always pass `CancellationToken` down to EF Core async methods.
- Use projection (`.Select()`) when you only need a subset of fields — avoid loading full entities for list queries.

```csharp
// ✅ Efficient list query
var bookings = await _context.Bookings
    .AsNoTracking()
    .Where(b => b.FieldId == fieldId)
    .Select(b => new BookingDto(b.Id, b.StartTime, b.EndTime, b.Status))
    .ToListAsync(cancellationToken);
```

### Migrations
Always name migrations descriptively: `Add_Bookings_Table`, `Add_CancellationReason_Column`.
Never edit an already-applied migration — create a new one.

---

## ASP.NET Core Identity

- `ApplicationUser` extends `IdentityUser`.
- Identity is fully owned by Infrastructure. No Identity types appear in Application or Presentation.
- Roles are seeded in `Program.cs` or via a dedicated seeder class in Infrastructure.

---

## JWT Authentication

### Token generation (Infrastructure/AuthService.cs)
```csharp
private string GenerateAccessToken(ApplicationUser user, IList<string> roles, IList<Claim> extraClaims)
{
    var claims = new List<Claim>
    {
        new(JwtRegisteredClaimNames.Sub, user.Id),
        new(JwtRegisteredClaimNames.Email, user.Email!),
        new(JwtRegisteredClaimNames.Jti, Guid.NewGuid().ToString()),
    };

    // Merge roles and extra claims
    claims.AddRange(roles.Select(r => new Claim(ClaimTypes.Role, r)));
    claims.AddRange(extraClaims);

    var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_jwtSettings.SecretKey));
    var token = new JwtSecurityToken(
        issuer: _jwtSettings.Issuer,
        audience: _jwtSettings.Audience,
        claims: claims,
        expires: DateTime.UtcNow.AddMinutes(_jwtSettings.AccessTokenExpiryMinutes),
        signingCredentials: new SigningCredentials(key, SecurityAlgorithms.HmacSha256));

    return new JwtSecurityTokenHandler().WriteToken(token);
}
```

### Refresh tokens
- Stored as `HttpOnly` cookies — never in `localStorage`.
- Hashed before storing in the database.
- Rotated on every use (issue new token, invalidate old one).
- Include `IsRevoked`, `ExpiresAt`, `CreatedAt`, `UserId` columns.

### Token claims convention
Fetch roles and extra claims **separately** and merge:
```csharp
var roles = await _userManager.GetRolesAsync(user);
var extraClaims = await _userManager.GetClaimsAsync(user);
```

---

## Controller Conventions

```csharp
[ApiController]
[Route("api/[controller]")]
public sealed class BookingsController(ISender sender) : ControllerBase
{
    [HttpGet("{id:guid}")]
    [ProducesResponseType<BookingDto>(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> GetById(Guid id, CancellationToken cancellationToken)
    {
        var result = await sender.Send(new GetBookingByIdQuery(id), cancellationToken);
        return result.IsSuccess ? Ok(result.Value) : NotFound(result.Error);
    }
}
```

Rules:
- Controllers are `sealed`.
- Use `ISender` (MediatR) via primary constructor — never inject services directly.
- Annotate with `[ProducesResponseType]` for every possible response.
- Return `IActionResult` not `ActionResult<T>` (cleaner with Result pattern).
- Route parameters use type constraints: `{id:guid}`, `{page:int}`.

---

## HTTP Response Conventions

| Scenario | HTTP Status |
|---|---|
| Successful read | 200 OK |
| Successful create | 201 Created + `Location` header |
| Successful update | 204 No Content |
| Successful delete | 204 No Content |
| Validation failure | 400 Bad Request |
| Not authenticated | 401 Unauthorized |
| Not authorized | 403 Forbidden |
| Resource not found | 404 Not Found |
| Conflict (duplicate) | 409 Conflict |
| Server error | 500 Internal Server Error |

---

## GlobalExceptionHandler

Lives in Presentation. Implements `IExceptionHandler` (ASP.NET Core 8+):

```csharp
public sealed class GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger)
    : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        logger.LogError(exception, "Unhandled exception: {Message}", exception.Message);

        var (statusCode, title) = exception switch
        {
            NotFoundException => (StatusCodes.Status404NotFound, "Not Found"),
            UnauthorizedAccessException => (StatusCodes.Status401Unauthorized, "Unauthorized"),
            _ => (StatusCodes.Status500InternalServerError, "Server Error")
        };

        httpContext.Response.StatusCode = statusCode;
        await httpContext.Response.WriteAsJsonAsync(new ProblemDetails
        {
            Status = statusCode,
            Title = title,
            Detail = exception.Message
        }, cancellationToken);

        return true;
    }
}
```

---

## Cancellation Tokens

Pass `CancellationToken` through every async call chain:
- Controller action → MediatR handler → Repository → EF Core

Never use `CancellationToken.None` unless there is a specific reason.
