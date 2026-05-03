---
trigger: always_on
---

# Task Contract Format

## Core Principle
**"If the task isn't clear enough to complete, it shouldn't be assigned."**

Incomplete tasks → Wasted iterations, confusion, poor results.

---

## Mandatory Contract Fields

Every task MUST include:

```yaml
# WHO
agent: [orchestrator | architect | engineer | worker | ui-designer | tester | idea-agent | product-analyst | project-analyzer]
model: [opus-6 | gemini-3.1-pro-preview | gemini-3-flash-preview]

# WHAT
objective: |
  Specific action + clear noun + measurable outcome
  Example: "Implement pagination in UserListViewModel using Paging 3"

scope: |
  IN SCOPE: [What IS included]
  NOT IN SCOPE: [What is NOT included]

# INPUTS
relevant_files:
  - "exact/path/to/file1.kt"
  - "exact/path/to/file2.kt"

context_references:
  - "/android-global/standards/kotlin-best-practices.md"

# WHY (optional for simple tasks)
context: |
  Background: [Why this task exists]
  Problem: [What's wrong or missing]

# CONSTRAINTS (when applicable)
constraints:
  technical: ["Constraint 1", "Constraint 2"]
  business: ["Deadline", "Performance target"]
  quality: ["Test coverage", "Standards"]

# OUTPUTS
expected_output: |
  Clear deliverable description with format

success_criteria:
  - [ ] Measurable criterion 1
  - [ ] Measurable criterion 2

# DEPENDENCIES (when applicable)
depends_on: "TASK-XXX"
blocks: "TASK-YYY"
```

---

## Field Definitions

### 1. Agent & Model
**Required:** Always

**Valid combinations:**
```
Idea Agent      → gemini-3.1-pro-preview
Product Analyst → gemini-3.1-pro-preview
Orchestrator    → gemini-3.1-pro-preview
Architect       → opus-6 (fallback: gemini-3.1-pro-preview)
Engineer        → gemini-3.1-pro-preview
UI Designer     → gemini-3.1-pro-preview
Project Analyzer→ gemini-3.1-pro-preview
Worker          → gemini-3-flash-preview
Tester          → gemini-3-flash-preview
```

### 2. Objective
**Required:** Always

**Good objectives:**
✅ "Implement pagination in UserListViewModel using Paging 3"
✅ "Fix crash in LoginScreen when email field is empty"
✅ "Refactor ProfileRepository to use coroutines"

**Bad objectives:**
❌ "Make app better" (too vague)
❌ "Fix bugs" (what bugs?)
❌ "Add stuff to profile" (what stuff?)

**Formula:** `[Action verb] + [Specific target] + [Method/constraint]`

### 3. Scope
**Required:** Always

**Template:**
```yaml
scope: |
  IN SCOPE:
  - File1.kt - Add pagination logic
  - File2.kt - Update data fetching
  
  NOT IN SCOPE:
  - UI changes (separate task)
  - Caching (future task)
```

**Purpose:** Prevent scope creep, clarify boundaries.

### 4. Relevant Files
**Required:** For implementation tasks

**Rules:**
- Exact paths (no wildcards)
- Only files agent truly needs
- Respect tier limits (see context-isolation.md)

```yaml
relevant_files:
  - "app/src/main/java/ui/UserListScreen.kt"
  - "app/src/main/java/viewmodel/UserListViewModel.kt"
  - "app/src/main/java/data/UserRepository.kt"
```

### 5. Context References
**Required:** When referencing shared docs

**Instead of repeating standards, reference them:**
```yaml
context_references:
  - "/android-global/standards/kotlin-best-practices.md"
  - "/project-social-app/project-context.md"
```

### 6. Context (Background)
**Required:** For complex tasks only

**Keep brief:**
```yaml
context: |
  Users report slow loading (10k users loaded at once).
  Backend supports pagination (?page=X&size=Y).
  Need to implement client-side paging.
```

### 7. Constraints
**Required:** When applicable

```yaml
constraints:
  technical:
    - "Must use existing Retrofit instance"
    - "No database schema changes"
  business:
    - "Must complete by Friday"
    - "Handle 10k+ items"
  quality:
    - "Unit tests required"
    - "Coverage ≥ 70%"
```

### 8. Expected Output
**Required:** Always

**Be specific:**
```yaml
expected_output: |
  - Modified UserListViewModel.kt with pagination
  - Modified UserRepository.kt with page-based fetching
  - Unit tests for pagination logic
  - No UI changes (Worker handles that)
```

### 9. Success Criteria
**Required:** For complex tasks

**Make measurable:**
```yaml
success_criteria:
  - [ ] Loads 20 items per page
  - [ ] Can scroll to load more
  - [ ] Unit tests pass
  - [ ] No crash with empty list
```

### 10. Dependencies
**Required:** When task depends on others

```yaml
depends_on: "TASK-042"  # Must complete first
blocks: "TASK-044"      # This blocks that
```

---

## Quick Templates

### Feature Implementation
```yaml
agent: engineer
model: gemini-3.1-pro-preview
objective: "Implement [feature] with [functionality]"
scope: |
  IN SCOPE: [Files to modify]
  NOT IN SCOPE: [Exclusions]
relevant_files: ["file1.kt", "file2.kt"]
context_references: ["/android-global/standards/kotlin-best-practices.md"]
expected_output: "[Modified files + tests]"
success_criteria:
  - [ ] Feature works as described
  - [ ] Tests pass
```

### Bug Fix
```yaml
agent: engineer
model: gemini-3.1-pro-preview
objective: "Fix [bug] in [component]"
scope: "IN SCOPE: [Buggy component only]"
relevant_files: ["path/to/buggy-file.kt"]
context: |
  Bug: [Description]
  Trigger: [When it occurs]
  Error: [Stack trace]
expected_output: "Fixed [file] + regression test"
success_criteria:
  - [ ] Bug no longer occurs
  - [ ] Test prevents regression
```

### UI Scaffolding
```yaml
agent: worker
model: gemini-3-flash-preview
objective: "Scaffold Compose UI for [screen]"
scope: "Single Composable file"
context: |
  Components needed:
  - TextField (email)
  - TextField (password)
  - Button (login)
context_references: ["/android-global/standards/jetpack-compose-patterns.md"]
expected_output: "[ScreenName].kt with state hoisting"
success_criteria:
  - [ ] All components present
  - [ ] State properly hoisted
  - [ ] Material 3 compliant
```

### Architecture Design
```yaml
agent: architect
model: opus-6
objective: "Design architecture for [system]"
scope: |
  IN SCOPE: [Modules/layers affected]
  NOT IN SCOPE: [What's not redesigned]
context: |
  Current: [Situation]
  Problem: [Issue]
  Requirements: [Needs]
expected_output: |
  Architecture document with:
  - Component diagram
  - Data flow
  - Implementation strategy
success_criteria:
  - [ ] Meets requirements
  - [ ] Scalable design
  - [ ] Clear implementation path
```

### Build Analysis
```yaml
agent: worker
model: gemini-3-flash-preview
objective: "Parse build log and identify errors"
input_data:
  build_log: "[Gradle output]"
expected_output: |
  Error report:
  - Error 1: [File:line] [Issue] [Fix suggestion]
  - Error 2: [...]
success_criteria:
  - [ ] All errors identified
  - [ ] Files and lines specified
  - [ ] Fix suggestions provided
```

### Product Analysis
```yaml
agent: product-analyst
model: gemini-3.1-pro-preview
objective: "Analyze [app] from user/UX perspective"
scope: "Full product review (17 sections)"
context: "Evaluate PMF, UX friction, retention"
expected_output: "PRODUCT_ANALYSIS.md with pros/cons"
success_criteria:
  - [ ] All 17 sections complete
  - [ ] Pros/cons identified
  - [ ] Improvement roadmap created
```

### Idea Validation
```yaml
agent: idea-agent
model: gemini-3.1-pro-preview
objective: "Validate [feature idea] using 3-mode process"
scope: "Idea validation only (no implementation)"
context: "User suggests: [Description]"
expected_output: |
  - idea-memory.md updated
  - Verdict: Approved/Rejected/Needs validation
  - If approved: MVP structure defined
success_criteria:
  - [ ] Mom Test applied
  - [ ] Kill criteria defined
  - [ ] Clear recommendation
```

---

## Validation Checklists

### Before Assigning (Orchestrator)
```
[ ] Agent and model specified
[ ] Objective clear and specific
[ ] Scope defined (in/out)
[ ] Files listed (or N/A for analytical tasks)
[ ] Expected output described
[ ] Success criteria defined (if complex)
```

If any fails → Contract incomplete, don't assign.

### Upon Receiving (Agent)
```
[ ] I understand objective
[ ] I have file access
[ ] Constraints are clear
[ ] Output format is clear
[ ] Success is measurable
```

If any fails → Request clarification, don't guess.

---

## Common Anti-Patterns

### ❌ Vague Objective
```yaml
Bad:  objective: "Make app better"
Good: objective: "Implement pagination in UserListViewModel"
```

### ❌ Missing Scope
```yaml
Bad:  objective: "Fix user module"
      # What files? What's broken?
      
Good: objective: "Fix NullPointerException in UserRepository.getUser()"
      scope: "UserRepository.kt only, do not modify API"
```

### ❌ No Files
```yaml
Bad:  objective: "Refactor authentication"
      relevant_files: []
      
Good: relevant_files:
        - "LoginViewModel.kt"
        - "AuthRepository.kt"
```

### ❌ Unmeasurable Success
```yaml
Bad:  - [ ] Code is good
      - [ ] Works well
      
Good: - [ ] Login succeeds with valid credentials
      - [ ] Error shown for invalid credentials
      - [ ] Unit tests pass
```

---

## Handling Incomplete Contracts

### If Orchestrator Creates Incomplete Contract
1. Self-check fails
2. Identify missing fields
3. Ask user for clarification
4. Complete before assigning

### If Agent Receives Incomplete Contract
```yaml
status: blocked
reason: "Task contract incomplete"
missing:
  - "Objective too vague"
  - "No files specified"
request: "Provide [specific information]"
```

Agent does NOT guess. Agent requests clarity.

---

## Contract Benefits

**For Orchestrator:**
- Forces clear thinking
- Prevents ambiguity
- Better resource allocation

**For Agents:**
- Clear expectations
- Focused execution
- Measurable success

**For System:**
- Token efficiency (no wasted iterations)
- Faster completion
- Higher quality

---

## Summary

**Every task needs:**
1. ✅ Clear objective (what to do)
2. ✅ Defined scope (what's in/out)
3. ✅ Explicit files (what to access)
4. ✅ Expected output (what to deliver)
5. ✅ Success criteria (how to verify)

**If you can't fill the contract clearly, the task isn't ready.**

**Time spent on clear contracts saves 10x in execution.**

---

## Real-World Examples

### Example 1: Login Feature

```yaml
agent: engineer
model: gemini-3.1-pro-preview
objective: "Implement user login with email/password authentication"
scope: |
  IN SCOPE: LoginViewModel, LoginUseCase, AuthRepository
  NOT IN SCOPE: UI (Worker), Registration, Social login
relevant_files:
  - "presentation/LoginViewModel.kt" (create)
  - "domain/usecase/LoginUseCase.kt" (create)
  - "data/repository/AuthRepository.kt" (modify)
context: |
  Backend: POST /auth/login → returns token
  Store token in DataStore
constraints:
  - "Use StateFlow for state"
  - "Unit tests ≥70% coverage"
expected_output: |
  LoginViewModel, LoginUseCase, tests
success_criteria:
  - [ ] Login succeeds with valid credentials
  - [ ] Error for invalid credentials
  - [ ] Token stored on success
  - [ ] Tests pass (≥70%)
depends_on: "TASK-040" (AuthApi)
blocks: "TASK-043" (Worker: UI)
```

### Example 2: Bug Fix

```yaml
agent: engineer
model: gemini-3.1-pro-preview
objective: "Fix NullPointerException in ProfileScreen (null avatar)"
scope: "ProfileViewModel.kt only"
relevant_files: ["presentation/profile/ProfileViewModel.kt"]
context: |
  Crash: ProfileViewModel.kt:67 when avatarUrl is null
  Occurs: User has no profile picture
expected_output: "Null-safe avatar handling + test"
success_criteria:
  - [ ] No crash when avatarUrl is null
  - [ ] Default placeholder shows
  - [ ] Unit test prevents regression
```

---

## Multi-Agent Task Chains

**Complex Feature Example: Real-Time Chat**

```
TASK-100 (Idea Agent) → Validate need
    ↓ (if approved)
TASK-101 (Architect) → Design architecture
TASK-102 (UI Designer) → Create mockup
    ↓
TASK-103 (Engineer) → Implement logic
    ↓
TASK-104 (Worker) → Scaffold UI
    ↓
TASK-105 (Tester) → Verify
    ↓
TASK-106 (Product Analyst) → Analyze UX
```

**Each task:**
- ✅ Independent and completable
- ✅ Explicit dependencies
- ✅ Measurable success
- ✅ Clear handoffs

---

**Version:** 2.0  
**Last Updated:** 2026-02-19