# agents-config

Antigravity rules, skills, and workflows for my .NET Clean Architecture projects.

---

## Structure

```
agents-config/
│
├── global/                                   # Copy once per machine
│   ├── gemini/
│   │   └── GEMINI.md                         # Personal agent identity & style
│   └── skills/
│       ├── dotnet-clean-architecture/
│       │   └── SKILL.md                      # 4-layer CA conventions
│       └── dotnet-api-conventions/
│           └── SKILL.md                      # ASP.NET Core API patterns
│
├── rules/                                    # Applied per workspace
│   ├── agent-behavior.md                     # How the agent behaves (Always On)
│   ├── architecture.md                       # Layer rules & forbidden patterns (Always On)
│   ├── ef-core.md                            # EF Core conventions (Glob: **/*.cs)
│   └── auth.md                               # JWT & refresh token patterns (Model Decision)
│
├── skills/                                   # Task-specific knowledge packages
│   └── feature-scaffold/
│       └── SKILL.md                          # Scaffolds a full feature across all 4 layers
│
├── workflows/                                # Slash-command runbooks
│   ├── new-feature.md                        # /new-feature
│   └── code-review.md                        # /code-review
│
└── README.md
```

---

## File Descriptions

### `global/gemini/GEMINI.md`
**Type:** Global rule — `~/.gemini/GEMINI.md`

Personal agent identity. Sets name, primary stack (C#, ASP.NET Core, EF Core, SQL Server),
communication style (direct, no filler, explain the why), code conventions (meaningful names,
XML doc comments, async with CancellationToken), and formatting preferences. Applied in every
conversation across all projects.

---

### `global/skills/dotnet-clean-architecture/SKILL.md`
**Type:** Global skill — `~/.agents/skills/dotnet-clean-architecture/`

Clean Architecture conventions for all .NET projects. Covers:
- 4-layer structure and strict dependency direction (Domain → Application → Infrastructure → Presentation)
- CQRS with MediatR — commands, queries, handlers, primary constructors (no backing fields)
- Result pattern for Application layer vs custom exceptions in Infrastructure
- Interface placement (Application) vs implementation placement (Infrastructure)
- AuthService lives in Infrastructure — never Application
- FluentValidation, Mapster, Scalar setup
- Feature folder structure inside the Application layer

Auto-activated when working on architecture decisions, scaffolding, or layer placement questions.

---

### `global/skills/dotnet-api-conventions/SKILL.md`
**Type:** Global skill — `~/.agents/skills/dotnet-api-conventions/`

ASP.NET Core Web API patterns. Covers:
- EF Core: repository pattern, AsNoTracking on reads, Select projections, CancellationToken
- JWT token generation, claims merge pattern (roles + extra claims fetched separately)
- Refresh token flow with HttpOnly cookies, hashed storage, rotation on use
- Controller conventions: sealed, ISender only, ProducesResponseType on every endpoint
- HTTP status code mapping (201 + Location for create, 204 for update/delete, etc.)
- GlobalExceptionHandler shape using IExceptionHandler (ASP.NET Core 8+)

Auto-activated for API design, auth implementation, or EF Core query tasks.

---

### `rules/agent-behavior.md`
**Type:** Workspace rule — Always On

Defines how the agent behaves inside this project. Before writing code it identifies the
correct layer, confirms the right abstraction, and states architecture decisions explicitly.
When reviewing, it checks dependency direction first. Keeps responses concise —
file list before changes, short explanations.

---

### `rules/architecture.md`
**Type:** Workspace rule — Always On

Hard architectural constraints enforced in every conversation:
- Forbidden patterns: DbContext/IQueryable outside Infrastructure, Identity types in Presentation,
  HttpContext in Application, business logic in controllers, data annotations on entities
- Required patterns: one Command/Query per use case, FluentValidation on every command,
  CancellationToken everywhere, Result pattern in Application, single GlobalExceptionHandler

---

### `rules/ef-core.md`
**Type:** Workspace rule — Glob `**/*.cs`

Fires automatically when editing any C# file. Enforces:
- Fluent API only for entity configuration (no data annotations)
- AsNoTracking on all read-only queries
- Select projections for list queries — no full entity loading for DTOs
- Soft delete via global query filter
- Booking overlap prevention using filtered unique index + READ COMMITTED transactions

---

### `rules/auth.md`
**Type:** Workspace rule — Model Decision

Applied when the task involves authentication, authorization, JWT, refresh tokens, Identity,
roles, claims, or login/logout flows. Covers JwtSettings config binding, refresh token
HttpOnly cookie flow with hashed storage and rotation, claims merge pattern,
IAuthService interface shape, and policy-based authorization setup.

---

### `skills/feature-scaffold/SKILL.md`
**Type:** Workspace skill

Scaffolds a complete new feature across all 4 layers in the correct order:
1. Domain entity — private setters, static `Create` factory, EF Core constructor
2. Application — DTO, repository interface, CQRS command/query/handler/validator, Mapster mapping
3. Infrastructure — EF Fluent config, repository implementation, DI registration
4. Presentation — controller with all endpoints, ProducesResponseType annotations

Also reminds you to add the DbSet, create the migration, and run it.
Auto-activated when adding a new entity, resource, or use case.

---

### `workflows/new-feature.md`
**Type:** Workflow — invoke with `/new-feature`

A 7-step interactive runbook for adding a feature. Clarifies requirements first,
then walks through each layer one at a time — confirming before moving to the next.
Ends with a checklist covering private setters, validators, Result pattern,
AsNoTracking, CancellationToken, ISender-only controllers, and migration.

---

### `workflows/code-review.md`
**Type:** Workflow — invoke with `/code-review`

A systematic 5-pass code review:
1. **Architecture** — dependency direction across all 4 layers
2. **Error handling** — Result vs exceptions consistency, no silent catches
3. **EF Core** — AsNoTracking, projections, CancellationToken in every async call
4. **Code quality** — primary constructors, doc comments, no dead code
5. **API** — status codes, ProducesResponseType, ISender-only controllers

Reports findings as Blocking / Important / Minor with file and line references.

---

## Setup

### New project

```bash
git submodule add https://github.com/YourUsername/agents-config .agents
git commit -m "add agent config"
```

### New device

```bash
# after cloning a project that uses this as a submodule
git submodule update --init

# copy global files (PowerShell)
Copy-Item ".agents\global\gemini\GEMINI.md" "$env:USERPROFILE\.gemini\GEMINI.md" -Force
Copy-Item ".agents\global\skills\dotnet-clean-architecture" "$env:USERPROFILE\.agents\skills\" -Recurse -Force
Copy-Item ".agents\global\skills\dotnet-api-conventions" "$env:USERPROFILE\.agents\skills\" -Recurse -Force
```

### Update rules across all projects

```bash
# in this repo
git add . && git commit -m "update rule" && git push

# in each project
git submodule update --remote .agents
git commit -m "update agent config"
```
