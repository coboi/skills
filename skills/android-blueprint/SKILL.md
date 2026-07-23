---
name: android-blueprint
description: Standard architecture guidelines, best practices, Don'ts, and Out of Scope boundaries for an AI agent to build modern, scalable, production-ready, offline-first Android applications using Kotlin, Jetpack Compose, Clean 3-Layer Architecture, Multi-Module architecture (:feature:api/impl & :core), Gradle Convention Plugins, Hilt, Room, DataStore, and Testing strategies.
---

# Skill: Android Blueprint

This skill serves as the official technical blueprint and instruction set for an AI Agent to architect, structure, and implement modern, production-ready Android applications following Google's official Android Architecture Guidance.

---

## Official Documentation & Reference Links

AI Agents should consult Google's official documentation for further reference:
- Official App Architecture Guide: https://developer.android.com/jetpack/guide
- UI Layer Architecture Guide: https://developer.android.com/jetpack/guide/ui-layer
- Domain Layer Architecture Guide: https://developer.android.com/jetpack/guide/domain-layer
- Data Layer Architecture Guide: https://developer.android.com/jetpack/guide/data-layer
- Modularization Strategy Guide: https://developer.android.com/topic/modularization
- Navigation in Compose Guide: https://developer.android.com/guide/navigation
- Room Persistence Library: https://developer.android.com/training/data-storage/room
- Proto DataStore Guide: https://developer.android.com/topic/libraries/architecture/datastore
- WorkManager Background Processing: https://developer.android.com/topic/libraries/architecture/workmanager

---

## 1. Core Principles and Architecture Rules

When building or refactoring any Android application, the AI Agent must strictly adhere to 3 core principles defined in the [Official Android Architecture Guidance](https://developer.android.com/jetpack/guide):

### A. Unidirectional Data Flow (UDF) and Reactive Streams
- Data flows up via reactive Kotlin `Flow` streams (see [UI Layer Guide](https://developer.android.com/jetpack/guide/ui-layer#udf)).
- User events and actions flow down via Kotlin function calls or lambda callbacks.
- The UI Layer declaratively reacts to UI state emissions exposed by ViewModels via `StateFlow`.

### B. Offline-First Architecture (Single Source of Truth)
- Local persistent storage ([Room Database](https://developer.android.com/training/data-storage/room) and [Proto DataStore](https://developer.android.com/topic/libraries/architecture/datastore)) acts as the **Single Source of Truth (SSOT)**.
- Read operations from the UI Layer **must** consume data exclusively from local storage via `Flow` (see [Data Layer Guide](https://developer.android.com/jetpack/guide/data-layer)).
- Remote Network API requests only fetch data to update local persistent storage; they never stream data directly to the UI.

### C. 3-Layer Architecture (Clean Architecture)
- **UI Layer**: Jetpack Compose Composables + ViewModels (State Holders). Transforms data streams into UI State.
- **Domain Layer (Optional)**: Houses `UseCase` classes with `operator fun invoke` to encapsulate complex business logic or multi-repository aggregations (see [Domain Layer Guide](https://developer.android.com/jetpack/guide/domain-layer)).
- **Data Layer**: Repositories and Data Sources (Room DAOs, Proto DataStore, Retrofit Network APIs, WorkManager Sync).

---

## 2. Don'ts and Anti-Patterns

The AI Agent IS STRICTLY FORBIDDEN from committing the following anti-patterns when generating Android code:

1. No Bypassing Local Storage (No SSOT Bypass):
   - Never stream Network API responses directly to the UI without persisting them to Room Database or DataStore first in an offline-first feature.

2. No Exposing Mutable State:
   - Never expose `MutableStateFlow` or `MutableLiveData` as `public` properties in ViewModels. Always expose immutable `StateFlow` types.

3. No Direct Feature Implementation Dependencies:
   - Never declare Gradle dependencies between `feature:*:impl` modules. Cross-feature navigation must occur strictly through `feature:*:api` modules (see [Modularization Guide](https://developer.android.com/topic/modularization)).

4. No Passing `NavController` into Screen Composables:
   - Never pass `NavController` instances down into stateless screen composables. `NavController` should reside exclusively at the `NavHost` / `Route` level. Screen composables must only accept lambda callbacks.

5. No Hardcoding Coroutine Dispatchers:
   - Never write `Dispatchers.IO` or `Dispatchers.Main` directly inside Repository or ViewModel implementations. Inject `CoroutineDispatcher` via Hilt to ensure testability.

6. No Blocking IO Operations on the Main Thread:
   - Never execute synchronous file IO, database queries, or `Thread.sleep()` on the main looper thread.

7. No Silent Exception Swallowing:
   - Never write empty `try { ... } catch (e: Exception) {}` blocks. Every exception must be handled, logged, or mapped to a `UiState.Error` emission.

8. No Hardcoding Arbitrary Static Layout Dimensions:
   - Never use arbitrary fixed pixel offsets in UI composables. Always draw dimension tokens from `core:designsystem` or standard MaterialTheme scaling.

---

## 3. Out of Scope and Non-Goals

The following areas are OUT OF SCOPE for this blueprint:

1. Backend API and Server-Side Design:
   - Designing REST servers, GraphQL endpoints, or backend database schemas is outside this scope.

2. Non-Android Multiplatform Targets:
   - Kotlin Multiplatform for Desktop or iOS targets is out of scope; focus purely on native Android SDK and Jetpack Compose Android.

3. Legacy Android Views and XML Layouts:
   - XML layouts, ViewBinding, DataBinding, and legacy Fragments/Activities are excluded. The application is built 100% with Jetpack Compose.

4. Specific Third-Party SDK Integrations:
   - Specific third-party SDK setups (e.g., Facebook SDK, AdMob, or specific Payment Gateways) are outside this core architectural guideline.

---

## 4. Build System and Convention Plugins (`build-logic`)

To maintain build script consistency and prevent duplication across modules, use a `build-logic` module based on Custom Gradle Convention Plugins.

### A. Centralized Version Catalog (`gradle/libs.versions.toml`)

```toml
[versions]
agp = "8.5.0"
kotlin = "2.0.0"
coreKtx = "1.13.1"
composeBom = "2024.06.00"
hilt = "2.51.1"
room = "2.6.1"
retrofit = "2.11.0"
ksp = "2.0.0-1.0.21"
coroutines = "1.8.1"
turbine = "1.1.0"

[libraries]
androidx-core-ktx = { group = "androidx.core", name = "core-ktx", version.ref = "coreKtx" }
androidx-compose-bom = { group = "androidx.compose", name = "compose-bom", version.ref = "composeBom" }
androidx-compose-ui = { group = "androidx.compose.ui", name = "ui" }
androidx-compose-material3 = { group = "androidx.compose.material3", name = "material3" }
hilt-android = { group = "com.google.dagger", name = "hilt-android", version.ref = "hilt" }
hilt-compiler = { group = "com.google.dagger", name = "hilt-compiler", version.ref = "hilt" }
room-runtime = { group = "androidx.room", name = "room-runtime", version.ref = "room" }
room-compiler = { group = "androidx.room", name = "room-compiler", version.ref = "room" }
room-ktx = { group = "androidx.room", name = "room-ktx", version.ref = "room" }
retrofit-core = { group = "com.squareup.retrofit2", name = "retrofit", version.ref = "retrofit" }
kotlinx-coroutines-android = { group = "org.jetbrains.kotlinx", name = "kotlinx-coroutines-android", version.ref = "coroutines" }
turbine = { group = "app.cash.turbine", name = "turbine", version.ref = "turbine" }

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
android-library = { id = "com.android.library", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
kotlin-compose = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
hilt = { id = "com.google.dagger.hilt.android", version.ref = "hilt" }
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
```

### B. Convention Plugin Template (`build-logic/convention/src/main/kotlin/`)

Every Android library module must apply custom convention plugins like `AndroidLibraryConventionPlugin`:

```kotlin
import com.android.build.gradle.LibraryExtension
import org.gradle.api.Plugin
import org.gradle.api.Project
import org.gradle.kotlin.dsl.configure

class AndroidLibraryConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) {
        with(target) {
            with(pluginManager) {
                apply("com.android.library")
                apply("org.jetbrains.kotlin.android")
            }

            extensions.configure<LibraryExtension> {
                compileSdk = 34

                defaultConfig {
                    minSdk = 26
                    testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
                }

                compileOptions {
                    sourceCompatibility = JavaVersion.VERSION_17
                    targetCompatibility = JavaVersion.VERSION_17
                }
            }
        }
    }
}
```

---

## 5. Multi-Module Blueprint and Dependency Rules

The AI Agent must structure the codebase according to the following module tree (reference: [Modularization Guide](https://developer.android.com/topic/modularization)):

```text
root/
├── app/                              # Root application module & Navigation Host
├── build-logic/                      # Custom Gradle Convention Plugins
├── feature/                          # Feature Modules
│   ├── <feature-name>/
│   │   ├── api/                      # Public navigation contract ONLY (Route/NavKey)
│   │   └── impl/                     # Composables, ViewModel, & UI State
└── core/                             # Shared Library Modules
    ├── model/                        # Domain Models (Pure Kotlin/JVM without Android SDK)
    ├── database/                     # Room Entities, DAOs, Database
    ├── datastore/                    # Proto DataStore / Preferences
    ├── network/                      # Retrofit REST API & DTOs
    ├── data/                         # Repository Implementations & Sync Engine
    ├── domain/                       # Shared Business UseCases
    ├── designsystem/                 # Color, Typography, Icons, Atom Components
    ├── ui/                           # Composite UI Components
    └── testing/                      # Test Rules, Fake Repositories
```

### Module Import and Encapsulation Rules:
1. `feature:*:impl` modules may only depend on `feature:*:api` modules of other features when navigation is required.
2. `feature:*:impl` modules MUST NOT depend on other `feature:*:impl` modules.
3. `core:*` modules MUST NOT depend on any `:feature` or `:app` modules.

---

## 6. Data Layer Implementation Guidelines

### A. Pure Domain Model (`core:model`)
Define pure data classes without Android framework or Room annotations:

```kotlin
data class UserProfile(
    val id: String,
    val name: String,
    val email: String,
    val avatarUrl: String,
)
```

### B. Entity and DAO (`core:database`)
Use Room Entities and DAOs returning `Flow` to receive automatic emissions on database changes (reference: [Room Library](https://developer.android.com/training/data-storage/room)):

```kotlin
@Entity(tableName = "users")
data class UserEntity(
    @PrimaryKey val id: String,
    val name: String,
    val email: String,
    val avatarUrl: String,
)

fun UserEntity.asExternalModel() = UserProfile(
    id = id,
    name = name,
    email = email,
    avatarUrl = avatarUrl,
)

@Dao
interface UserDao {
    @Query("SELECT * FROM users WHERE id = :userId")
    fun getUserStream(userId: String): Flow<UserEntity?>

    @Query("SELECT * FROM users")
    fun getAllUsersStream(): Flow<List<UserEntity>>

    @Upsert
    suspend fun upsertUsers(users: List<UserEntity>)
}
```

### C. Network Data Source (`core:network`)
Use Retrofit and Kotlinx Serialization for network communication:

```kotlin
@Serializable
data class NetworkUser(
    val id: String,
    val fullName: String,
    val emailAddress: String,
    val avatar: String,
)

fun NetworkUser.asEntity() = UserEntity(
    id = id,
    name = fullName,
    email = emailAddress,
    avatarUrl = avatar,
)

interface RetrofitNetworkApi {
    @GET("api/v1/users")
    suspend fun getUsers(): List<NetworkUser>
}
```

### D. Offline-First Repository (`core:data`)
Implement the repository pattern by mapping local entities to external domain models:

```kotlin
interface UserRepository {
    fun getUser(userId: String): Flow<UserProfile?>
    fun getUsers(): Flow<List<UserProfile>>
    suspend fun syncWith(): Boolean
}

internal class OfflineFirstUserRepository @Inject constructor(
    private val userDao: UserDao,
    private val networkApi: RetrofitNetworkApi,
) : UserRepository {

    override fun getUser(userId: String): Flow<UserProfile?> =
        userDao.getUserStream(userId).map { it?.asExternalModel() }

    override fun getUsers(): Flow<List<UserProfile>> =
        userDao.getAllUsersStream().map { list -> list.map { it.asExternalModel() } }

    override suspend fun syncWith(): Boolean {
        return try {
            val networkUsers = networkApi.getUsers()
            userDao.upsertUsers(networkUsers.map { it.asEntity() })
            true
        } catch (e: Exception) {
            false
        }
    }
}
```

### E. Background Sync Engine with WorkManager (`core:data`)
Use `CoroutineWorker` for background data synchronization execution (reference: [WorkManager Guide](https://developer.android.com/topic/libraries/architecture/workmanager)):

```kotlin
@HiltWorker
class SyncWorker @AssistedInject constructor(
    @Assisted appContext: Context,
    @Assisted workerParams: WorkerParameters,
    private val userRepository: UserRepository,
) : CoroutineWorker(appContext, workerParams) {

    override suspend fun doWork(): Result {
        val success = userRepository.syncWith()
        return if (success) Result.success() else Result.retry()
    }
}
```

---

## 7. Domain Layer Implementation Guidelines (Optional)

Use `UseCase` classes when combining data from multiple repositories or executing complex business logic (reference: [Domain Layer Guide](https://developer.android.com/jetpack/guide/domain-layer)):

```kotlin
class GetFilteredUsersUseCase @Inject constructor(
    private val userRepository: UserRepository,
    private val userPreferencesRepository: UserPreferencesRepository,
) {
    operator fun invoke(query: String): Flow<List<UserProfile>> {
        return combine(
            userRepository.getUsers(),
            userPreferencesRepository.userData,
        ) { users, prefs ->
            users
                .filter { it.name.contains(query, ignoreCase = true) }
                .filter { if (prefs.showOnlyVerified) it.isVerified else true }
        }
    }
}
```

---

## 8. UI Layer and State Management Guidelines

### A. Sealed Hierarchy UI State
Model screen state explicitly using sealed interfaces (reference: [UI Layer Guide](https://developer.android.com/jetpack/guide/ui-layer)):

```kotlin
sealed interface DashboardUiState {
    data object Loading : DashboardUiState
    data class Success(val users: List<UserProfile>) : DashboardUiState
    data class Error(val throwable: Throwable? = null) : DashboardUiState
}
```

### B. ViewModel StateFlow Transformation
Convert repository/use case data streams into `StateFlow` using `SharingStarted.WhileSubscribed(5_000)`:

```kotlin
@HiltViewModel
class DashboardViewModel @Inject constructor(
    getFilteredUsersUseCase: GetFilteredUsersUseCase,
    private val userRepository: UserRepository,
) : ViewModel() {

    private val searchQuery = MutableStateFlow("")

    val uiState: StateFlow<DashboardUiState> = searchQuery
        .flatMapLatest { query -> getFilteredUsersUseCase(query) }
        .map<List<UserProfile>, DashboardUiState> { users -> DashboardUiState.Success(users) }
        .onStart { emit(DashboardUiState.Loading) }
        .catch { emit(DashboardUiState.Error(it)) }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5_000),
            initialValue = DashboardUiState.Loading,
        )

    fun onSearchQueryChanged(newQuery: String) {
        searchQuery.value = newQuery
    }

    fun refreshData() {
        viewModelScope.launch {
            userRepository.syncWith()
        }
    }
}
```

### C. Separation of Stateful Route and Stateless Screen
Separate UI composables into two components:

1. **Stateful Route**: Obtains the ViewModel, collects state using `collectAsStateWithLifecycle()`, and passes event callbacks down.
2. **Stateless Screen**: Accepts pure `UiState` data and triggers lambda callbacks on user interactions.

```kotlin
@Composable
fun DashboardRoute(
    onUserClick: (String) -> Unit,
    viewModel: DashboardViewModel = hiltViewModel(),
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    DashboardScreen(
        uiState = uiState,
        onUserClick = onUserClick,
        onRefresh = viewModel::refreshData,
    )
}

@Composable
internal fun DashboardScreen(
    uiState: DashboardUiState,
    onUserClick: (String) -> Unit,
    onRefresh: () -> Unit,
) {
    Scaffold(
        topBar = { TopAppBar(title = { Text("Dashboard") }) }
    ) { padding ->
        Box(modifier = Modifier.padding(padding)) {
            when (uiState) {
                is DashboardUiState.Loading -> CircularProgressIndicator()
                is DashboardUiState.Error -> Text("An error occurred")
                is DashboardUiState.Success -> {
                    LazyColumn {
                        items(uiState.users, key = { it.id }) { user ->
                            UserRow(user = user, onClick = { onUserClick(user.id) })
                        }
                    }
                }
            }
        }
    }
}
```

---

## 9. Type-Safe Navigation Guidelines

### A. Navigation Contract (`feature:dashboard:api`)
Define serializable route objects in the `api` module (reference: [Navigation in Compose](https://developer.android.com/guide/navigation)):

```kotlin
@Serializable
data object DashboardRouteKey

fun NavController.navigateToDashboard() {
    navigate(DashboardRouteKey)
}
```

### B. Navigation Host Setup (`app`)
Configure the `NavHost` in the `app` module:

```kotlin
@Composable
fun AppNavHost(navController: NavHostController) {
    NavHost(
        navController = navController,
        startDestination = DashboardRouteKey,
    ) {
        composable<DashboardRouteKey> {
            DashboardRoute(
                onUserClick = { userId -> navController.navigateToDetail(userId) }
            )
        }
    }
}
```

---

## 10. Testing and Quality Assurance Guidelines

### A. Main Dispatcher Rule (`core:testing`)
Use a custom test rule to control the Coroutine Main Dispatcher during unit tests:

```kotlin
class MainDispatcherRule(
    val testDispatcher: TestDispatcher = StandardTestDispatcher(),
) : TestWatcher() {
    override fun starting(description: Description) {
        Dispatchers.setMain(testDispatcher)
    }

    override fun finished(description: Description) {
        Dispatchers.resetMain()
    }
}
```

### B. ViewModel Unit Testing with Turbine
Use CashApp Turbine to test `Flow` emissions:

```kotlin
class DashboardViewModelTest {

    @get:Rule
    val mainDispatcherRule = MainDispatcherRule()

    private val userRepository = FakeUserRepository()
    private lateinit var viewModel: DashboardViewModel

    @Before
    fun setup() {
        viewModel = DashboardViewModel(
            getFilteredUsersUseCase = GetFilteredUsersUseCase(userRepository, FakeUserPreferencesRepository()),
            userRepository = userRepository,
        )
    }

    @Test
    fun stateIsInitiallyLoading_thenSuccess() = runTest {
        viewModel.uiState.test {
            assertEquals(DashboardUiState.Loading, awaitItem())
            
            val successState = awaitItem() as DashboardUiState.Success
            assertEquals(2, successState.users.size)
        }
    }
}
```

---

## 11. AI Agent Verification Checklist

When creating or modifying Android application code, the AI Agent must verify:

- Centralized build configuration is managed via `build-logic`.
- Every feature module is clearly separated into `api` and `impl` submodules.
- No violations of Section 2 (Don'ts and Anti-Patterns).
- Room DB and DataStore function as the Single Source of Truth; network data is never piped directly to UI.
- UI State is modeled using sealed interfaces and consumed in Compose via `collectAsStateWithLifecycle()`.
- ViewModel uses `.stateIn()` with `SharingStarted.WhileSubscribed(5_000)`.
- Unit tests utilize Turbine for `Flow` assertion and Fake Repositories from `core:testing`.
- Code complies with Spotless formatting (verifiable via `./gradlew spotlessApply`).
