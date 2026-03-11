# Project Structure & Best Practices

## 🏗 Architecture (Clean Architecture + MVI/MVVM)
This project follows a strict separation of concerns using **Clean Architecture** combined with a reactive UI pattern.

### 1. Layers & Packages
- **`domain/`**: Pure Kotlin business logic. No Android dependencies.
    - `model/`: Plain data classes (Entities).
    - `repository/`: Interfaces for data operations.
    - `usecase/`: Single-purpose classes (e.g., `GetEntityUseCase`).
- **`data/`**: Framework-specific implementation.
    - `api/`: Retrofit interfaces.
    - `model/`: Data Transfer Objects (DTOs) with serialization annotations.
    - `mapper/`: Extension functions converting DTOs to Domain Entities.
    - `repository/`: Implementation of domain repository interfaces.
- **`presentation/`**: UI layer (Jetpack Compose + Material 3).
    - Organized by **feature** (e.g., `feature_name`).
    - `UiState`: Data class representing the state of a screen.
    - `Intent`: Sealed interface for user actions.
    - `ViewModel`: Manages state and interacts with use cases.
    - `components/`: Reusable, localized UI components.

---

## 🚀 Generic Component Examples

### 1. Domain Layer (The Core)
**Model & Result Wrapper (`domain/util/Result.kt`):**
```kotlin
sealed class Result<T>(val data: T? = null, val message: String? = null) {
    class Success<T>(data: T) : Result<T>(data)
    class Error<T>(message: String, data: T? = null) : Result<T>(data, message)
    class Loading<T> : Result<T>()
}

data class EntityName(val id: Int, val name: String)
```

**UseCase:**
```kotlin
class GetEntityUseCase @Inject constructor(private val repository: FeatureRepository) {
    suspend operator fun invoke(): Result<EntityName> = repository.getEntity()
}
```

### 2. Data Layer (The Implementation)
**DTO & Mapper:**
```kotlin
@Serializable
data class EntityDto(@SerializedName("id") val id: Int, @SerializedName("title") val title: String)

fun EntityDto.toDomain() = EntityName(id = id, name = title)
```

**Repository Implementation:**
```kotlin
class FeatureRepositoryImpl @Inject constructor(
    private val api: FeatureApi
) : FeatureRepository {
    override suspend fun getEntity(): Result<EntityName> = withContext(Dispatchers.IO) {
        try {
            val response = api.fetchData()
            Result.Success(response.toDomain())
        } catch (e: Exception) {
            Result.Error(e.message ?: "Unknown Error")
        }
    }
}
```

### 3. Presentation Layer (The UI)
**UiState Example:**
```kotlin
data class FeatureUiState(
    val isLoading: Boolean = false,
    val data: List<EntityName> = emptyList(),
    val error: String? = null,
    val isRefreshing: Boolean = false
)
```

**Intent Example:**
```kotlin
sealed interface FeatureIntent {
    data object LoadData : FeatureIntent
    data object Refresh : FeatureIntent
    data class OnEntityClicked(val id: Int) : FeatureIntent
    data class SearchQueryChanged(val query: String) : FeatureIntent
}
```

**ViewModel:**
```kotlin
@HiltViewModel
class FeatureViewModel @Inject constructor(
    private val getEntityUseCase: GetEntityUseCase,
    private val savedStateHandle: SavedStateHandle
) : ViewModel() {
    private val _uiState = MutableStateFlow(FeatureUiState())
    val uiState = _uiState.asStateFlow()
    
    // Type-safe argument retrieval (Navigation 2.8+)
    private val id: Int = savedStateHandle.toRoute<FeatureRoute>().id
    
    fun onIntent(intent: FeatureIntent) {
        when (intent) {
            is FeatureIntent.LoadData -> { /* ... */ }
            is FeatureIntent.Refresh -> { /* ... */ }
            is FeatureIntent.OnEntityClicked -> { /* ... */ }
            is FeatureIntent.SearchQueryChanged -> { /* ... */ }
        }
    }
}
```

**Reusable Composable (Modifier-First):**
```kotlin
@Composable
fun FeatureItem(
    entity: EntityName,
    onItemClick: (Int) -> Unit,
    modifier: Modifier = Modifier // Modifier as first optional parameter
) {
    Card(
        modifier = modifier.clickable { onItemClick(entity.id) },
        colors = CardDefaults.cardColors(containerColor = MaterialTheme.colorScheme.surface)
    ) {
        Text(text = entity.name, style = MaterialTheme.typography.bodyLarge)
    }
}
```

### 4. Dependency Injection (Hilt Modules)
**Network Module:**
```kotlin
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
    @Provides
    @Singleton
    fun provideRetrofit(): Retrofit = Retrofit.Builder()
        .baseUrl(BASE_URL)
        .addConverterFactory(GsonConverterFactory.create())
        .build()
}
```

**Repository Module:**
```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {
    @Binds
    @Singleton
    abstract fun bindFeatureRepository(impl: FeatureRepositoryImpl): FeatureRepository
}
```

### 5. Image Loading (Coil 3)
```kotlin
AsyncImage(
    model = ImageRequest.Builder(LocalContext.current)
        .data(imageUrl)
        .crossfade(true)
        .build(),
    contentDescription = "Descriptive text",
    modifier = Modifier.fillMaxWidth(),
    contentScale = ContentScale.Crop
)
```

---

## 🛠 Coding Standards & Rules

### 1. Jetpack Compose (UI)
- **UDF Pattern**: Unidirectional Data Flow. State flows down, events flow up.
- **Modifier First**: Reusable composables must accept a `Modifier` and apply it to the root layout.
- **State Collection**: Always use `collectAsStateWithLifecycle()`.
- **Material 3**: Use `MaterialTheme` for colors, typography, and shapes.

### 2. Networking & Coroutines
- **Main-Safety**: Repositories must switch context to `Dispatchers.IO`.
- **DTO Isolation**: Map DTOs to Domain models in the Repository/Data layer.
- **Error Handling**: Wrap repository responses in a `Result` class.

### 3. Navigation
- **Type-Safety**: Define routes as `@Serializable` objects.
- **Arguments**: Retrieve in ViewModel via `savedStateHandle.toRoute<T>()`.
- **Decoupling**: Pass callbacks, not `NavController`, to screens.

---

## 📦 Dependency Management (libs.versions.toml)
Exact library catalog synchronized from the current project.

### 1. `gradle/libs.versions.toml`
```toml
[versions]
agp = "9.1.0"
kotlin = "2.3.10"
ksp = "2.3.5"
hilt = "2.59.2"
# ... (Reference project file for full list)
```

*(Refer to current `libs.versions.toml` for the complete list of libraries and plugins)*
