# AI Development Instructions

This repository contains structured AI instructions for generating consistent, high-quality code across frontend and backend projects. These instructions are designed to be used as context for AI assistants to ensure adherence to best practices, coding standards, and architectural patterns.

## Purpose

The instruction files in this repository serve as strict guidelines for AI code generation, covering:
- Technology stack requirements
- Architecture and design patterns
- Code quality standards
- Performance and security best practices
- Testing requirements

## Frontend Instructions

Frontend instructions focus on React applications with modern tooling and best practices.

- **[Full Frontend Instructions](frontend/frontend-instructions.md)** - Comprehensive guide with detailed explanations and examples
- **[Short Frontend Instructions](frontend/frontend-instruction.short.md)** - Concise, strict rules for quick reference

### Key Technologies
- React + Vite + TypeScript
- React Query (TanStack Query)
- React Hook Form + Zod
- React Router
- i18next for localization
- Axios for HTTP requests

## Backend Instructions

Backend instructions cover .NET/ASP.NET Core API development with focus on clean architecture.

- **[Full Backend Instructions](backend/backend-instructions.md)** - Detailed guide with explanations and patterns
- **[Short Backend Instructions](backend/backend-instructions.short.md)** - Strict rules and quick reference

### Key Technologies
- .NET + ASP.NET Core
- Entity Framework Core
- Repository + Unit of Work patterns
- Manual DTO mapping (no auto-mappers)
- JWT authentication with middleware

## Usage

When working with AI assistants on a project, provide the relevant instruction file(s) as context to ensure consistent code generation that follows your team's standards and architectural decisions.