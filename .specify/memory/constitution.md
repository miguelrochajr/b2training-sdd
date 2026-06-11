# Project Constitution — Django REST Framework API

## Core Stack

This project is a backend API built with:

* Django
* Django REST Framework
* PostgreSQL
* Redis
* Celery
* Docker / Docker Compose

All implementation decisions MUST respect this stack unless a formal constitution amendment is approved.

---

## I. API-First Design

All business capabilities MUST be exposed through explicit, versioned REST APIs.

* API routes MUST be grouped by domain.
* Public APIs MUST be documented.
* Breaking changes MUST require a new API version.
* Serializers MUST define all input/output contracts.
* Views MUST avoid business logic.

**Rationale:** The API is the product boundary. Clear contracts reduce coupling and make clients safer to evolve.

---

## II. Domain Logic Belongs Outside Views

Business rules MUST NOT live inside DRF views, viewsets, serializers, Celery tasks, or models when they grow beyond simple persistence concerns.

Business logic SHOULD live in:

* services
* selectors
* domain modules
* use-case/application-layer functions

Views are responsible for HTTP orchestration only.

**Rationale:** Keeping domain logic isolated improves testability, reuse, and maintainability.

---

## III. PostgreSQL Is the Source of Truth

PostgreSQL is the canonical persistence layer.

* All durable business data MUST be stored in PostgreSQL.
* Database schema changes MUST be made through Django migrations.
* Raw SQL SHOULD be avoided unless justified by performance or database-specific capabilities.
* Foreign keys, constraints, indexes, and transactions MUST be used intentionally.
* Data integrity MUST NOT rely only on application code.

**Rationale:** Data correctness belongs as close to the database as possible.

---

## IV. Redis Is Ephemeral Infrastructure

Redis MUST be used only for ephemeral concerns:

* cache
* Celery broker/result backend when applicable
* distributed locks when justified
* rate limiting or temporary state

Redis MUST NOT be treated as a durable database.

**Rationale:** Redis is optimized for speed, not long-term business persistence.

---

## V. Celery for Background Work

Long-running, retryable, scheduled, or external-integration-heavy operations MUST run through Celery.

Celery tasks MUST:

* be idempotent whenever possible
* have explicit retry behavior
* log meaningful execution context
* avoid direct HTTP request assumptions
* delegate business logic to services
* never silently swallow exceptions

**Rationale:** Background jobs must be reliable, observable, and safe to retry.

---

## VI. Docker-First Development

The project MUST run locally through Docker Compose.

The local environment MUST include:

* Django API service
* PostgreSQL service
* Redis service
* Celery worker
* Celery beat when scheduled jobs exist

Developers SHOULD NOT need to install PostgreSQL, Redis, or Celery directly on the host machine.

**Rationale:** Docker guarantees reproducible environments across development, CI, and deployment.

---

## VII. Environment-Based Configuration

Configuration MUST be externalized through environment variables.

Secrets MUST NOT be committed to the repository.

Required configuration includes:

* database URL or database credentials
* Redis URL
* Django secret key
* allowed hosts
* CORS/CSRF origins
* debug mode
* external service credentials

`.env.example` MUST be maintained and safe to commit.

**Rationale:** Environment-based configuration enables secure and portable deployments.

---

## VIII. Testing Is Mandatory

Every feature MUST include automated tests.

Minimum expectations:

* unit tests for domain logic
* API tests for endpoints
* integration tests for database behavior
* Celery task tests for background workflows
* permission/authentication tests for protected resources

A feature is not complete unless its tests pass.

**Rationale:** Tests are the executable proof that the specification was implemented correctly.

---

## IX. Security by Default

The project MUST follow secure defaults.

Required standards:

* authentication required by default for protected resources
* object-level permissions where applicable
* input validation through serializers or explicit validators
* no sensitive data in logs
* no secrets in source control
* secure CORS/CSRF configuration
* rate limiting for sensitive endpoints when needed
* dependency updates monitored regularly

**Rationale:** Security must be designed into the system, not added after implementation.

---

## X. Observability and Operational Readiness

Production behavior MUST be observable.

The application MUST provide:

* structured logs
* meaningful error messages without leaking sensitive data
* health check endpoints
* database connectivity checks
* Redis connectivity checks
* Celery worker monitoring strategy
* clear operational documentation

**Rationale:** A system that cannot be observed cannot be operated reliably.

---

## XI. Performance and Scalability

Performance-sensitive features MUST be designed deliberately.

Required practices:

* avoid N+1 queries
* use `select_related` and `prefetch_related` when appropriate
* add indexes for frequent filters, joins, and ordering
* cache only when correctness is preserved
* paginate list endpoints
* move heavy work to Celery
* measure before optimizing complex paths

**Rationale:** Django and PostgreSQL scale well when query behavior is explicit and controlled.

---

## XII. Code Quality Standards

Code MUST be readable, typed where useful, and consistently formatted.

Required standards:

* clear module boundaries
* meaningful names
* small functions
* no duplicated business rules
* linting and formatting in CI
* type hints for service-layer code where practical
* no dead code
* no large god modules

**Rationale:** Maintainability is a feature.

---

## XIII. Spec-Driven Workflow

All significant work MUST follow the Spec Kit flow:

1. Constitution
2. Specification
3. Clarification
4. Plan
5. Tasks
6. Implementation
7. Analysis / validation

Feature specifications MUST describe what and why before implementation details.

Implementation plans MUST document:

* affected apps/modules
* data model changes
* API contracts
* Celery tasks
* cache strategy
* security considerations
* migration strategy
* test strategy

**Rationale:** Specifications are the source of truth for development decisions.

---

## XIV. Governance

This constitution overrides ad-hoc implementation preferences.

Changes to this constitution require:

* clear justification
* impact assessment
* approval by the technical owner
* update to dependent templates/specs when necessary

All specs, plans, tasks, and code reviews MUST verify compliance with this constitution.

**Version:** 1.0.0
**Ratified:** 2026-06-11
**Last Amended:** 2026-06-11

[1]: https://github.com/github/spec-kit?utm_source=chatgpt.com "github/spec-kit: 💫 Toolkit to help you get started with ..."
