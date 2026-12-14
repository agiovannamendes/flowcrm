
# FlowCRM — Engineering Guidelines

## 1. Project Overview

FlowCRM is a CRM platform designed for customer management,
sales pipelines and commercial operations.

The project follows an incremental architecture, starting
with a modular monolith and evolving towards distributed
services when technically justified.

## 2. Project Principles

- Maintain separation of responsibilities.
- Follow SOLID and Clean Code principles.
- Prefer simplicity over unnecessary complexity.
- Preserve existing business rules.
- Maintain traceability between requirements, implementation
  and tests.
- Do not introduce features outside the approved scope.
- Do not represent planned functionality as implemented.

## 3. Technology Stack

### Backend

- Java 21 LTS (proposed baseline)
- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate
- Spring Security
- JWT
- Bean Validation
- Maven
- REST APIs
- OpenAPI and Swagger

### Frontend

- HTML5
- CSS3
- JavaScript
- TypeScript
- React
- Next.js
- Tailwind CSS

### Database

- Microsoft SQL Server
- T-SQL
- Flyway
- Microsoft JDBC Driver

### Testing and Quality

- JUnit
- Mockito
- Cucumber
- Testcontainers
- Playwright
- JaCoCo
- SonarQube Community Build
- Test-Driven Development (TDD)
- Behavior-Driven Development (BDD)

### Distributed Architecture

- Java and Spring Boot
- Node.js
- Apache Kafka
- Kafka Streams
- Spring Cloud Gateway
- Synchronous and asynchronous communication

### Infrastructure and DevOps

- Docker
- Docker Compose
- Kubernetes
- Git
- GitHub
- GitHub Actions
- Jenkins
- Nexus Repository Community Edition
- GitLab CI/CD

### Cloud and Observability

- AWS
- Microsoft Azure
- Google Cloud
- OpenShift
- Spring Boot Actuator
- Micrometer
- Prometheus
- Grafana
- OpenTelemetry

Cloud providers must be evaluated before selection.
Distributed services and advanced infrastructure are
incremental architecture goals, not MVP prerequisites.

### Corporate Laboratories

- Jakarta EE
- JVM and Garbage Collection
- JAR, WAR and EAR
- IBM WebSphere
- JBoss EAP
- WildFly
- Bamboo
- StarTeam

Commercial technologies must only be explored through
authorized free editions, laboratories or alternatives.

## 4. Repository Structure

- backend/ — Java backend application
- frontend/ — Next.js frontend application
- services/ — Distributed services
- infrastructure/ — Infrastructure configuration
- docs/ — Technical and functional documentation
- labs/ — Isolated technology laboratories
- scripts/ — Automation scripts
- .github/ — GitHub configurations and workflows

Do not introduce unnecessary directories or dependencies.

## 5. Backend Architecture

The initial backend must follow a modular monolith
architecture organized by business domain.

Business modules:

- auth
- users
- clients
- opportunities
- pipeline
- tasks
- notes
- history
- dashboard

Each module may contain:

- controller
- service
- repository
- entity
- dto
- mapper
- exception

Controllers must not contain business logic.

Services must coordinate use cases, business rules,
authorization and transaction boundaries.

Repositories must be responsible for data persistence.

Entities must not be exposed directly through REST APIs.

DTOs must define API input and output contracts.

Avoid circular dependencies between business modules.

## 6. Coding Standards

- Use English for technical identifiers.
- Use PascalCase for Java classes and interfaces.
- Use camelCase for methods and variables.
- Use UPPER_SNAKE_CASE for constants.
- Use snake_case for database tables and columns.
- Use constructor-based dependency injection.
- Avoid duplicated business logic.
- Avoid unnecessary abstractions.
- Maintain clear and meaningful naming.
- Use comments when they explain relevant decisions.
- Preserve existing formatting conventions.

## 7. Database Standards

- Use SQL Server as the primary relational database.
- Use Flyway for database migrations.
- Never modify applied migrations in shared environments.
- Do not use Hibernate automatic schema updates.
- Use UUID identifiers.
- Use BigDecimal for monetary values.
- Preserve referential integrity.
- Maintain explicit transaction boundaries.
- Use parameterized database queries.
- Avoid destructive operations on historical records.
- Use synthetic data for development and demonstrations.
- Validate physical types and constraints against the DER.

## 8. API Standards

- Follow REST architectural principles.
- Use the /api base path.
- Exchange data using JSON.
- Use appropriate HTTP status codes.
- Validate request payloads.
- Implement consistent error responses.
- Support pagination and filtering when applicable.
- Maintain the OpenAPI specification.
- Do not introduce incompatible contract changes without
  documentation and approval.

## 9. Security Standards

- Apply authentication and authorization on the backend.
- Follow the principle of least privilege.
- Never store passwords in plain text.
- Never expose password hashes.
- Never commit credentials, API keys or access tokens.
- Keep secrets outside source code.
- Validate all external input.
- Protect against unauthorized resource access.
- Preserve historical records and audit information.
- Avoid logging sensitive information.
- Use HTTPS for external deployments.
- Validate inactive users and restricted operations.

Session duration, revocation, token storage and detailed
authorization policies must follow approved security ADRs.

## 10. Business Rules

The application must comply with the approved functional
requirements and business rules.

Core domains include:

- Team management
- Customer management
- Opportunity management
- Sales pipelines
- Tasks and follow-ups
- Notes
- Activity history
- Dashboard indicators

Do not invent new business rules.

When requirements are ambiguous, identify the ambiguity
before implementing the affected behavior.

## 11. Testing Standards

Every implementation must include applicable tests.

- Unit tests for business rules.
- Integration tests for persistence and API behavior.
- Security tests for authentication and authorization.
- Contract tests for API compatibility.
- End-to-end tests for critical business flows.
- Regression tests for corrected defects.

Do not remove or weaken tests to make a build pass.

Do not claim tests passed unless they were executed
successfully.

## 12. Git Workflow

Permanent branches:

- main: stable releases
- dev: development integration

Task branches must originate from the updated dev branch.

Branch naming conventions:

- feat/flow-NNN-description
- fix/flow-NNN-description
- docs/flow-NNN-description
- test/flow-NNN-description
- refactor/flow-NNN-description
- chore/flow-NNN-description

Pull Requests must target dev unless explicitly approved
as a release or repository initialization.

Do not push directly to main or dev during normal
development.

Do not force-push shared branches.

Do not commit, push, merge or delete branches without
explicit authorization.

## 13. Commit Standards

Follow Conventional Commits.

Examples:

- feat(clients): implement client registration
- fix(auth): reject inactive users
- docs(architecture): update system architecture
- test(opportunities): validate closing rules
- refactor(tasks): simplify task validation
- chore(project): initialize repository structure

Commits must represent coherent changes.

## 14. Documentation Standards

Maintain professional engineering documentation.

Documentation must reflect:

- Functional requirements
- Non-functional requirements
- Business rules
- Acceptance criteria
- BPMN processes
- System architecture
- Database model
- API contracts
- Security architecture
- Test strategy
- Architecture Decision Records (ADRs)

Technical documentation may be written in Portuguese.
Code identifiers and commit messages must use English.

Distinguish implemented, tested, proposed and planned
functionality.

## 15. Task Execution

Before modifying code:

1. Identify the corresponding FLOW task.
2. Review applicable requirements and business rules.
3. Review existing code and architecture.
4. Identify dependencies and acceptance criteria.
5. Report ambiguities and blocking decisions.

During implementation:

1. Limit changes to the task scope.
2. Follow project standards.
3. Preserve unrelated functionality.
4. Add applicable tests.
5. Update affected documentation.

After implementation:

1. Review the changes.
2. Execute available validation commands.
3. Report test results and limitations.
4. Identify modified files.
5. Suggest an appropriate commit message.

Do not automatically execute destructive commands or
external publishing operations.

## 16. Financial Restrictions

Project budget: R$ 0.00.

- Use free and open-source technologies whenever possible.
- Respect software license terms.
- Do not purchase commercial licenses.
- Do not create billable cloud resources.
- Do not activate paid subscriptions.
- Do not exceed free-tier limits.
- Prefer local infrastructure when free hosting is not viable.

Any technology requiring payment must be replaced by a
free alternative or excluded from the implementation.

## 17. Definition of Done

A task is considered complete when:

- Acceptance criteria are satisfied.
- Applicable business rules are preserved.
- Code follows project standards.
- Applicable tests have passed.
- Documentation is updated.
- Security implications have been reviewed.
- No secrets are included.
- Changes are ready for review.
- Evidence and remaining limitations are recorded.

## 18. Project Governance

Approved requirements, business rules and architecture
decisions are the source of truth.

Proposed ADRs must not be treated as approved decisions.

When conflicts are identified between documentation,
implementation and requirements, report them before
changing the affected behavior.

Do not change the project scope, technology stack,
architecture or security policies without authorization.
