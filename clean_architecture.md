# Clean Architecture Guidelines

## Architecture Overview
This project follows Clean Architecture principles to ensure separation of concerns, scalability, and testability.

### 1. Domain Layer (Core)
- **Entities**: Business models (e.g., `Movie`). No framework dependencies (Moshi, Room, etc.).
- **Repositories**: Interfaces defining data operations.
- **Use Cases**: Individual business logic components. Named as `ActionEntityUseCase` (e.g., `GetPopularMoviesUseCase`).
- **Rule**: Pure Kotlin. Zero dependencies on Android or external libraries.

### 2. Data Layer (Implementation)
- **DTOs**: Data Transfer Objects for API/DB (e.g., `MovieDto`). Use suffix `Dto`.
- **Repositories Implementation**: Implements Domain repository interfaces.
- **Mappers**: Functions to convert DTOs to Domain Entities. Usually extension functions in a `mapper` package.
- **Data Sources**: Retrofit interfaces, Room DAOs.

### 3. Presentation Layer (UI)
- **ViewModels**: Manage UI State and interact with Use Cases.
- **UI State**: Sealed interfaces or data classes representing the screen state.
- **Composables**: Pure UI components.
- **Package structure**: Group by feature (e.g., `presentation.feed`, `presentation.details`).

## Dependency Rules
- **Inner layers do not depend on outer layers.**
- `Presentation` -> `Domain`
- `Data` -> `Domain`
- `Domain` has no dependencies on `Presentation` or `Data`.

## Error Handling
- Use `Result` wrappers or custom `Resource` classes to propagate errors from Data to Presentation.
- Map technical errors (HTTP 404) to domain-specific errors in the Data layer.
