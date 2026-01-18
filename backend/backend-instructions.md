# Backend Development Instructions

These instructions define the mandatory architectural, coding, and quality standards for all backend applications in this project.
AI assistants (Copilot, Claude, etc.) must strictly follow these rules when generating or modifying code.

## 1. Technology Stack

- Backend must be implemented using the latest stable version of .NET
- APIs must be implemented using ASP.NET Core Controllers
- APIs must be resource-oriented (RESTful design)

## 2. Project Structure & Architecture

- Structure the application by resources/features, not by technical layers only
- Separate concerns clearly:
  - Controllers → HTTP handling only
  - Services → business logic
  - Repositories → data access
- Follow SOLID principles at all times
- Write clean, readable, and maintainable code
- If the project grows:
  - Migrate to Clean Architecture
  - Split responsibilities into separate .csproj projects (Domain, Application, Infrastructure, API)

## 3. Database & Persistence

- Use Entity Framework Core
- Implement the Repository Pattern
- Implement the Unit of Work Pattern
- Use database transactions where consistency is required

### Query Rules (Very Important)

- **Never return EF entities from queries that return collections**
  - Always return DTOs
  - Use `AsNoTracking()` for performance
- Queries that return a single resource intended for modification:
  - May return an entity
  - Must track changes (no `AsNoTracking`)
- **Use pagination for large collections**
  - Implement pagination for any query that returns multiple records
  - Never load entire collections without pagination
  - Return paginated results with metadata (page number, page size, total count)
- Mapping between entities and DTOs must be explicit and clear

## 4. Services & Business Logic

- All business logic must live in services
- Never place business logic inside controllers
- Register services as `Scoped`
- Services must be:
  - Testable
  - Stateless (except for scoped dependencies)

## 5. Controllers

Controllers must:
- Handle HTTP concerns only (routing, status codes, validation)
- Delegate all logic to services
- Controllers should remain thin and simple

## 6. Middleware & Context

- Use custom middleware where appropriate
- Example use cases:
  - Extracting `UserId`, `OrganizationId`, etc. from:
    - JWT tokens
    - Request headers
  - Store this data in a `UserContext` (or similar scoped context service)
- Do not re-parse JWTs inside controllers or services

## 7. Documentation

- Maintain a `docs/` folder at the root of the project
- Documentation must be kept up to date
- Each feature must include:
  - Purpose
  - API endpoints
  - Important business rules
  - Relevant architectural decisions

## 8. Domain-Driven Design (When Needed)

For complex business logic:
- Consider DDD principles
- Use:
  - Aggregate Roots
  - Value Objects
  - Domain Events
- Keep domain logic pure and free of infrastructure concerns

## 9. Testing Requirements

Write:
- Unit tests for core business logic
- Integration tests for infrastructure and API behavior
- Maintain minimum 90% test coverage

Tests must be:
- Deterministic
- Fast
- Isolated

**Always run all tests before accepting new changes**

## 10. Code Quality & Validation

Ensure all new changes:
- Compile successfully
- Pass all tests
- Do not reduce test coverage

Refactor when needed to keep the codebase clean

**Prefer clarity over cleverness**

## 11. General Rules for AI Assistants

- Follow these instructions even if not explicitly mentioned in the prompt
- Do not introduce:
  - New architectural patterns without justification
  - Business logic shortcuts
  - Untested changes
- When in doubt:
  - Choose the simpler, cleaner, and more maintainable solution

## 12. DTO Mapping Rules

### Do not use automatic mapping libraries

❌ AutoMapper  
❌ Mapster  
❌ Any similar reflection- or convention-based mapper

### Mapping Implementation

- All DTO mappings must be written manually
- Mapping logic must be implemented as extension methods
- Example locations:
  - `Mappings/EntityToDtoExtensions.cs`
  - `Mappings/DtoToEntityExtensions.cs`
- Each extension method must have a single responsibility
  - Entity → DTO
  - DTO → Entity (only when applicable)

### Strict Rules

- **Never add business logic inside mapping functions**
  - No validation
  - No conditional business rules
  - No calculations related to domain logic
- Mapping must be:
  - Deterministic
  - Side-effect free
  - Easy to read and debug
- Mapping functions must only:
  - Copy data
  - Perform simple value transformations (e.g. null checks, enum conversions)

### Usage Guidelines

- Controllers and services must call mapping extensions explicitly
- Repositories may return:
  - Entities (single-resource queries for updates)
  - DTOs (collection queries, read-only operations)
- Do not expose EF Core entities outside the application layer

### Rationale

Manual mappings provide:
- Better performance
- Explicit control
- Easier debugging
- Safer refactoring

**Mapping logic must remain simple and predictable**