# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project state

This is a Spring Boot skeleton for a user registration backend. Only the generated application entry point and a placeholder context-load test exist so far — no controllers, services, repositories, or domain models have been added yet. The stack is fixed by `pom.xml`: Spring Boot 4.1.1, Java 25, Spring Web MVC, Spring Data MongoDB, Bean Validation, and Lombok.

## Commands

Use the Maven wrapper (`mvnw` on bash/Git Bash, `mvnw.cmd` on cmd/PowerShell) — no globally installed Maven is required.

- Run the app: `./mvnw spring-boot:run`
- Run all tests: `./mvnw test`
- Run a single test class: `./mvnw test -Dtest=UserRegistrationBackendApplicationTests`
- Build a jar: `./mvnw clean package`

## Architecture

The codebase follows a layered Controller / Service / Repository structure:

- **Controller** — handles HTTP routing only; contains no business logic. Delegates to a Service.
- **Service** — owns business logic.
- **Repository** — owns data access (Spring Data MongoDB).

## API

Controllers use DTOs for HTTP request and response bodies rather than exposing domain/entity objects directly.

## Testing

Integration tests run against an embedded MongoDB (`de.flapdoodle.embed.mongo`) rather than a real database — no external MongoDB instance is needed to run the test suite. The embedded server version is pinned via `de.flapdoodle.mongodb.embedded.version` in `src/test/resources/application.properties`, independent of the driver version used by `src/main/resources/application.properties`.

Test stack: JUnit 5, Mockito, and Spring Boot Test.

## Security

Passwords must never be stored in plaintext — only as a hash.

Claude must never:
- Store passwords in plaintext.
- Commit secrets, passwords, API keys, or credentials.
