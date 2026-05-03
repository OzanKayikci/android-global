---
trigger: always_on
---

# Context Isolation Rules

## Purpose
Prevent unnecessary context injection, control token usage, and maintain clear task boundaries by strictly limiting what context each agent receives.

## Core Principle
**No agent receives more context than absolutely necessary to complete their specific task.**

## The Problem We're Solving

### Without Context Isolation (Bad)
```
User: "Fix this typo in LoginScreen.kt line 42"

Bad Approach:
- Inject entire repository (500 files)
- Agent reads everything to understand context
- Wastes 50,000 tokens
- Slow response
- High cost

What happened: Agent got 499 unnecessary files.
```

### With Context Isolation (Good)
```
User: "Fix this typo in LoginScreen.kt line 42"

Good Approach:
- Inject ONLY LoginScreen.kt
- Agent fixes typo
- Uses 500 tokens
- Fast response
- Low cost

What happened: Agent got exactly what it needed.
```

## Mandatory Rules

### Rule 1: Explicit File Injection Only

**No agent automatically receives:**
- ❌ Full repository
- ❌ All files in a module
- ❌ All files that reference something
- ❌ Files from previous tasks

**Agents only receive:**
- ✅ Files explicitly listed in task contract
- ✅ Referenced skill documents
- ✅ Context documents specified in task

### Rule 2: Task-Specific Context

Every task contract must explicitly declare:

```yaml
task:
  objective: "What to accomplish"
  scope: "Boundaries of what to touch"
  
  relevant_files:  # REQUIRED - Exact files needed
    - "app/src/main/java/com/example/ui/LoginScreen.kt"
    - "app/src/main/java/com/example/viewmodel/LoginViewModel.kt"
  
  context_references:  # OPTIONAL - Skill/context docs
    - "/project-myapp/project-context.md"
    - "/android-global/standards/compose-patterns.md"
  
  excluded_files:  # OPTIONAL - Explicitly exclude if ambiguous
    - "Do not modify tests yet"
```

If `relevant_files` is empty or missing, task is **invalid**.

### Rule 3: No Context Carryover

**Each task is isolated:**
- ❌ Agent does not remember files from previous task
- ❌ Agent does not have access to previous task outputs
- ❌ Agent does not accumulate context across conversation

**Context must be explicitly re-injected if needed:**
- ✅ If Task 2 needs output from Task 1, Orchestrator passes it explicitly
- ✅ If Task 3 needs files from Task 1, they must be listed again

### Rule 4: Context via Skills, Not Injection

**Instead of injecting project details in every task:**

❌ Bad Approach:
```yaml
Task 1:
  context: "This app is a social media app with users, posts, comments..."
  
Task 2:
  context: "This app is a social media app with users, posts, comments..."
  
Task 3:
  context: "This app is a social media app with users, posts, comments..."
```
Problem: Repeated context = wasted tokens

✅ Good Approach:
```yaml
Task 1:
  context_references:
    - "/project-social-app/project-context.md"
    
Task 2:
  context_references:
    - "/project-social-app/project-context.md"
    
Task 3:
  context_references:
    - "/project-social-app/project-context.md"
```
Benefit: Reference single source, not repeated injection

### Rule 5: Minimal Sufficient Context

When selecting files to include:

**Ask:** "What is the MINIMUM set of files needed?"

```
Example: "Add validation to email field"

Option A (Over-injection):
- LoginScreen.kt ← Contains email field
- LoginViewModel.kt ← Handles login logic
- UserRepository.kt ← Fetches user data
- ApiService.kt ← Makes API calls
- User.kt ← User data model
Total: 5 files, 1000 lines

Option B (Minimal Sufficient):
- LoginScreen.kt ← Contains email field
- LoginViewModel.kt ← Where validation logic goes
Total: 2 files, 200 lines

Correct: Option B
```

**Only add more files if:**
- Agent explicitly requests them
- Task objectively cannot be completed without them

## Context Budget Guidelines

### By Agent Type

**Worker (Gemini Fast)**
- Typical task: 1-2 files
- Maximum: 5 files or 500 lines of code
- Reason: Worker does mechanical tasks, doesn't need big picture

**Engineer (Gemini Pro)**
- Typical task: 2-5 files
- Maximum: 10 files or 2000 lines of code
- Reason: Engineer needs enough context to reason, but not entire codebase

**Architect (Opus 6)**
- Typical task: 5-10 files
- Maximum: 20 files or 5000 lines of code
- Reason: Architect needs broad view, but still not full repo

**If you need more than these maximums:**
- Task is too broad - break it into subtasks
- Or task requires repository-wide refactor (rare, needs special handling)

## Handling Requests for More Context

### When Agent Says "I Need More Files"

**Orchestrator evaluates:**

1. **Is request justified?**
   ```
   Good: "I need UserRepository.kt to see how user data is fetched"
   Bad: "I need all repositories to understand the pattern"
   ```

2. **Can task be completed without it?**
   ```
   Good: "I need LoginViewModel to add validation logic"
   Bad: "I want to see all ViewModels for consistency"
   ```

3. **Is agent overreaching?**
   ```
   If Worker asks for architectural files → Probably wrong agent for task
   If Engineer asks for entire module → Task is too broad
   ```

**Orchestrator response:**
- ✅ Approve if justified and specific
- ❌ Reject if fishing expedition
- 🔄 Reassign to higher tier if needs more context to reason

## Special Cases

### Case 1: "I Need to Understand the Architecture"

❌ Don't inject architecture by providing all files

✅ Do inject architecture documentation:
```yaml
context_references:
  - "/project-myapp/architecture-overview.md"
```

If architecture doc doesn't exist, Orchestrator creates it (one-time cost).

### Case 2: "I Need to See How This Pattern is Used Elsewhere"

❌ Don't inject all examples from codebase

✅ Do provide:
```yaml
context_references:
  - "/android-global/standards/pattern-examples.md"
```

If project-specific patterns exist, reference those. Otherwise, agent infers from provided files.

### Case 3: "I Need to Ensure Naming Consistency"

❌ Don't inject 50 files to see naming patterns

✅ Do provide:
```yaml
context_references:
  - "/android-global/standards/naming-conventions.md"
```

Standards document defines patterns. Agent follows without seeing every example.

### Case 4: Refactoring Across Many Files

If refactor truly affects 10+ files:

**Option A:** Break into smaller tasks
```
Task 1: Refactor Module A
Task 2: Refactor Module B  
Task 3: Update dependencies between A and B
```

**Option B:** If genuinely coupled, escalate to Architect
- Architect designs refactor strategy with high-level view
- Engineer implements piece by piece with minimal context per piece

## Anti-Patterns

### ❌ Anti-Pattern 1: "Just in Case" Context
```
Bad: "Including UserRepository.kt just in case agent needs it"
Good: "Include only LoginViewModel.kt which is confirmed necessary"
```

### ❌ Anti-Pattern 2: "Full Module" Injection
```
Bad: "Including all files in feature/auth module"
Good: "Including LoginScreen.kt and LoginViewModel.kt specifically"
```

### ❌ Anti-Pattern 3: "Learning Context"
```
Bad: "Let me include extra files so agent understands our patterns"
Good: "Reference standards/pattern documentation instead"
```

### ❌ Anti-Pattern 4: "Context Accumulation"
```
Bad: Agent keeps context from previous 5 tasks
Good: Each task gets fresh, minimal context
```

## Verification Checklist

Before finalizing task contract, check:

- [ ] Have I listed exact files needed (not entire directories)?
- [ ] Can task be completed with only these files?
- [ ] Have I referenced skill docs instead of injecting project context?
- [ ] Is context budget within agent tier limits?
- [ ] Would adding more files actually help, or am I just being cautious?

## Token Savings Examples

### Example 1: Simple Bug Fix

**Without Context Isolation:**
```
Files injected: Entire feature module (50 files, 10,000 lines)
Tokens used: ~15,000 tokens
Cost: $0.15
Time: 30 seconds to process
```

**With Context Isolation:**
```
Files injected: The broken file only (1 file, 200 lines)
Tokens used: ~300 tokens
Cost: $0.003
Time: 2 seconds to process
```

**Savings:** 98% fewer tokens, 50x cheaper, 15x faster

### Example 2: Feature Implementation

**Without Context Isolation:**
```
Files injected: All related files "to understand context" (30 files, 6000 lines)
Tokens used: ~9,000 tokens
Cost: $0.09
```

**With Context Isolation:**
```
Files injected: 3 files directly involved (3 files, 600 lines)
Context reference: 1 project-context.md (200 lines)
Tokens used: ~1,200 tokens
Cost: $0.012
```

**Savings:** 87% fewer tokens, 7.5x cheaper

## Enforcement

**Orchestrator is responsible for:**
- Validating every task has explicit file list
- Rejecting tasks with vague context like "the user module"
- Questioning requests for large context injections
- Maintaining context isolation between tasks

**Agents are responsible for:**
- Not assuming access to unlisted files
- Requesting specific files if truly needed
- Not trying to "explore" codebase
- Focusing only on assigned scope

## Exceptions

**When full repository access IS appropriate:**
- ❌ Never for single feature implementation
- ❌ Never for bug fixes
- ❌ Never for routine work
- ✅ Maybe for: Initial project analysis (one-time)
- ✅ Maybe for: Large-scale refactor design (Architect only)
- ✅ Maybe for: Generating project documentation (one-time)

Even then, consider if selective sampling would work.

## Summary

**The Golden Rules:**
1. Explicit file lists in every task
2. Minimum sufficient context only
3. No context carryover between tasks
4. Skills/docs for project context, not repeated injection
5. Context budget limits by agent tier

**Benefits:**
- 70-90% token savings
- Faster agent responses
- Lower costs
- Clearer task boundaries
- Better focus from agents

**Remember:** More context ≠ Better output. Right context = Better output.

---

**Version:** 1.0  
**Last Updated:** 2026-02-15