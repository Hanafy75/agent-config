# Auth Conventions

<!-- activation: model-decides — apply when the task involves authentication, authorization, JWT, refresh tokens, Identity, roles, claims, or login/logout flows -->

## JWT Settings

**Never stored in `appsettings.json`** — sensitive values are kept out of source control.

In development, all auth config lives in **User Secrets** (`dotnet user-secrets`):
```json
{
  "ConnectionStrings:DefaultConnection": "Server=.;Database=Clinic_system;...",
  "JwtSettings:Issuer": "ClinicSystem",
  "JwtSettings:Audience": "ClinicSystemUsers",
  "JwtSettings:SecretKey": "<64-byte base64 key generated via Node crypto.randomBytes>",
  "JwtSettings:AccessTokenExpiryMinutes": 15,
  "JwtSettings:RefreshTokenExpiryDays": 7
}
```

In production, supply via environment variables or Azure Key Vault — the same key paths apply.

Settings are bound to `JwtSettings` (Infrastructure/Settings/JwtSettings.cs):
```csharp
services.Configure<JwtSettings>(configuration.GetSection("JwtSettings"));
```

## Refresh Token Flow

1. Login / Register → generate access token (15 min) + refresh token (7 days).
2. Store refresh token **plain** in DB (`RefreshTokens` table) with `UserId`, `ExpiresOn`, `RevokedOn`, `CreatedOn`.
   - Token is a cryptographically random 64-byte value → `RandomNumberGenerator.GetBytes(64)` → Base64.
   - Not hashed — the token is not user-supplied input; its entropy is the security.
3. Register / Login return the refresh token **in the response body** (client stores it).
4. The `POST /api/auth/refresh-token` endpoint **additionally** sets the new refresh token as:
   `HttpOnly; Secure; SameSite=Strict` cookie named `refreshToken`.
5. On refresh: validate token from body or cookie → check `IsActive` (not revoked + not expired) → rotate (revoke old, issue new pair).
6. On revoke (`POST /api/auth/revoke-refresh-token`, requires `[Authorize]`): read token from `refreshToken` cookie → set `RevokedOn = UtcNow` → delete cookie.

## RefreshToken Entity (Domain)

```csharp
public class RefreshToken
{
    public int Id { get; set; }
    public string Token { get; set; }
    public DateTime CreatedOn { get; set; }
    public DateTime ExpiresOn { get; set; }
    public DateTime? RevokedOn { get; set; }

    // Computed — no DB column
    public bool IsExpired => ExpiresOn <= DateTime.UtcNow;
    public bool IsActive  => RevokedOn is null && !IsExpired;

    public string UserId { get; set; }
    public ApplicationUser User { get; set; }
}
```

## Claims Convention

Standard claims in every access token: `sub` (userId), `email`, `jti` (new Guid).

```csharp
var claims = new List<Claim>
{
    new(JwtRegisteredClaimNames.Sub, user.Id),
    new(JwtRegisteredClaimNames.Email, user.Email!),
    new(JwtRegisteredClaimNames.Jti, Guid.NewGuid().ToString()),
};
```

Add roles as `ClaimTypes.Role` when role support is introduced.

## AuthService Interface (Application layer)

```csharp
public interface IAuthService
{
    Task<Result<AuthResponseDto>> RegisterAsync(string email, string password, string confirmPassword, CancellationToken ct = default);
    Task<Result<AuthResponseDto>> LoginAsync(string email, string password, CancellationToken ct = default);
    Task<Result<AuthResponseDto>> RefreshTokenAsync(string refreshToken, CancellationToken ct = default);
    Task<Result> RevokeRefreshTokenAsync(string refreshToken, CancellationToken ct = default);
}
```

## Authorization

Use policy-based authorization — not just `[Authorize(Roles = "Admin")]`:

```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdminOnly", policy => policy.RequireRole("Admin"));
});
```
