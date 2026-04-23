---
name: Full Authentication Implementation in Clean Architecture
description: A comprehensive generalized guide on how to implement a full authentication system using ASP.NET Core Identity, JWT, Refresh Tokens, Google OAuth, and CQRS/MediatR in a Clean Architecture project.
---

# Full Authentication Implementation Guide

> **Purpose:** A step-by-step generalized guide for implementing a robust authentication system from scratch in an ASP.NET Core Clean Architecture project.

This guide covers Email/Password registration, JWT Access Tokens, Refresh Tokens, Email Verification, Password Reset, and Google OAuth.

---

## 1. Domain Layer: Entities

Define your core user and token entities. The user entity should extend `IdentityUser`.

### ApplicationUser
```csharp
public class ApplicationUser : IdentityUser
{
    public string FullName { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }

    // Navigation Properties
    public ICollection<RefreshToken> RefreshTokens { get; set; } = [];
}
```

### RefreshToken
Refresh tokens should be persisted in the database to allow for revocation.

```csharp
public class RefreshToken : BaseEntity // BaseEntity should provide an Id
{
    public string Token { get; set; } = string.Empty;
    public DateTime CreatedOn { get; set; } = DateTime.UtcNow;
    public DateTime ExpiresOn { get; set; }
    public DateTime? RevokedOn { get; set; } // Null means active

    public string UserId { get; set; } = string.Empty;
    public ApplicationUser User { get; set; } = null!;
}
```

---

## 2. Application Layer: Interfaces & DTOs

Define contracts that the Infrastructure layer will implement. This keeps the Application layer independent of specific technologies (like ASP.NET Identity or MailKit).

### DTOs
```csharp
public sealed record AuthResponseDto(
    string FullName,
    string Email,
    string AccessToken,
    string RefreshToken,
    DateTime AccessTokenExpiresAt
);
```

### Interfaces
```csharp
public interface IAuthService
{
    Task<Result<AuthResponseDto>> RegisterAsync(string firstName, string lastName, string email, string phoneNumber, string password, string confirmPassword);
    Task<Result<AuthResponseDto>> LoginAsync(string email, string password);
    Task<Result> SendEmailVerificationTokenAsync(string email);
    Task<Result<AuthResponseDto>> EmailVerificationAsync(string email, string token);
    Task<Result> ForgotPasswordAsync(string email);
    Task<Result> ResetPasswordAsync(string email, string token, string newPassword, string confirmNewPassword);
    Task<Result<AuthResponseDto>> GoogleSignInAsync(string idToken);
    Task<Result<AuthResponseDto>> GoogleSignUpAsync(string idToken);
    Task<Result<AuthResponseDto>> RefreshTokenAsync(string refreshToken);
    Task<Result> RevokeRefreshTokenAsync(string refreshToken);
}

public interface ITokenService
{
    Task<string> CreateAccessTokenAsync(ApplicationUser user);
    Task<string> CreateRefreshTokenAsync(string userId);
}

public interface IEmailService
{
    Task SendEmailAsync(string toEmail, string subject, string body, CancellationToken cancellationToken = default);
}
```
*(Note: This uses a `Result` pattern for encapsulating success/failure states, common in Clean Architecture).*

---

## 3. Application Layer: CQRS with MediatR

For every Auth operation, create a Command, a Handler, and a Validator (using FluentValidation).

### Example: Register Command Structure

```csharp
// 1. Command
public record RegisterCommand(
    string FirstName, string LastName, 
    string Email, string PhoneNumber, 
    string Password, string ConfirmPassword
) : IRequest<Result<AuthResponseDto>>;

// 2. Handler
public sealed class RegisterCommandHandler(IAuthService authService) : IRequestHandler<RegisterCommand, Result<AuthResponseDto>>
{
    public Task<Result<AuthResponseDto>> Handle(RegisterCommand request, CancellationToken cancellationToken)
        => authService.RegisterAsync(request.FirstName, request.LastName, request.Email, request.PhoneNumber, request.Password, request.ConfirmPassword);
}

// 3. Validator
public class RegisterCommandValidator : AbstractValidator<RegisterCommand>
{
    public RegisterCommandValidator()
    {
        RuleFor(x => x.Email).NotEmpty().EmailAddress();
        RuleFor(x => x.Password).NotEmpty().MinimumLength(8).Matches("[A-Z]").Matches("[a-z]").Matches("[0-9]");
        RuleFor(x => x.ConfirmPassword).Equal(x => x.Password).WithMessage("Passwords do not match.");
        // Add other rules (e.g. phone number validation)...
    }
}
```
Handlers should be thin, delegating the actual work to the `IAuthService`.

---

## 4. Infrastructure Layer: Implementations

### Identity & Authentication Configuration
In your dependency injection setup (e.g., `ServiceRegistration.cs`), configure ASP.NET Core Identity, JWT, and Google Auth.

```csharp
services.AddIdentity<ApplicationUser, IdentityRole>(options =>
{
    options.Password.RequiredLength = 8;
    options.Password.RequireNonAlphanumeric = true;
    options.Password.RequireDigit = true;
    
    options.User.RequireUniqueEmail = true;
    options.SignIn.RequireConfirmedEmail = true; // Crucial for security
    
    options.Lockout.AllowedForNewUsers = true;
    options.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(5);
    options.Lockout.MaxFailedAccessAttempts = 5;
})
.AddEntityFrameworkStores<AppDbContext>()
.AddDefaultTokenProviders();

// JWT Setup
services.AddAuthentication(options =>
{
    options.DefaultScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options => { 
    // Configure TokenValidationParameters using JwtSettings (Issuer, Audience, SecretKey)
})
.AddGoogle(options => { 
    // Configure ClientId and Secret from GoogleAuthSettings 
});
```

### `AuthService` Implementation Guidelines
The `AuthService` acts as the orchestrator, utilizing `UserManager`, `SignInManager`, `ITokenService`, and `IEmailService`.

- **Register:** Use `UserManager.CreateAsync`. If successful, optionally add to a default Role, then generate and send the email verification token via `IEmailService`.
- **Login:** Use `SignInManager.CheckPasswordSignInAsync(user, password, lockoutOnFailure: true)`. If successful, generate and return tokens.
- **Email Verification & Password Reset:** 
  - Generate tokens using `UserManager.GenerateEmailConfirmationTokenAsync` / `GeneratePasswordResetTokenAsync`. 
  - **Important:** Encode tokens using `WebEncoders.Base64UrlEncode` before embedding them in email links. Decode them with `WebEncoders.Base64UrlDecode` when verifying.
- **Refresh Tokens:** 
  - Generate a secure random string (e.g., `RandomNumberGenerator.GetBytes`).
  - Store it in the `RefreshTokens` table.
  - When refreshing: validate existence, check `RevokedOn == null`, and ensure `ExpiresOn > DateTime.UtcNow`. Invalidate the old token and issue a new pair.
- **Google Auth:** 
  - Use `GoogleJsonWebSignature.ValidateAsync` (from `Google.Apis.Auth`) to verify the frontend-provided `idToken`.
  - For Sign-In: check `UserManager.FindByLoginAsync`.
  - For Sign-Up: check if email exists, `UserManager.CreateAsync` (without password), then `UserManager.AddLoginAsync` to link the Google provider.

---

## 5. API Layer: Controllers

Controllers should contain no business logic. They simply receive requests, dispatch commands via MediatR, and return HTTP responses based on the `Result`.

```csharp
[Route("api/[controller]")]
[ApiController]
// Optional but recommended: [EnableRateLimiting("auth")]
public class AuthController(ISender sender) : BaseApiController // BaseApiController should map Result to Ok/Problem
{
    [AllowAnonymous]
    [HttpPost("register")]
    public async Task<IActionResult> Register([FromBody] RegisterCommand command, CancellationToken cancellationToken)
    {
        var result = await sender.Send(command, cancellationToken);
        return HandleResult(result);
    }
    
    // ... Other endpoints (login, forgot-password, refresh-token, etc.) ...
    
    [Authorize] // Requires a valid JWT
    [HttpPost("revoke-refresh-token")]
    public async Task<IActionResult> RevokeRefreshToken([FromBody] RevokeRefreshTokenCommand command, CancellationToken cancellationToken)
    {
        var result = await sender.Send(command, cancellationToken);
        return HandleResult(result);
    }
}
```

---

## 6. Security Best Practices Checklist

- [ ] **Rate Limiting:** Apply rate limiting (e.g., fixed window) specifically to Auth endpoints to mitigate brute-force attacks.
- [ ] **Account Lockout:** Configure `SignInManager` to lock out accounts after successive failed login attempts.
- [ ] **Refresh Token Rotation:** Always revoke the old refresh token when generating a new one. Do not allow reuse of old refresh tokens.
- [ ] **Confirmed Emails:** Ensure `RequireConfirmedEmail` is true in Identity setup so unverified users cannot login.
- [ ] **Secure Config:** Store JWT settings (`SecretKey`) and OAuth credentials securely (e.g., User Secrets in dev, Key Vault in production), never in source control.
- [ ] **Secure Payload:** Only include necessary claims (User ID, Roles, Email) in the JWT. Do not store sensitive data.
