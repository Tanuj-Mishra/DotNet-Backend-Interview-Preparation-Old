# EmployeeOrderManagement

A fresh .NET 10 backend learning application built incrementally as part of the .NET Backend Interview Preparation program.

## Purpose
Use one evolving application to practice C#, ASP.NET Core, dependency injection, middleware, REST API design, PostgreSQL, EF Core, authentication, testing, concurrency, messaging, caching and deployment.

## Initial architectural direction
Start as a modular monolith. Do not introduce microservices, RabbitMQ or Redis until the relevant concepts have been studied and there is a clear reason to add them.

## Planned modules
- Employees
- Departments
- Identity / Authentication
- Orders
- Notifications (later)
- Reporting (later)

## Initial technology choices
- .NET 10
- C#
- ASP.NET Core Web API
- PostgreSQL
- EF Core (introduced at the EF Core stage)
- xUnit (introduced at the testing stage)

## Initial setup
Create the API project using the commands in the preparation plan. Keep secrets out of source control and use user-secrets or environment variables for local configuration.

## Engineering rules
- Build incrementally; avoid premature abstractions.
- Use DTOs at API boundaries.
- Validate input and handle errors consistently.
- Add tests as testing is covered.
- Record meaningful architecture decisions in `docs/decisions/`.
