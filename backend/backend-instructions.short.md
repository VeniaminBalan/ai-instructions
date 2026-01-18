# Backend Development Instructions (Strict AI Prompt)

**AI Assistant: Follow these rules strictly when generating or modifying backend code.**

## Stack & Architecture
- .NET latest stable + ASP.NET Core Controllers
- RESTful API design
- Structure by features/resources, not layers
- Controllers → HTTP only | Services → business logic | Repositories → data access
- SOLID principles always

## Database & Queries
- Entity Framework Core + Repository + Unit of Work patterns
- **Collection queries:** Return DTOs + `AsNoTracking()` + pagination (always)
- **Single resource for update:** May return entity with tracking
- Never expose EF entities outside application layer
- Use transactions for consistency

## DTO Mapping
- ❌ No AutoMapper, Mapster, or any auto-mapper
- ✅ Manual mapping via extension methods (`Mappings/EntityToDtoExtensions.cs`)
- Mapping = data copy only (no validation, no business logic, no calculations)
- Keep mappings deterministic and side-effect free

## Services & Controllers
- All business logic in services (registered as `Scoped`)
- Controllers: thin, HTTP-only (routing, status codes, validation)
- Never put business logic in controllers

## Middleware & Context
- Extract `UserId`, `OrganizationId` from JWT/headers via middleware
- Store in scoped `UserContext` service
- Never re-parse JWTs in controllers/services

## Testing & Quality
- Unit tests + integration tests (90% minimum coverage)
- All changes must: compile, pass tests, maintain coverage
- Run all tests before accepting changes
- Prefer clarity over cleverness

## AI Rules
- Follow these instructions even if not in prompt
- No new architectural patterns without justification
- No business logic shortcuts
- No untested changes
- When in doubt: choose simpler, cleaner, more maintainable solution