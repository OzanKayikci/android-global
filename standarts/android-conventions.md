# Android Development Conventions

## Project Structure

### Standard Module Structure
```
app/
├── src/
│   ├── main/
│   │   ├── java/com/yourcompany/yourapp/
│   │   │   ├── data/           # Data layer
│   │   │   │   ├── local/      # Room, SharedPrefs, DataStore
│   │   │   │   ├── remote/     # Retrofit, API services
│   │   │   │   ├── model/      # Data models (entities, DTOs)
│   │   │   │   └── repository/ # Repository implementations
│   │   │   ├── domain/         # Domain layer (optional for simple apps)
│   │   │   │   ├── model/      # Domain models
│   │   │   │   ├── repository/ # Repository interfaces
│   │   │   │   └── usecase/    # Use cases / Interactors
│   │   │   ├── ui/             # Presentation layer
│   │   │   │   ├── screen/     # Compose screens
│   │   │   │   ├── component/  # Reusable components
│   │   │   │   ├── navigation/ # Navigation logic
│   │   │   │   ├── viewmodel/  # ViewModels
│   │   │   │   └── theme/      # Theme, colors, typography
│   │   │   ├── di/             # Dependency injection (Hilt modules)
│   │   │   └── util/           # Utility classes, extensions
│   │   ├── res/
│   │   └── AndroidManifest.xml
│   └── test/                   # Unit tests
└── build.gradle.kts
```

### Feature-Based Structure (for larger apps)
```
app/
├── feature/
│   ├── auth/              # Authentication feature
│   │   ├── data/
│   │   ├── domain/
│   │   └── ui/
│   ├── profile/           # Profile feature
│   │   ├── data/
│   │   ├── domain/
│   │   └── ui/
│   └── home/              # Home feature
│       ├── data/
│       ├── domain/
│       └── ui/
├── core/                  # Shared code
│   ├── network/
│   ├── database/
│   └── common/
```

## Naming Conventions

### Classes

#### Activities
```kotlin
// Pattern: [Feature]Activity
LoginActivity
MainActivity
ProfileActivity
SettingsActivity
```

#### Fragments (if using)
```kotlin
// Pattern: [Feature]Fragment
HomeFragment
ProfileFragment
SettingsFragment
```

#### Compose Screens
```kotlin
// Pattern: [Feature]Screen
@Composable
fun LoginScreen() { }

@Composable
fun ProfileScreen() { }

@Composable
fun HomeScreen() { }
```

#### ViewModels
```kotlin
// Pattern: [Feature]ViewModel
class LoginViewModel : ViewModel()
class ProfileViewModel : ViewModel()
class HomeViewModel : ViewModel()
```

#### Repositories
```kotlin
// Pattern: [Entity]Repository
interface UserRepository
class UserRepositoryImpl : UserRepository

interface ProductRepository
class ProductRepositoryImpl : ProductRepository
```

#### Use Cases
```kotlin
// Pattern: [Action][Entity]UseCase or [Verb][Entity]UseCase
class GetUserUseCase
class SaveUserUseCase
class DeleteUserUseCase
class LoginUserUseCase
class UpdateProfileUseCase
```

#### Data Models
```kotlin
// Entity (database)
@Entity(tableName = "users")
data class UserEntity

// DTO (network)
data class UserDto

// Domain model
data class User

// UI state
data class UserUiState
```

### Files

#### Kotlin Files
```
// Pattern: PascalCase matching class name
LoginScreen.kt
UserRepository.kt
MainActivity.kt
```

#### Resource Files
```
// Layouts (if using XML)
activity_main.xml
fragment_profile.xml
item_user.xml

// Drawables
ic_logo.xml
bg_button.xml
img_placeholder.png

// Values
strings.xml
colors.xml
themes.xml
dimens.xml
```

### Packages
```
// Pattern: lowercase, feature-based
com.company.app.data.local
com.company.app.data.remote
com.company.app.domain.usecase
com.company.app.ui.login
com.company.app.ui.profile
```

## Architecture Pattern

### MVVM (Minimum)
```
View (Compose)
    ↓
ViewModel (State + Logic)
    ↓
Repository (Data abstraction)
    ↓
Data Sources (API, Database, etc.)
```

### Clean Architecture (Recommended for complex apps)
```
UI Layer (Compose + ViewModel)
    ↓
Domain Layer (Use Cases + Domain Models)
    ↓
Data Layer (Repository + Data Sources)
```

## Dependency Injection

### Using Hilt

#### Application Class
```kotlin
@HiltAndroidApp
class MyApplication : Application()
```

#### Module Example
```kotlin
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
    
    @Provides
    @Singleton
    fun provideRetrofit(): Retrofit {
        return Retrofit.Builder()
            .baseUrl(BASE_URL)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
    }
    
    @Provides
    @Singleton
    fun provideApiService(retrofit: Retrofit): ApiService {
        return retrofit.create(ApiService::class.java)
    }
}
```

#### ViewModel Injection
```kotlin
@HiltViewModel
class LoginViewModel @Inject constructor(
    private val loginUseCase: LoginUseCase
) : ViewModel()
```

#### Activity/Fragment
```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity()
```

## State Management

### ViewModel State Pattern
```kotlin
data class LoginUiState(
    val isLoading: Boolean = false,
    val error: String? = null,
    val isLoggedIn: Boolean = false
)

class LoginViewModel @Inject constructor(
    private val loginUseCase: LoginUseCase
) : ViewModel() {
    
    private val _uiState = MutableStateFlow(LoginUiState())
    val uiState: StateFlow<LoginUiState> = _uiState.asStateFlow()
    
    fun login(email: String, password: String) {
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true, error = null) }
            
            loginUseCase(email, password)
                .onSuccess { user ->
                    _uiState.update { 
                        it.copy(isLoading = false, isLoggedIn = true) 
                    }
                }
                .onFailure { exception ->
                    _uiState.update { 
                        it.copy(isLoading = false, error = exception.message) 
                    }
                }
        }
    }
}
```

### Sealed Classes for Complex State
```kotlin
sealed class UiState<out T> {
    object Idle : UiState<Nothing>()
    object Loading : UiState<Nothing>()
    data class Success<T>(val data: T) : UiState<T>()
    data class Error(val message: String) : UiState<Nothing>()
}
```

## Data Layer Patterns

### Repository Pattern
```kotlin
// Interface in domain layer
interface UserRepository {
    suspend fun getUser(id: String): Result<User>
    suspend fun saveUser(user: User): Result<Unit>
    fun observeUser(id: String): Flow<User>
}

// Implementation in data layer
class UserRepositoryImpl @Inject constructor(
    private val apiService: ApiService,
    private val userDao: UserDao
) : UserRepository {
    
    override suspend fun getUser(id: String): Result<User> {
        return try {
            // Try network first
            val userDto = apiService.getUser(id)
            val user = userDto.toDomainModel()
            
            // Cache in database
            userDao.insertUser(user.toEntity())
            
            Result.success(user)
        } catch (e: Exception) {
            // Fallback to cache
            val userEntity = userDao.getUser(id)
            if (userEntity != null) {
                Result.success(userEntity.toDomainModel())
            } else {
                Result.failure(e)
            }
        }
    }
    
    override fun observeUser(id: String): Flow<User> {
        return userDao.observeUser(id)
            .map { it.toDomainModel() }
    }
}
```

### Use Case Pattern (optional, for complex logic)
```kotlin
class GetUserProfileUseCase @Inject constructor(
    private val userRepository: UserRepository,
    private val analyticsRepository: AnalyticsRepository
) {
    suspend operator fun invoke(userId: String): Result<UserProfile> {
        return try {
            val user = userRepository.getUser(userId).getOrThrow()
            val analytics = analyticsRepository.getUserAnalytics(userId).getOrThrow()
            
            Result.success(UserProfile(user, analytics))
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}
```

## Common Patterns

### Mapping Between Layers
```kotlin
// Data layer (DTO from API)
data class UserDto(
    val id: String,
    val name: String,
    val email: String
)

// Data layer (Entity for Room)
@Entity(tableName = "users")
data class UserEntity(
    @PrimaryKey val id: String,
    val name: String,
    val email: String
)

// Domain layer
data class User(
    val id: String,
    val name: String,
    val email: String
)

// UI layer
data class UserUiModel(
    val name: String,
    val email: String,
    val initials: String  // Computed for UI
)

// Mapping functions
fun UserDto.toEntity() = UserEntity(id, name, email)
fun UserEntity.toDomainModel() = User(id, name, email)
fun User.toUiModel() = UserUiModel(
    name = name,
    email = email,
    initials = name.split(" ").map { it.first() }.joinToString("")
)
```

### Error Handling
```kotlin
// Use Result for operations that can fail
suspend fun fetchData(): Result<Data> {
    return try {
        val data = apiService.getData()
        Result.success(data)
    } catch (e: Exception) {
        Result.failure(e)
    }
}

// In ViewModel
viewModelScope.launch {
    fetchData()
        .onSuccess { data ->
            _uiState.update { it.copy(data = data, isLoading = false) }
        }
        .onFailure { error ->
            _uiState.update { it.copy(error = error.message, isLoading = false) }
        }
}
```

## Testing Structure

### Test File Naming
```kotlin
// Unit test
class LoginViewModelTest

// Instrumented test
class LoginScreenTest

// Test class for specific function
class UserRepositoryImplTest
```

### Test Organization
```kotlin
class LoginViewModelTest {
    
    private lateinit var viewModel: LoginViewModel
    private lateinit var mockLoginUseCase: LoginUseCase
    
    @Before
    fun setup() {
        mockLoginUseCase = mockk()
        viewModel = LoginViewModel(mockLoginUseCase)
    }
    
    @Test
    fun `login with valid credentials updates state to success`() = runTest {
        // Given
        val email = "test@example.com"
        val password = "password123"
        coEvery { mockLoginUseCase(email, password) } returns Result.success(mockUser)
        
        // When
        viewModel.login(email, password)
        
        // Then
        assertEquals(true, viewModel.uiState.value.isLoggedIn)
        assertEquals(false, viewModel.uiState.value.isLoading)
        assertNull(viewModel.uiState.value.error)
    }
}
```

## Resource Management

### Strings
```xml
<!-- Always use string resources, never hardcode -->
<string name="app_name">My App</string>
<string name="login_button">Log In</string>
<string name="error_network">Network error occurred</string>
<string name="error_invalid_email">Please enter a valid email</string>

<!-- Use placeholders for dynamic content -->
<string name="welcome_message">Welcome, %s!</string>
<string name="item_count">You have %d items</string>
```

### Dimensions
```xml
<!-- Common spacing -->
<dimen name="spacing_xs">4dp</dimen>
<dimen name="spacing_sm">8dp</dimen>
<dimen name="spacing_md">16dp</dimen>
<dimen name="spacing_lg">24dp</dimen>
<dimen name="spacing_xl">32dp</dimen>

<!-- Text sizes -->
<dimen name="text_size_body">16sp</dimen>
<dimen name="text_size_title">20sp</dimen>
<dimen name="text_size_heading">24sp</dimen>
```

## Gradle Conventions

### Version Catalog (recommended)
```kotlin
// gradle/libs.versions.toml
[versions]
kotlin = "1.9.20"
compose = "1.5.4"
hilt = "2.48"

[libraries]
androidx-core = { module = "androidx.core:core-ktx", version = "1.12.0" }
compose-ui = { module = "androidx.compose.ui:ui", version.ref = "compose" }
hilt-android = { module = "com.google.dagger:hilt-android", version.ref = "hilt" }

[plugins]
android-application = { id = "com.android.application", version = "8.1.4" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
```

### Build Configuration
```kotlin
android {
    namespace = "com.company.app"
    compileSdk = 34
    
    defaultConfig {
        applicationId = "com.company.app"
        minSdk = 24
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"
    }
    
    buildTypes {
        release {
            isMinifyEnabled = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
    
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    
    kotlinOptions {
        jvmTarget = "17"
    }
    
    buildFeatures {
        compose = true
    }
    
    composeOptions {
        kotlinCompilerExtensionVersion = "1.5.4"
    }
}
```

## Summary

### Key Principles

1. **Separation of Concerns:** Data, Domain, UI layers clearly separated
2. **Single Responsibility:** Each class has one clear purpose
3. **Dependency Inversion:** Depend on abstractions (interfaces), not implementations
4. **Consistent Naming:** Follow naming patterns for predictability
5. **Resource Management:** Externalize strings, dimensions, colors
6. **Testing:** Write testable code, use dependency injection

### Quick Reference

- Activities: `[Feature]Activity`
- Screens: `[Feature]Screen`
- ViewModels: `[Feature]ViewModel`
- Repositories: `[Entity]Repository` / `[Entity]RepositoryImpl`
- Use Cases: `[Verb][Entity]UseCase`
- State: Use sealed classes or data classes with StateFlow
- DI: Hilt with `@HiltViewModel`, `@Inject`, `@Module`

---

**Version:** 1.0  
**Last Updated:** 2026-02-15