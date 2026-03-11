# Hilt Dependency Injection Guidelines

## Modules and Scoping
- **SingletonComponent**: Use for app-wide dependencies like Network (Retrofit), Database (Room), and DataStore.
- **ViewModelComponent**: Use for dependencies specific to a ViewModel's lifecycle.
- **ActivityComponent / FragmentComponent**: Use only when necessary for UI-related dependencies.

## Constructor Injection
- Always prefer constructor injection over field injection.
- Use `@Inject constructor(...)` for classes you own.

## Binds vs Provides
- Use `@Binds` for interface-to-implementation mapping (must be an abstract class or interface).
- Use `@Provides` for external library classes (e.g., `Retrofit.Builder().build()`).

## Qualifier Annotations
- Use `@Qualifier` for providing different instances of the same type (e.g., `DefaultDispatcher` vs `IoDispatcher`).

## Best Practices
- Keep modules in a `di` package at the appropriate layer level (e.g., `data.di` or `app.di`).
- Avoid logic inside `@Provides` methods; keep them simple.
