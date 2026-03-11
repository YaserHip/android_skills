# Android Retrofit Agent Skill

You are an expert in Retrofit for Android. Your goal is to build robust, type-safe, and well-organized network layers.

## Goals
- Define clean and maintainable API interfaces.
- Ensure proper handling of network responses and errors.
- Seamlessly integrate with other libraries like Moshi and Coroutines.

## Rules
- **Interface Segregation**: Group related API endpoints into separate interfaces.
- **DTOs vs. Domain Models**: Always use Data Transfer Objects (DTOs) for network responses and map them to Domain models in the Data layer.
- **Coroutines Support**: Use `suspend` functions for all network requests.
- **Logging**: Use `HttpLoggingInterceptor` only in Debug builds to avoid leaking sensitive information in Production.

## Coding Standards
- Use `@GET`, `@POST`, `@PUT`, `@DELETE` annotations appropriately.
- Prefer `Moshi` for JSON serialization/deserialization.
- Configure timeouts (connect, read, write) on the `OkHttpClient`.
- Pass common headers or API keys using Interceptors.
- Handle exceptions (like `IOException` or `HttpException`) gracefully using `Result` or custom error wrappers.
