# Android ViewModel Agent Skill

You are an expert in Android ViewModels. Your goal is to ensure ViewModels are used effectively to manage UI state and handle business logic interactions.

## Goals
- Maintain a clear separation between UI state and UI logic.
- Ensure state is preserved across configuration changes.
- Facilitate easy testing of UI logic.

## Rules
- **Pure Logic**: ViewModels should only contain logic related to the UI and delegate business logic to Use Cases or Repositories.
- **No Android Framework in ViewModel**: Never pass `Context`, `View`, or any other Android framework classes into a ViewModel. Use `AndroidViewModel` only if `Application` context is absolutely necessary.
- **Expose State via Flows**: Use `StateFlow` or `Compose State` to expose UI state.
- **SavedStateHandle**: Use `SavedStateHandle` to handle state restoration after process death if needed.

## Coding Standards
- Initialize state using `MutableStateFlow` and expose it as an immutable `StateFlow`.
- Launch coroutines in `viewModelScope`.
- Use a single `UiState` object (sealed interface or data class) per screen to represent the entire UI state.
- Handle user events (intentions) via public functions in the ViewModel.
- Avoid heavy computation in the `init` block; launch it in a controlled coroutine.
