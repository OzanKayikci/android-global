# [Your Project Name] - Project Skill

## Import Global Android System

**This project uses the global Android development system.**

**READ FIRST:** `/android-global/SKILL.md`

All agents, rules, and standards from the global system apply to this project.

**Available Standards:**
- Android Conventions (architecture, structure, naming)
- Kotlin Best Practices (code style, coroutines, flows)
- Jetpack Compose Patterns (state management, performance)

---

## Project-Specific Information

### Project Overview

**App Name:** [Your app name]

**Purpose:** [What does this app do? One paragraph description]

**Target Users:** [Who is this app for?]

**Key Features:**
- Feature 1
- Feature 2
- Feature 3

### Tech Stack

**Core:**
- Kotlin [version]
- Jetpack Compose
- Android SDK [min/target/compile versions]

**Architecture:**
- [MVVM | Clean Architecture | MVI]

**Libraries:**
- Hilt (Dependency Injection)
- Retrofit (Networking)
- Room (Database)
- Coil (Image Loading)
- [Add your specific libraries]

**Special Dependencies:**
- [Any unique libraries, e.g., ML Kit, CameraX, MediaPipe]

### Project Structure

```
app/
├── data/
│   ├── local/      # [Database, DataStore, etc.]
│   ├── remote/     # [API services]
│   └── repository/ # [Data access layer]
├── domain/         # [Optional: Use cases, domain models]
└── ui/
    ├── [feature1]/ # [First feature module]
    ├── [feature2]/ # [Second feature module]
    └── common/     # [Shared UI components]
```

### Domain Knowledge

#### [Domain-Specific Concept 1]
[Explain any special domain knowledge AI needs to understand]

Example for face analysis app:
- Face landmarks: 468 points detected by MediaPipe
- Nose shape categories: Roman, Greek, Nubian, etc.
- 3D mesh: Triangulated representation of face geometry

#### [Domain-Specific Concept 2]
[More domain knowledge]

### API Endpoints

**Base URL:** `https://api.example.com/v1/`

**Endpoints:**
- `GET /users/{id}` - Get user details
- `POST /users` - Create user
- [List your endpoints]

### Data Models

**Key models in this app:**

```kotlin
// Example
data class User(
    val id: String,
    val name: String,
    val email: String
)
```

### Navigation Structure

**Main screens:**
1. [Screen 1] - [Purpose]
2. [Screen 2] - [Purpose]
3. [Screen 3] - [Purpose]

**Navigation flow:**
```
[Screen 1] → [Screen 2] → [Screen 3]
     ↓
[Screen 4]
```

### Current State

**Completed:**
- [ ] Project setup
- [ ] Basic navigation
- [ ] [Feature X]

**In Progress:**
- [ ] [Feature Y]

**TODO:**
- [ ] [Feature Z]
- [ ] [Feature W]

### Known Issues

- Issue 1: [Description and status]
- Issue 2: [Description and status]

### Performance Requirements

- [Requirement 1, e.g., "Load time < 2 seconds"]
- [Requirement 2, e.g., "Support 10,000+ items"]

### Special Considerations

- [Any unique constraints or requirements]
- [Accessibility needs]
- [Offline support]
- [Security requirements]

---

## How to Update This File

As the project evolves:
1. Keep "Current State" section up to date
2. Add new features to "Key Features"
3. Update "Known Issues"
4. Add new domain knowledge as needed

This file should be the single source of truth for project context.

---

**Version:** 1.0  
**Last Updated:** [Date]  
**Project Start Date:** [Date]