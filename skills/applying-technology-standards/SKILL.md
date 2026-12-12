---
name: applying-technology-standards
description: Applies Aidan's preferred technology stack and tooling defaults. Use whenever selecting, recommending, evaluating, adding, replacing, or configuring languages, frameworks, libraries, databases, caches, messaging, API tooling, builds, tests, task runners, CI/CD, infrastructure, observability, dependency updates, or release tooling during design, scaffolding, and implementation.
---

# Applying technology standards

Apply Aidan's default technology choices when a task leaves a choice open. This skill supports other workflows; it does not replace their investigation or design steps.

## Work with other skills

Use these standards during `designing-system-architecture`, `designing-apis`, and `designing-databases`, and whenever implementation work selects, evaluates, adds, replaces, or configures technology.

Keep the owning workflow responsible for requirements, trade-offs, compatibility, official documentation, and implementation. Use `using-the-browser` when official documentation or a service console requires browser interaction.

## Apply the defaults

Use this order of precedence for technology decisions:

1. Follow the user's explicit instructions.
2. Preserve an existing project's established choices unless the user requests a migration.
3. Use the defaults in this skill when the choice is open.

Add a technology only when the task needs it. Do not introduce infrastructure, services, packages, or release processes merely to match the preferred stack. Before choosing or using a technology, verify the relevant version, installation, supported APIs, runtime compatibility, and limits in its official documentation.

## Data and messaging

- Use PostgreSQL for relational databases.
- Use explicit SQL migrations and connection pooling for database-backed applications.
- Use Valkey for caching.
- Use NATS for messaging.
- Use NATS JetStream for durable messaging, work queues, and message replay. Do not add a separate queue product when JetStream meets the requirements.

## Infrastructure and delivery

- Use OpenTofu for infrastructure as code.
- Use GitHub Actions for CI/CD.
- Use GitHub environments with environment-scoped secrets and variables.
- Use GitHub Actions OIDC instead of long-lived cloud credentials when the target platform supports it.
- Use Just as the task runner.
- Package deployable services as Docker or OCI images.
- Use Docker Compose for local service dependencies.
- Use OpenTelemetry for telemetry.
- Use Renovate for automated dependency updates.

## TypeScript

- Use Node.js as the runtime for server applications and command-line tools.
- Enable strict TypeScript settings.
- Use pnpm for package management and pnpm workspaces for monorepos.
- Use extensionless imports in TypeScript source files.
- Use tsdown to build TypeScript projects.
- Use Vitest for tests.
- Use ESLint and Prettier for linting and formatting.
- With ESLint, apply `tseslint.configs.strictTypeChecked` and `tseslint.configs.stylisticTypeChecked` to TypeScript files. Set `languageOptions.parserOptions.projectService: true` for type information.
- Run `eslint . --max-warnings 0` so warnings fail the lint check.
- Use `@t3-oss/env-core` with dotenv to load and validate environment variables in applications.
- Use Commander for command-line interfaces.
- Use Hono for HTTP APIs.

## Rust

- Use the stable Rust toolchain.
- Use Tokio for asynchronous applications.
- Use Axum for HTTP APIs.
- Use Serde for serialization.
- Use SQLx with PostgreSQL.
- Use envy with dotenv to load and validate environment variables.
- Use Clap for command-line interfaces.
- Use tracing for structured diagnostics.
- Use rustfmt and Clippy for formatting and linting.
- With Clippy, enable `clippy::pedantic` alongside the default lints by setting `pedantic = "warn"` in `[lints.clippy]` in `Cargo.toml`. Select individual `clippy::restriction` lints as needed; leave the full group disabled.
- Run `cargo clippy --workspace --all-targets -- -D warnings` so warnings fail the lint check.

## API contracts

- Use an OpenAPI specification as the source of truth for HTTP API contracts.
- Generate server code and client code from the specification.
- Change the specification first when an API contract changes. Do not maintain duplicate handwritten request, response, or client contracts when generated equivalents are suitable.
- Select a maintained generator that supports the project's language and framework after checking its official documentation.

## Releases

- Use release-please for applications, services, and application monorepos.
- Use Changesets (`@changesets/cli`) to version and release publishable TypeScript libraries.
- In repositories containing different artifact types, apply the release tool according to the artifact being released and avoid overlapping ownership of the same version or changelog.
