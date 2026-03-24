# Auth Conventions

<!-- activation: model-decides — apply when the task involves authentication, authorization, JWT, refresh tokens, Identity, roles, claims, or login/logout flows -->

## JWT Settings

Stored in `appsettings.json` under `JwtSettings`:
```json
{
  "JwtSettings": {
    "SecretKey": "...",
    "Issuer": "ProjectName",
    "Audience": "ProjectName",
    "AccessTokenExpiryMinutes": 15,
    "RefreshTokenExpiryDays": 7
  }
}
```

Bind with: `services.Configure<JwtSettings>(configuration.GetSection("JwtSettings"))`.

## Refresh Token Flow

1. Login → generate access token (15 min) + refresh token (7 days).
2. Store **hashed** refresh token in DB with `UserId`, `ExpiresAt`, `IsRevoked`, `CreatedAt`.
3. Set refresh token as `HttpOnly; Secure; SameSite=Strict` cookie — never in response body.
4. On refresh: validate cookie → verify hash → check expiry + revoked → rotate (new token, revoke old).
5. On logout: revoke the refresh token in DB + clear the cookie.

## Claims Convention

Always fetch roles and extra claims separately, then merge:

```csharp
var roles = await _userManager.GetRolesAsync(user);
var extraClaims = await _userManager.GetClaimsAsync(user);
```

Standard claims in every token: `sub` (userId), `email`, `jti` (new Guid), roles as `ClaimTypes.Role`.

## Authorization

Use policy-based authorization — not just `[Authorize(Roles = "Admin")]`:

```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdminOnly", policy => policy.RequireRole("Admin"));
    options.AddPolicy("FieldOwner", policy => policy.RequireClaim("FieldId"));
});
```

## AuthService Interface (Application layer)

```csharp
public interface IAuthService
{
    Task<Result<AuthResponseDto>> LoginAsync(LoginCommand command, CancellationToken ct = default);
    Task<Result<AuthResponseDto>> RefreshAsync(string refreshToken, CancellationToken ct = default);
    Task<Result> LogoutAsync(string userId, CancellationToken ct = default);
    Task<Result<AuthResponseDto>> RegisterAsync(RegisterCommand command, CancellationToken ct = default);
}
```
