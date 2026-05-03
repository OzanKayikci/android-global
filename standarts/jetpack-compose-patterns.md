# Jetpack Compose Patterns

## Core Principles

1. **Unidirectional Data Flow**: State flows down, events flow up
2. **State Hoisting**: Lift state to the lowest common ancestor
3. **Stateless Composables**: Make composables reusable and testable
4. **Single Source of Truth**: Don't duplicate state
5. **Side Effects**: Use appropriate effect handlers

---

## State Management

### State Hoisting

```kotlin
// ❌ Don't: State inside composable (not reusable)
@Composable
fun BadTextField() {
    var text by remember { mutableStateOf("") }
    
    TextField(
        value = text,
        onValueChange = { text = it }
    )
}

// ✅ Do: Hoist state to caller
@Composable
fun GoodTextField(
    text: String,
    onTextChange: (String) -> Unit,
    modifier: Modifier = Modifier
) {
    TextField(
        value = text,
        onValueChange = onTextChange,
        modifier = modifier
    )
}

// Usage:
@Composable
fun Screen() {
    var text by remember { mutableStateOf("") }
    
    GoodTextField(
        text = text,
        onTextChange = { text = it }
    )
}
```

### remember and rememberSaveable

```kotlin
// ✅ Use remember for composable-scoped state
@Composable
fun Counter() {
    var count by remember { mutableStateOf(0) }
    
    Button(onClick = { count++ }) {
        Text("Count: $count")
    }
}

// ✅ Use rememberSaveable to survive configuration changes
@Composable
fun LoginScreen() {
    var email by rememberSaveable { mutableStateOf("") }
    var password by rememberSaveable { mutableStateOf("") }
    
    // UI will survive rotation
}

// ✅ Use rememberSaveable with custom saver
data class User(val id: String, val name: String)

@Composable
fun UserProfile() {
    var user by rememberSaveable(stateSaver = UserSaver) {
        mutableStateOf(User("1", "John"))
    }
}

val UserSaver = Saver<User?, String>(
    save = { it?.let { "${it.id},${it.name}" } },
    restore = { 
        it.split(",").let { parts -> 
            User(parts[0], parts[1]) 
        }
    }
)
```

### derivedStateOf

```kotlin
// ✅ Use derivedStateOf for calculated state
@Composable
fun ItemsList(items: List<Item>) {
    val listState = rememberLazyListState()
    
    // Recomputes only when firstVisibleItemIndex changes
    val showButton by remember {
        derivedStateOf {
            listState.firstVisibleItemIndex > 0
        }
    }
    
    Box {
        LazyColumn(state = listState) {
            items(items) { item ->
                ItemRow(item)
            }
        }
        
        if (showButton) {
            ScrollToTopButton(onClick = {
                // Scroll to top
            })
        }
    }
}
```

---

## ViewModel Integration

### Collecting State

```kotlin
// ✅ Collect StateFlow in lifecycle-aware way
@Composable
fun UserScreen(
    viewModel: UserViewModel = hiltViewModel()
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    
    when (uiState) {
        is UiState.Loading -> LoadingIndicator()
        is UiState.Success -> UserContent(uiState.data)
        is UiState.Error -> ErrorMessage(uiState.message)
    }
}

// ViewModel
class UserViewModel : ViewModel() {
    private val _uiState = MutableStateFlow<UiState>(UiState.Loading)
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()
}
```

### Handling Events

```kotlin
// ✅ One-time events with SharedFlow
@Composable
fun UserScreen(
    viewModel: UserViewModel = hiltViewModel()
) {
    val context = LocalContext.current
    
    LaunchedEffect(Unit) {
        viewModel.events.collect { event ->
            when (event) {
                is Event.ShowToast -> {
                    Toast.makeText(context, event.message, Toast.LENGTH_SHORT).show()
                }
                is Event.Navigate -> {
                    // Navigate
                }
            }
        }
    }
}

// ViewModel
class UserViewModel : ViewModel() {
    private val _events = MutableSharedFlow<Event>()
    val events: SharedFlow<Event> = _events.asSharedFlow()
    
    fun showToast(message: String) {
        viewModelScope.launch {
            _events.emit(Event.ShowToast(message))
        }
    }
}
```

---

## Side Effects

### LaunchedEffect

```kotlin
// ✅ Use LaunchedEffect for suspend functions
@Composable
fun LoadDataScreen(userId: String) {
    LaunchedEffect(userId) {
        // Called when userId changes
        loadUserData(userId)
    }
}

// ✅ Use LaunchedEffect for flow collection
@Composable
fun UserScreen(viewModel: UserViewModel) {
    LaunchedEffect(Unit) {
        viewModel.uiState.collect { state ->
            // Handle state
        }
    }
}
```

### DisposableEffect

```kotlin
// ✅ Use DisposableEffect for cleanup
@Composable
fun LifecycleAwareComposable(lifecycleOwner: LifecycleOwner) {
    DisposableEffect(lifecycleOwner) {
        val observer = LifecycleEventObserver { _, event ->
            // Handle lifecycle event
        }
        
        lifecycleOwner.lifecycle.addObserver(observer)
        
        onDispose {
            lifecycleOwner.lifecycle.removeObserver(observer)
        }
    }
}

// ✅ Register/unregister listeners
@Composable
fun SensorMonitor() {
    val context = LocalContext.current
    
    DisposableEffect(Unit) {
        val listener = SensorListener()
        registerSensor(context, listener)
        
        onDispose {
            unregisterSensor(context, listener)
        }
    }
}
```

### SideEffect

```kotlin
// ✅ Use SideEffect for non-compose state updates
@Composable
fun rememberFirebaseAnalytics(): FirebaseAnalytics {
    val analytics = remember { FirebaseAnalytics.getInstance(context) }
    
    SideEffect {
        // This runs on every successful composition
        analytics.setCurrentScreen(...)
    }
    
    return analytics
}
```

### produceState

```kotlin
// ✅ Use produceState to convert non-compose state to State
@Composable
fun loadNetworkImage(url: String): State<Result<ImageBitmap>> {
    return produceState<Result<ImageBitmap>>(
        initialValue = Result.Loading,
        key1 = url
    ) {
        value = try {
            Result.Success(loadImage(url))
        } catch (e: Exception) {
            Result.Error(e)
        }
    }
}
```

### rememberCoroutineScope

```kotlin
// ✅ Use rememberCoroutineScope for event-triggered coroutines
@Composable
fun AnimatedScreen() {
    val scope = rememberCoroutineScope()
    val state = remember { Animatable(0f) }
    
    Button(
        onClick = {
            scope.launch {
                state.animateTo(1f)
            }
        }
    ) {
        Text("Animate")
    }
}
```

---

## Composable Design

### Modifiers

```kotlin
// ✅ Always accept Modifier parameter (last, default = Modifier)
@Composable
fun CustomCard(
    title: String,
    content: String,
    modifier: Modifier = Modifier
) {
    Card(modifier = modifier) {
        Column(modifier = Modifier.padding(16.dp)) {
            Text(title)
            Text(content)
        }
    }
}

// ✅ Apply modifier to the root composable
@Composable
fun ProfileHeader(
    name: String,
    modifier: Modifier = Modifier
) {
    Row(
        modifier = modifier // Applied to root
            .fillMaxWidth()
            .padding(16.dp)
    ) {
        // Content
    }
}

// ✅ Modifier order matters
Modifier
    .fillMaxSize()        // Size
    .padding(16.dp)       // Padding outside
    .background(Color.Red) // Background
    .padding(8.dp)        // Padding inside
    .clickable { }        // Clickable area
```

### Slots API

```kotlin
// ✅ Use slots for flexible content
@Composable
fun CustomCard(
    modifier: Modifier = Modifier,
    header: @Composable () -> Unit,
    content: @Composable () -> Unit,
    footer: @Composable (() -> Unit)? = null
) {
    Card(modifier = modifier) {
        Column {
            header()
            content()
            footer?.invoke()
        }
    }
}

// Usage:
CustomCard(
    header = { Text("Title") },
    content = { Text("Content") },
    footer = { Button(onClick = {}) { Text("Action") } }
)
```

### CompositionLocal

```kotlin
// ✅ Use CompositionLocal for implicit dependencies
val LocalSpacing = compositionLocalOf { Spacing() }

data class Spacing(
    val small: Dp = 4.dp,
    val medium: Dp = 8.dp,
    val large: Dp = 16.dp
)

@Composable
fun MyApp() {
    CompositionLocalProvider(
        LocalSpacing provides Spacing(
            small = 8.dp,
            medium = 16.dp,
            large = 32.dp
        )
    ) {
        AppContent()
    }
}

@Composable
fun AppContent() {
    val spacing = LocalSpacing.current
    
    Box(modifier = Modifier.padding(spacing.medium)) {
        // Content
    }
}
```

---

## Lists and Performance

### LazyColumn/LazyRow

```kotlin
// ✅ Use key for stable identity
@Composable
fun UserList(users: List<User>) {
    LazyColumn {
        items(
            items = users,
            key = { user -> user.id } // Stable key
        ) { user ->
            UserItem(user)
        }
    }
}

// ✅ Use contentType for different item types
LazyColumn {
    items(
        items = mixedItems,
        key = { it.id },
        contentType = { it.type } // Helps recycling
    ) { item ->
        when (item) {
            is TextItem -> TextRow(item)
            is ImageItem -> ImageRow(item)
        }
    }
}

// ✅ Use remember inside items for item-specific state
LazyColumn {
    items(items) { item ->
        var expanded by remember { mutableStateOf(false) }
        
        ExpandableItem(
            item = item,
            expanded = expanded,
            onToggle = { expanded = !expanded }
        )
    }
}
```

### Performance Optimization

```kotlin
// ✅ Use stable data classes
@Immutable
data class User(
    val id: String,
    val name: String
)

// ✅ Use @Stable for custom classes
@Stable
class UserState(
    val user: User,
    val isLoading: Boolean
)

// ✅ Avoid unstable parameters
// ❌ Bad: Lambda recreated on every recomposition
@Composable
fun BadButton(onClick: () -> Unit) {
    Button(onClick = onClick) { }
}

// ✅ Good: Remember lambda
@Composable
fun Screen() {
    val onClick = remember { { /* action */ } }
    GoodButton(onClick = onClick)
}

// ✅ Even better: Pass data, not callbacks when possible
@Composable
fun ItemRow(
    item: Item,
    onItemClick: (String) -> Unit
) {
    Row(
        modifier = Modifier.clickable { 
            onItemClick(item.id) 
        }
    ) {
        Text(item.name)
    }
}
```

---

## Navigation

### Navigation Compose

```kotlin
// ✅ Define navigation routes
sealed class Screen(val route: String) {
    object Home : Screen("home")
    object Profile : Screen("profile/{userId}") {
        fun createRoute(userId: String) = "profile/$userId"
    }
    object Settings : Screen("settings")
}

// ✅ Setup NavHost
@Composable
fun AppNavigation() {
    val navController = rememberNavController()
    
    NavHost(
        navController = navController,
        startDestination = Screen.Home.route
    ) {
        composable(Screen.Home.route) {
            HomeScreen(
                onNavigateToProfile = { userId ->
                    navController.navigate(Screen.Profile.createRoute(userId))
                }
            )
        }
        
        composable(
            route = Screen.Profile.route,
            arguments = listOf(
                navArgument("userId") { type = NavType.StringType }
            )
        ) { backStackEntry ->
            val userId = backStackEntry.arguments?.getString("userId")
            ProfileScreen(
                userId = userId,
                onBack = { navController.popBackStack() }
            )
        }
    }
}
```

---

## Theming

### Material Theme

```kotlin
// ✅ Define custom theme
@Composable
fun MyAppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit
) {
    val colors = if (darkTheme) {
        darkColorScheme(
            primary = Purple80,
            secondary = PurpleGrey80
        )
    } else {
        lightColorScheme(
            primary = Purple40,
            secondary = PurpleGrey40
        )
    }
    
    MaterialTheme(
        colorScheme = colors,
        typography = Typography,
        content = content
    )
}

// ✅ Use theme values
@Composable
fun ThemedCard() {
    Card(
        colors = CardDefaults.cardColors(
            containerColor = MaterialTheme.colorScheme.primaryContainer
        )
    ) {
        Text(
            text = "Hello",
            color = MaterialTheme.colorScheme.onPrimaryContainer,
            style = MaterialTheme.typography.bodyLarge
        )
    }
}
```

---

## Testing

### Preview

```kotlin
// ✅ Add previews for composables
@Preview(showBackground = true)
@Preview(uiMode = Configuration.UI_MODE_NIGHT_YES)
@Composable
fun UserCardPreview() {
    MyAppTheme {
        UserCard(
            user = User("1", "John Doe", "john@example.com")
        )
    }
}

// ✅ Preview with different states
@Preview(showBackground = true)
@Composable
fun LoadingPreview() {
    UserScreen(uiState = UiState.Loading)
}

@Preview(showBackground = true)
@Composable
fun SuccessPreview() {
    UserScreen(uiState = UiState.Success(sampleData))
}

@Preview(showBackground = true)
@Composable
fun ErrorPreview() {
    UserScreen(uiState = UiState.Error("Something went wrong"))
}
```

### UI Testing

```kotlin
// ✅ UI tests with ComposeTestRule
class UserScreenTest {
    
    @get:Rule
    val composeTestRule = createComposeRule()
    
    @Test
    fun userScreen_displaysUserName() {
        val user = User("1", "John Doe")
        
        composeTestRule.setContent {
            UserScreen(user = user)
        }
        
        composeTestRule
            .onNodeWithText("John Doe")
            .assertIsDisplayed()
    }
    
    @Test
    fun button_clickTriggersAction() {
        var clicked = false
        
        composeTestRule.setContent {
            Button(onClick = { clicked = true }) {
                Text("Click me")
            }
        }
        
        composeTestRule
            .onNodeWithText("Click me")
            .performClick()
        
        assertTrue(clicked)
    }
}
```

---

## Common Patterns

### Pull to Refresh

```kotlin
@Composable
fun RefreshableList(
    items: List<Item>,
    isRefreshing: Boolean,
    onRefresh: () -> Unit
) {
    val pullRefreshState = rememberPullRefreshState(
        refreshing = isRefreshing,
        onRefresh = onRefresh
    )
    
    Box(modifier = Modifier.pullRefresh(pullRefreshState)) {
        LazyColumn {
            items(items) { item ->
                ItemRow(item)
            }
        }
        
        PullRefreshIndicator(
            refreshing = isRefreshing,
            state = pullRefreshState,
            modifier = Modifier.align(Alignment.TopCenter)
        )
    }
}
```

### Bottom Sheet

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun BottomSheetExample() {
    val sheetState = rememberModalBottomSheetState()
    var showBottomSheet by remember { mutableStateOf(false) }
    
    Button(onClick = { showBottomSheet = true }) {
        Text("Show Bottom Sheet")
    }
    
    if (showBottomSheet) {
        ModalBottomSheet(
            onDismissRequest = { showBottomSheet = false },
            sheetState = sheetState
        ) {
            Column(modifier = Modifier.padding(16.dp)) {
                Text("Bottom Sheet Content")
            }
        }
    }
}
```

### Dialogs

```kotlin
@Composable
fun ConfirmDialog(
    title: String,
    message: String,
    onConfirm: () -> Unit,
    onDismiss: () -> Unit
) {
    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text(title) },
        text = { Text(message) },
        confirmButton = {
            TextButton(onClick = onConfirm) {
                Text("Confirm")
            }
        },
        dismissButton = {
            TextButton(onClick = onDismiss) {
                Text("Cancel")
            }
        }
    )
}
```

---

## Anti-Patterns

### ❌ Don't

```kotlin
// ❌ Don't create state in composable body
@Composable
fun BadComposable() {
    val state = mutableStateOf(0) // Recreated on every recomposition!
}

// ❌ Don't use viewModelScope in composables
@Composable
fun BadScreen(viewModel: MyViewModel) {
    Button(onClick = {
        viewModel.viewModelScope.launch { } // Don't access viewModelScope
    })
}

// ❌ Don't call suspend functions directly
@Composable
fun BadDataLoader() {
    val data = loadData() // Won't compile - suspend function in non-suspend context
}

// ❌ Don't forget keys in lists
LazyColumn {
    items(users) { user -> // Missing key!
        UserRow(user)
    }
}
```

### ✅ Do Instead

```kotlin
// ✅ Use remember
@Composable
fun GoodComposable() {
    val state = remember { mutableStateOf(0) }
}

// ✅ Call ViewModel functions
@Composable
fun GoodScreen(viewModel: MyViewModel) {
    Button(onClick = viewModel::performAction)
}

// ✅ Use LaunchedEffect
@Composable
fun GoodDataLoader() {
    LaunchedEffect(Unit) {
        val data = loadData()
    }
}

// ✅ Always provide keys
LazyColumn {
    items(users, key = { it.id }) { user ->
        UserRow(user)
    }
}
```

---

## Summary

**Key Takeaways:**
1. Hoist state to make composables reusable
2. Use appropriate effect handlers (LaunchedEffect, DisposableEffect, etc.)
3. Always accept and apply Modifier parameters
4. Use keys in lists for stable identity
5. Leverage slots API for flexible composables
6. Collect StateFlow with collectAsStateWithLifecycle
7. Use @Stable and @Immutable for performance
8. Write previews for all composables
9. Follow unidirectional data flow
10. Test UI with ComposeTestRule

---

**Version:** 1.0  
**Last Updated:** 2026-02-15