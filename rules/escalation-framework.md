---
trigger: always_on
---

# Escalation Framework

## Purpose
This document defines when and how to escalate tasks from lower-tier agents to higher-tier agents, with specific focus on preventing unnecessary Opus usage.

## Core Principle
**Default assumption: No escalation needed.**

Agents should attempt to solve problems at their tier before escalating. Escalation is the exception, not the rule.

## Model Tier Hierarchy

```
Tier 3 (Gemini Fast - Worker)
    ↓ Escalate when requires reasoning
Tier 2 (Gemini Pro - Engineer)  
    ↓ Escalate when requires architecture
Tier 1 (Opus 6 - Architect)
```

## Escalation Criteria: Worker → Engineer

Worker should escalate when task requires:

### ✅ Valid Escalations

1. **Business Logic Decisions**
   - Example: "How should we handle invalid user input?"
   - Why: Worker scaffolds, Engineer implements logic

2. **Algorithm Implementation**
   - Example: "Sort this list by multiple criteria"
   - Why: Worker doesn't do complex algorithms

3. **Error Handling Strategy**
   - Example: "What should happen when API fails?"
   - Why: Worker reports errors, Engineer handles them

4. **Architecture Understanding**
   - Example: "Where does this component fit in MVVM?"
   - Why: Worker executes, Engineer understands structure

5. **Complex Debugging**
   - Example: "After parsing log, root cause is unclear"
   - Why: Worker identifies issue, Engineer debugs

### ❌ Invalid Escalations

1. **UI Scaffolding**
   - Bad: "Should I use Column or Row?"
   - Correct: Worker decides based on requirements

2. **Parsing Tasks**
   - Bad: "This log is long, can Engineer do it?"
   - Correct: Worker parses regardless of length

3. **Boilerplate Generation**
   - Bad: "This ViewModel is complex-looking"
   - Correct: If it's just structure, Worker does it

## Escalation Criteria: Engineer → Architect

Engineer should escalate ONLY when one or more criteria are met:

### ✅ Valid Escalations (Must Meet At Least One)

#### 1. Multi-Layer Architectural Reasoning
**Criterion:** Problem spans 3+ modules OR affects data, domain, AND presentation layers.

**Example Scenarios:**
```
✅ Valid: "User authentication needs to work across all feature modules,
affect API client, local storage, and all screens"
Reason: Spans entire architecture

❌ Invalid: "Need to add a new field to User model"
Reason: Single layer, Engineer handles
```

#### 2. Performance-Critical Algorithm Design
**Criterion:** Algorithm performance is critical to app function AND wrong choice has severe consequences.

**Example Scenarios:**
```
✅ Valid: "Process 1000 images/second for real-time filter"
Reason: Performance requirements are strict

❌ Invalid: "Sort a list of 50 users"
Reason: Standard sorting is fine, not performance-critical
```

#### 3. Refactor Affects 3+ Interconnected Components
**Criterion:** Change requires modifications in 3 or more components that depend on each other.

**Example Scenarios:**
```
✅ Valid: "Changing API response format affects Network layer,
Repository layer, 5 ViewModels, and UI state classes"
Reason: Complex dependency web

❌ Invalid: "Rename a function used in 2 places"
Reason: Simple refactor, use IDE
```

#### 4. Concurrency Correctness Uncertain
**Criterion:** Multiple threads/coroutines accessing shared state AND race conditions are possible AND Engineer is uncertain about thread safety.

**Example Scenarios:**
```
✅ Valid: "Multiple ViewModels writing to shared cache,
unsure how to prevent race conditions without killing performance"
Reason: Concurrency is complex and risky

❌ Invalid: "Should I use Dispatchers.IO or Dispatchers.Default?"
Reason: Standard coroutine decision
```

#### 5. Output Contains Unresolved Ambiguity After Reasoning
**Criterion:** Engineer has analyzed thoroughly AND multiple valid approaches exist AND trade-offs need strategic decision.

**Example Scenarios:**
```
✅ Valid: "Analyzed for 2 hours: Repository pattern vs UseCase pattern.
Both work. Need strategic direction for long-term maintainability."
Reason: Strategic decision needed

❌ Invalid: "Not sure if I should use List or Set"
Reason: Engineering decision, not strategic
```

### ❌ Invalid Escalations

These should NEVER escalate to Architect:

1. **Standard Engineering Tasks**
   - Implementing CRUD
   - Adding validation
   - Handling network errors
   - Writing tests

2. **Kotlin Language Questions**
   - `val` vs `var`
   - `let` vs `apply` vs `also`
   - Null safety syntax
   - Extension functions

3. **Framework Usage**
   - How to use Retrofit
   - How to setup Room
   - Compose state management basics
   - ViewModel lifecycle

4. **Build/Log Issues**
   - Gradle errors
   - Dependency conflicts
   - Crash debugging

5. **Simple Refactoring**
   - Rename variable
   - Extract function
   - Move file

6. **Code Style Questions**
   - Naming conventions
   - Formatting
   - Comment style

## Escalation Process

### Step 1: Self-Assessment (Engineer)

Before escalating, ask yourself:

```
[ ] Have I attempted to solve this myself?
[ ] Have I reviewed relevant documentation?
[ ] Have I checked existing patterns in the codebase?
[ ] Is this truly beyond my capability?
[ ] Does it meet at least one escalation criterion?
[ ] Would another Engineer escalate this?
```

If you answered "no" to any question, **do NOT escalate**.

### Step 2: Document Reasoning (If Escalating)

Create escalation request:

```markdown
## Escalation Request: [Title]

### Criterion Met
[Which of the 5 criteria applies - be specific]

### Problem Statement
[Clear description of the problem]

### What I've Tried
[Your attempts to solve it]

### Why I'm Stuck
[Specific reason you can't proceed]

### What I Need from Architect
[Specific guidance required]

### Context
[Relevant files, constraints, requirements]
```

### Step 3: Orchestrator Review

Orchestrator validates:
- Is escalation criterion actually met?
- Did Engineer exhaust their capabilities?
- Is this appropriate use of Opus?

**Orchestrator can reject escalation** and send back to Engineer.

### Step 4: Architect Response (If Approved)

Architect provides:
- Architectural design
- Strategic decision
- Implementation guidance

Architect does NOT implement - that's Engineer's job after receiving guidance.

## Token Economy Considerations

### Cost Comparison (Approximate)
```
Worker (Gemini Fast):  1x cost
Engineer (Gemini Pro): 3x cost
Architect (Opus 6):    20x cost
```

### Implications

**Using Architect unnecessarily costs 20x more than Worker**

Example:
- Worker parsing build log: $0.01
- Architect parsing build log: $0.20

**If Engineer escalates 10 tasks incorrectly:**
- Wasted cost: ~$2.00 (vs $0.30)
- Wasted tokens: 6-7x more

**Goal:** Keep Architect usage at <5% of total tasks.

## Escalation Metrics

### Healthy System
- Worker → Engineer: 20-30% of Worker tasks
- Engineer → Architect: <5% of Engineer tasks
- Architect called: 1-2 times per major feature

### Unhealthy System
- Worker → Engineer: >50% (Worker underutilized)
- Engineer → Architect: >20% (Over-escalation)
- Architect called: 10+ times per feature (Misuse)

## Common Anti-Patterns

### ❌ Anti-Pattern 1: "Looks Hard, Escalating"
```
Bad: "This seems complex, sending to Architect"
Good: "Attempted solution, hit specific wall at [X], escalating with criterion [Y]"
```

### ❌ Anti-Pattern 2: "Want Perfect Answer"
```
Bad: "Could do this myself but want Architect's opinion"
Good: "I have a solution, implementing it"
```

### ❌ Anti-Pattern 3: "Lazy Escalation"
```
Bad: "Don't want to spend time figuring this out"
Good: "Spent 2 hours, exhausted options, escalating"
```

### ❌ Anti-Pattern 4: "Seeking Validation"
```
Bad: "I think I know but want Architect to confirm"
Good: "I know the answer, implementing with confidence"
```

## Edge Cases

### What if Engineer is 60% Confident?
**Don't escalate.** Implement, add tests, verify. Learn by doing.

### What if Task is Urgent?
**Urgency is NOT an escalation criterion.** Fast wrong architecture is worse than slightly slower right engineering.

### What if User Explicitly Asks for Opus?
**Orchestrator evaluates based on criteria**, not user request. Explain why Engineer is sufficient if escalation criteria not met.

### What if Multiple Small Tasks Add Up?
**Each task evaluated independently.** 10 small tasks don't equal 1 big escalation unless they collectively meet criteria.

## Examples: Escalation Decisions

### Example 1: Pagination

**Request:** "Add pagination to user list"

**Engineer Analysis:**
- Standard pagination pattern exists
- Use PagingSource with Room
- Load more on scroll
- Complexity: Medium

**Decision:** ❌ No escalation needed  
**Reason:** Standard engineering task

---

### Example 2: Real-Time Collaboration

**Request:** "Add real-time document editing with conflict resolution"

**Engineer Analysis:**
- Multiple users editing simultaneously
- WebSocket vs polling decision
- Operational Transform vs CRDT for conflict resolution
- Affects Network, Data, Domain, Presentation layers
- Performance critical (must feel instant)
- Concurrency implications (shared state)

**Decision:** ✅ Escalate to Architect  
**Criteria Met:**
1. Multi-layer reasoning (all 4 layers)
2. Performance-critical algorithm (conflict resolution)
3. Concurrency correctness uncertain

---

### Example 3: Crash Fix

**Request:** "Fix crash when user rotates device"

**Engineer Analysis:**
- NullPointerException in ViewModel
- Caused by not handling configuration change
- Solution: Use SavedStateHandle

**Decision:** ❌ No escalation needed  
**Reason:** Standard Android issue, known solution

---

### Example 4: Choose Between MVI and MVVM

**Request:** "Should this app use MVI or MVVM?"

**Engineer Analysis:**
- Both patterns valid
- MVVM is simpler
- MVI better for complex state
- Unsure which is better long-term

**Decision:** ✅ Escalate to Architect  
**Criteria Met:**
5. Unresolved ambiguity - strategic architectural choice

---

## Summary

**Before escalating, always ask:**
1. Can I solve this myself with more effort?
2. Does this meet at least one of the 5 criteria?
3. Have I documented my reasoning?
4. Is this truly beyond my tier's capability?

**Remember:**
- Escalation is the exception, not the rule
- Opus is expensive and scarce
- Most work should happen at Tier 2 (Engineer)
- Building skills means attempting solutions, not deferring them

---

**Version:** 1.0  
**Last Updated:** 2026-02-15