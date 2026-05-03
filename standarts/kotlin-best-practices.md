# Kotlin Best Practices

## Core Principles

1. **Immutability First**: Prefer `val` over `var`
2. **Null Safety**: Leverage Kotlin's type system
3. **Conciseness**: Use Kotlin idioms, avoid Java verbosity
4. **Functional Style**: Prefer expressions over statements
5. **Coroutines**: Use structured concurrency

---

## Variables and Properties

### val vs var

```kotlin
// ✅ Prefer val (immutable)
val name: String = "John"
val age: Int = 25

// ❌ Avoid var unless mutation needed
var counter: Int = 0 // Only when necessary
```

### Late Initialization

```kotlin
// ✅ Use lateinit for non-nullable properties initialized later
class MyActivity : AppCompatActivity() {
    private lateinit var binding: ActivityMainBinding
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
    }
}

// ✅ Use lazy for expensive initialization
val database: Database by lazy {
    Room.databaseBuilder(context, Database::class.java, "app-db").build()
}
```

### Property Delegates

```kotlin
// ✅ Use delegates for common patterns
class User {
    var name: String by Delegates.observable("") { _, old, new ->
        println("Name changed from $old to $new")
    }
}

// ✅ Use notNull delegate when lateinit doesn't work
var nonNullableInt: Int by Delegates.notNull()
```

---

## Null Safety

### Nullable Types

```kotlin
// ✅ Explicit nullable types
val name: String? = getName()

// ✅ Safe call operator
val length = name?.length

// ✅ Elvis operator for defaults
val length = name?.length ?: 0

// ✅ Safe cast
val view: TextView? = findViewById(R.id.text) as? TextView

// ❌ Avoid force unwrap (unless absolutely certain)
val length = name!!.length // Only when you're 100% sure
```

### Smart Casts

```kotlin
// ✅ Smart cast after null check
fun processString(value: String?) {
    if (value != null) {
        println(value.length) // value is smart cast to String
    }
}

// ✅ Smart cast with require/check
fun process(value: String?) {
    requireNotNull(value) { "Value cannot be null" }
    println(value.length) // Smart cast to String
}
```

### let, also, apply, run

```kotlin
// ✅ Use let for nullable values
name?.let { safeName ->
    println("Name: $safeName")
}

// ✅ Use also for side effects
val user = User().also {
    println("Created user: ${it.id}")
}

// ✅ Use apply for object configuration
val intent = Intent().apply {
    action = Intent.ACTION_VIEW
    data = Uri.parse("https://example.com")
}

// ✅ Use run for nullable with block
val result = database?.run {
    query("SELECT * FROM users")
}
```

---

## Functions

### Function Declarations

```kotlin
// ✅ Single-expression functions
fun double(x: Int): Int = x * 2

// ✅ Default parameters
fun greet(name: String, greeting: String = "Hello") {
    println("$greeting, $name!")
}

// ✅ Named arguments for clarity
sendEmail(
    to = "user@example.com",
    subject = "Hello",
    body = "Message content"
)
```

### Extension Functions

```kotlin
// ✅ Add functionality to existing types
fun String.isValidEmail(): Boolean {
    return android.util.Patterns.EMAIL_ADDRESS.matcher(this).matches()
}

// Usage
val email = "user@example.com"
if (email.isValidEmail()) { }

// ✅ Extension on nullable receiver
fun String?.orDefault(default: String = ""): String {
    return this ?: default
}
```

### Higher-Order Functions

```kotlin
// ✅ Functions that take functions
fun <T> List<T>.customFilter(predicate: (T) -> Boolean): List<T> {
    return this.filter(predicate)
}

// Usage
val numbers = listOf(1, 2, 3, 4, 5)
val evens = numbers.customFilter { it % 2 == 0 }
```

---

## Collections

### Collection Creation

```kotlin
// ✅ Use collection builders
val list = listOf(1, 2, 3)
val mutableList = mutableListOf(1, 2, 3)
val set = setOf(1, 2, 3)
val map = mapOf("key1" to "value1", "key2" to "value2")

// ✅ Use buildList for complex initialization
val numbers = buildList {
    add(1)
    addAll(listOf(2, 3))
    if (condition) add(4)
}
```

### Collection Operations

```kotlin
// ✅ Use functional operations
val numbers = listOf(1, 2, 3, 4, 5)

val doubled = numbers.map { it * 2 }
val evens = numbers.filter { it % 2 == 0 }
val sum = numbers.reduce { acc, num -> acc + num }

// ✅ Chain operations
val result = numbers
    .filter { it > 2 }
    .map { it * 2 }
    .sum()

// ✅ Use sequences for large collections
val result = numbers.asSequence()
    .filter { it > 2 }
    .map { it * 2 }
    .toList()
```

---

## Data Classes

```kotlin
// ✅ Use data classes for data holders
data class User(
    val id: String,
    val name: String,
    val email: String
)

// Benefits: equals, hashCode, toString, copy automatically generated

// ✅ Use copy for immutable updates
val user = User("1", "John", "john@example.com")
val updatedUser = user.copy(name = "Jane")

// ✅ Destructuring
val (id, name, email) = user
```

---

## Sealed Classes

```kotlin
// ✅ Use sealed classes for restricted hierarchies
sealed class Result<out T> {
    data class Success<T>(val data: T) : Result<T>()
    data class Error(val message: String) : Result<Nothing>()
    object Loading : Result<Nothing>()
}

// ✅ Exhaustive when expressions
fun handleResult(result: Result<User>) {
    when (result) {
        is Result.Success -> println("User: ${result.data}")
        is Result.Error -> println("Error: ${result.message}")
        Result.Loading -> println("Loading...")
    }
}

// ✅ Use for UI state
sealed class UiState {
    object Idle : UiState()
    object Loading : UiState()
    data class Success(val data: List<Item>) : UiState()
    data class Error(val message: String) : UiState()
}
```

---

## Coroutines

### Basic Usage

```kotlin
// ✅ Use viewModelScope in ViewModels
class MyViewModel : ViewModel() {
    fun fetchData() {
        viewModelScope.launch {
            val data = repository.getData()
            _uiState.value = UiState.Success(data)
        }
    }
}

// ✅ Use lifecycleScope in Activities/Fragments
class MyActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        lifecycleScope.launch {
            repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.uiState.collect { state ->
                    updateUi(state)
                }
            }
        }
    }
}
```

### Dispatchers

```kotlin
// ✅ Use appropriate dispatchers
viewModelScope.launch {
    // Main dispatcher by default
    showLoading()
    
    val result = withContext(Dispatchers.IO) {
        // IO dispatcher for network/database
        repository.fetchData()
    }
    
    // Back to Main dispatcher
    updateUi(result)
}

// Dispatchers guide:
// - Dispatchers.Main: UI updates
// - Dispatchers.IO: Network, database, file operations
// - Dispatchers.Default: CPU-intensive work
```

### Structured Concurrency

```kotlin
// ✅ Use coroutineScope for parallel operations
suspend fun fetchUserData(userId: String): UserData {
    return coroutineScope {
        val user = async { userRepository.getUser(userId) }
        val posts = async { postRepository.getUserPosts(userId) }
        val friends = async { friendRepository.getUserFriends(userId) }
        
        UserData(
            user = user.await(),
            posts = posts.await(),
            friends = friends.await()
        )
    }
}

// ✅ Use supervisorScope to prevent cancellation propagation
suspend fun fetchData() {
    supervisorScope {
        launch {
            // This failure won't cancel sibling coroutines
            fetchCriticalData()
        }
        launch {
            fetchNonCriticalData()
        }
    }
}
```

### Error Handling

```kotlin
// ✅ Try-catch in coroutines
viewModelScope.launch {
    try {
        val data = repository.getData()
        _uiState.value = UiState.Success(data)
    } catch (e: Exception) {
        _uiState.value = UiState.Error(e.message ?: "Unknown error")
    }
}

// ✅ Use Result for operations that can fail
suspend fun fetchData(): Result<Data> {
    return try {
        val data = api.getData()
        Result.success(data)
    } catch (e: Exception) {
        Result.failure(e)
    }
}
```

---

## Flows

### Creating Flows

```kotlin
// ✅ Use flow builder
fun getUsers(): Flow<List<User>> = flow {
    emit(repository.getUsers())
}

// ✅ Convert suspend function to flow
fun getUser(id: String): Flow<User> = flow {
    emit(repository.getUser(id))
}

// ✅ Use flowOf for static values
val staticFlow = flowOf(1, 2, 3)

// ✅ Convert callback to flow
fun listenToUpdates(): Flow<Update> = callbackFlow {
    val listener = object : UpdateListener {
        override fun onUpdate(update: Update) {
            trySend(update)
        }
    }
    
    registerListener(listener)
    
    awaitClose { unregisterListener(listener) }
}
```

### Flow Operators

```kotlin
// ✅ Common flow operators
val flow = getUsers()
    .map { users -> users.filter { it.isActive } }
    .filter { it.isNotEmpty() }
    .catch { e -> emit(emptyList()) }
    .onEach { println("Emitting: $it") }

// ✅ Transform complex operations
val result = sourceFlow
    .flatMapConcat { value ->
        getDetailsFlow(value)
    }
    .distinctUntilChanged()
    .debounce(300)
```

### StateFlow and SharedFlow

```kotlin
// ✅ Use StateFlow for state
class MyViewModel : ViewModel() {
    private val _uiState = MutableStateFlow<UiState>(UiState.Idle)
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()
    
    fun updateState(newState: UiState) {
        _uiState.value = newState
    }
}

// ✅ Use SharedFlow for events
class MyViewModel : ViewModel() {
    private val _events = MutableSharedFlow<Event>()
    val events: SharedFlow<Event> = _events.asSharedFlow()
    
    fun sendEvent(event: Event) {
        viewModelScope.launch {
            _events.emit(event)
        }
    }
}
```

### Collecting Flows

```kotlin
// ✅ Collect in lifecycle-aware manner
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.uiState.collect { state ->
            updateUi(state)
        }
    }
}

// ✅ Use collectLatest for search/filter scenarios
searchQuery.collectLatest { query ->
    delay(300) // Debounce
    performSearch(query)
}

// ✅ Combine multiple flows
combine(
    userFlow,
    postsFlow,
    friendsFlow
) { user, posts, friends ->
    UserProfile(user, posts, friends)
}.collect { profile ->
    updateUi(profile)
}
```

---

## Code Style

### Naming Conventions

```kotlin
// ✅ Classes: PascalCase
class UserRepository

// ✅ Functions and variables: camelCase
fun getUserName(): String
val userName: String

// ✅ Constants: UPPER_SNAKE_CASE
const val MAX_RETRY_COUNT = 3

// ✅ Private properties: start with underscore for backing properties
private val _uiState = MutableStateFlow<UiState>(UiState.Idle)
val uiState: StateFlow<UiState> = _uiState.asStateFlow()
```

### File Organization

```kotlin
// ✅ Order: Constants, companion, properties, init, functions
class MyClass {
    companion object {
        const val TAG = "MyClass"
    }
    
    private val repository: Repository
    
    init {
        repository = RepositoryImpl()
    }
    
    fun publicFunction() { }
    
    private fun privateFunction() { }
}
```

### When Expressions

```kotlin
// ✅ Prefer when over if-else chains
val result = when (value) {
    0 -> "Zero"
    1 -> "One"
    in 2..10 -> "Between 2 and 10"
    else -> "Other"
}

// ✅ Use when with sealed classes
fun handleState(state: UiState) = when (state) {
    is UiState.Loading -> showLoading()
    is UiState.Success -> showData(state.data)
    is UiState.Error -> showError(state.message)
}
```

---

## Common Patterns

### Repository Pattern

```kotlin
// ✅ Repository interface
interface UserRepository {
    suspend fun getUser(id: String): Result<User>
    fun observeUser(id: String): Flow<User>
}

// ✅ Implementation
class UserRepositoryImpl(
    private val api: ApiService,
    private val dao: UserDao
) : UserRepository {
    
    override suspend fun getUser(id: String): Result<User> {
        return try {
            val user = api.getUser(id)
            dao.insertUser(user.toEntity())
            Result.success(user)
        } catch (e: Exception) {
            val cachedUser = dao.getUser(id)?.toDomainModel()
            if (cachedUser != null) {
                Result.success(cachedUser)
            } else {
                Result.failure(e)
            }
        }
    }
    
    override fun observeUser(id: String): Flow<User> {
        return dao.observeUser(id).map { it.toDomainModel() }
    }
}
```

### UseCase Pattern

```kotlin
// ✅ UseCase for complex operations
class GetUserProfileUseCase(
    private val userRepository: UserRepository,
    private val postsRepository: PostsRepository
) {
    suspend operator fun invoke(userId: String): Result<UserProfile> {
        return try {
            coroutineScope {
                val user = async { userRepository.getUser(userId) }
                val posts = async { postsRepository.getUserPosts(userId) }
                
                Result.success(
                    UserProfile(
                        user = user.await().getOrThrow(),
                        posts = posts.await().getOrThrow()
                    )
                )
            }
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}
```

---

## Testing

### Unit Test Patterns

```kotlin
// ✅ Use descriptive test names
@Test
fun `login with valid credentials returns success`() {
    // Given
    val credentials = Credentials("user", "pass")
    
    // When
    val result = loginUseCase(credentials)
    
    // Then
    assertTrue(result.isSuccess)
}

// ✅ Test coroutines with runTest
@Test
fun `fetchData emits loading then success`() = runTest {
    // Given
    val viewModel = MyViewModel(fakeRepository)
    
    // When
    viewModel.fetchData()
    
    // Then
    assertEquals(UiState.Loading, viewModel.uiState.value)
    advanceUntilIdle()
    assertTrue(viewModel.uiState.value is UiState.Success)
}

// ✅ Test flows
@Test
fun `userFlow emits user data`() = runTest {
    val flow = repository.observeUser("123")
    
    flow.test {
        val user = awaitItem()
        assertEquals("123", user.id)
        cancelAndIgnoreRemainingEvents()
    }
}
```

---

## Anti-Patterns to Avoid

### ❌ Don't

```kotlin
// ❌ Avoid mutable collections as return types
fun getUsers(): MutableList<User> // Bad

// ❌ Don't use GlobalScope
GlobalScope.launch { } // Bad - no lifecycle management

// ❌ Don't block in suspend functions
suspend fun getData(): Data {
    return runBlocking { // Bad!
        api.getData()
    }
}

// ❌ Don't ignore exceptions
viewModelScope.launch {
    api.getData() // Bad - exception not handled
}

// ❌ Don't use !! unless absolutely necessary
val length = name!!.length // Bad - crashes on null
```

### ✅ Do Instead

```kotlin
// ✅ Return immutable collections
fun getUsers(): List<User>

// ✅ Use structured concurrency
viewModelScope.launch { }

// ✅ Suspend functions don't need runBlocking
suspend fun getData(): Data {
    return api.getData()
}

// ✅ Handle exceptions
viewModelScope.launch {
    try {
        api.getData()
    } catch (e: Exception) {
        handleError(e)
    }
}

// ✅ Use safe call or elvis
val length = name?.length ?: 0
```

---

## Summary

**Key Takeaways:**
1. Prefer `val` over `var`
2. Embrace null safety with `?`, `?.`, `?:`
3. Use coroutines with proper dispatchers
4. Use Flow for reactive streams
5. Leverage Kotlin idioms (let, apply, also, run, with)
6. Write expressive, concise code
7. Handle errors gracefully
8. Test with coroutines and flows support

---

**Version:** 1.0  
**Last Updated:** 2026-02-15