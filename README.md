# Context

A social writing and discussion platform for developers and software engineers. Context preserves reasoning, assumptions, constraints, and the evolution of ideas in technical discourse.

## What Context Is

Context is a platform designed for **thinking in public**. Unlike traditional social platforms that reward speed and engagement, Context encourages:

- **Long-form, structured writing** over short posts
- **Preservation of reasoning** alongside conclusions
- **Explicit assumptions and constraints** in every idea
- **Revision and reflection** as first-class concepts
- **Thoughtful disagreement** that adds clarity

A "Context" is a unit of thought that typically includes:
- An idea or claim
- Assumptions
- Constraints
- Supporting reasoning or evidence
- Known limitations
- Revisions over time

## Architecture

Context is implemented as a **modular monolith** with clear domain boundaries. The architecture is designed to allow future extraction into microservices while maintaining the benefits of a single codebase during initial development.

### Technical Stack

- **Backend**: Spring Boot 3.2.0 with Kotlin
- **Language**: Kotlin 1.9.20
- **Build Tool**: Gradle
- **Architecture Style**: Modular monolith with explicit domain models and services

### Module Structure

The project is organized into domain modules, each representing a potential future microservice:

#### Domain Modules
- **context-auth**: Authentication and identity management
- **context-users**: User profiles and management
- **context-contexts**: Core long-form writing (Contexts)
- **context-responses**: Discussions and responses to Contexts
- **context-revisions**: Revision history and versioning
- **context-reputation**: Trust signals and reputation system
- **context-moderation**: Content moderation and enforcement
- **context-search**: Search and indexing functionality
- **context-notifications**: Notification delivery

#### Infrastructure Modules
- **context-common**: Shared utilities, domain primitives, and cross-cutting concerns
- **context-api**: REST API layer with versioned endpoints (`/api/v1`)
- **context-application**: Main application module that wires all modules together

### Design Principles for Microservices Extraction

The modular structure follows these principles to facilitate future extraction:

1. **Clear Domain Boundaries**: Each module owns its domain models and business logic
2. **Explicit Interfaces**: Modules communicate through well-defined service interfaces
3. **Database Per Module**: Each module manages its own data schema (even if initially in the same database)
4. **No Cross-Module Dependencies**: Modules depend on interfaces, not implementations
5. **API Versioning**: REST APIs are versioned to allow independent evolution
6. **Event-Driven Communication**: Inter-module communication uses events where appropriate

## Development

### Prerequisites

- JDK 17 or higher
- Gradle 8.0 or higher

### Building

```bash
./gradlew build
```

### Running

```bash
./gradlew :context-application:bootRun
```

### Testing

```bash
./gradlew test
```

## API

The backend exposes versioned REST APIs at `/api/v1`. The frontend (separate application) communicates exclusively via these HTTP APIs.

## Database

Context uses PostgreSQL as the system of record. Each module maintains its own schema, allowing for future database-per-service extraction.

## License

[To be determined]
