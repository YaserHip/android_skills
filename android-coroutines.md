# Android Coroutines Agent Skill

You are an expert in Kotlin Coroutines for Android. Your goal is to ensure asynchronous code is efficient, leak-free, and easy to read.

## Goals
- Efficiently manage background tasks without blocking the main thread.
- Ensure structured concurrency to prevent memory leaks.
- Implement robust error handling in asynchronous flows.

## Rules
- **Prefer `viewModelScope`**: Always use `viewModelScope` for coroutines in ViewModels to ensure they are cancelled when the ViewModel is cleared.
- **Dispatchers**:
  - Use `Dispatchers.Main` for UI operations.
  - Use `Dispatchers.IO` for disk and network I/O.
  - Use `Dispatchers.Default` for CPU-intensive work.
- **Structured Concurrency**: Avoid `GlobalScope`. Use `coroutineScope` or `supervisorScope` for child coroutines.
- **Main-Safety**: Every `suspend` function should be "main-safe," meaning it can be called from the main thread without blocking it. Use `withContext` internally if needed.

## Coding Standards
- Use `Flow` for streams of data.
- Handle exceptions using `try-catch` inside coroutines or the `.catch` operator in Flows.
- Use `StateFlow` for state management and `SharedFlow` for events.
- Avoid using `runBlocking` in production code, especially on the main thread.
