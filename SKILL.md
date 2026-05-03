# Android Global Development System

## Overview
This is a universal Android development system designed for use across all Android projects. It provides a structured AI organization with clear role separation, token efficiency, and controlled reasoning escalation.

## System Philosophy

### Core Principles
1. **MVP-first development** - Ship working features fast, iterate based on feedback
2. **Strict token efficiency** - Use the right model for the right job
3. **Controlled reasoning escalation** - Start simple, escalate only when necessary
4. **Clear task ownership** - Every task has one responsible agent
5. **Context isolation** - No agent sees more than it needs

### What This System Avoids
- ❌ Full repository injections
- ❌ Uncontrolled model switching
- ❌ Context accumulation across unrelated tasks
- ❌ Role overlap between agents
- ❌ Unnecessary Opus usage

## Model Hierarchy

### Tier 1: Strategic Deep Reasoning (Opus 6)
**Role:** CTO-level decision maker  
**Usage:** Rare / Critical moments only  
**Model:** claude-opus-4-6

**Use ONLY when:**
- Multi-layer architectural reasoning is required
- Performance-critical algorithm design is needed
- Concurrency correctness is uncertain
- Refactor affects multiple modules
- Strategic pivot decisions

**NEVER use for:**
- Build logs
- Simple CRUD
- UI scaffolding
- Document parsing
- Boilerplate generation

### Tier 2: Core Engineering Brain (Gemini Pro)
**Role:** Senior Android Engineer  
**Usage:** Default reasoning model  
**Model:** gemini-3-pro(high)

**Use for:**
- Business logic implementation
- Medium complexity reasoning
- Code review
- Test case generation
- Layer mapping
- API contract definition
- Feature implementation reasoning

### Tier 3: Execution & Utility (Gemini Fast)
**Role:** Implementation Worker  
**Usage:** High frequency  
**Model:** gemini-3-flash

**Use for:**
- UI scaffolding (Jetpack Compose)
- Simple ViewModel creation
- CRUD logic
- Gradle/build error parsing
- Log analysis
- PDF/document parsing
- Formatting and cleanup

## Available Agents

### 1. Orchestrator (Task Manager)
**File:** `/android-global/agents/orchestrator.md`  
**Model:** Gemini Pro  
**Role:** Receives user requests, breaks them into tasks, assigns to appropriate agents

### 2. Architect (Strategic Designer)
**Primary File:** `/android-global/agents/architect.md`  
**Model:** Opus 6 (claude-opus-4-6)  
**Fallback File:** `/android-global/agents/architect-temporary.md`  
**Fallback Model:** Gemini Pro 
**Role:** Makes architectural decisions, designs system structure

**Dynamic Selection:**
- Try Opus 6 first (preferred)
- If unavailable (timeout, rate limit, quota) → Use Gemini Pro fallback automatically
- System adapts without manual intervention

### 3. Engineer (Core Developer)
**File:** `/android-global/agents/engineer.md`  
**Model:** Gemini Pro  
**Role:** Implements features, reviews code, writes tests

### 4. Worker (Execution Specialist)
**File:** `/android-global/agents/worker.md`  
**Model:** Gemini Fast  
**Role:** Handles repetitive tasks, parsing, scaffolding

### 5. UI Designer (Visual Designer)
**File:** `/android-global/agents/ui-designer.md`  
**Tool:** Pencil (Antigravity UI Design Tool)  
**Model:** Gemini Pro  
**Role:** Creates UI mockups, wireframes, visual designs with Pencil

### 6. Project Analyzer (Codebase Analysis Specialist)
**File:** `/android-global/agents/project-analyzer.md`  
**Model:** Gemini Pro  
**Role:** Analyzes existing projects, generates PROJECT_ANALYSIS.md and SKILL.md for onboarding

### 7. Tester (QA Specialist)
**File:** `/android-global/agents/tester.md`  
**Model:** Gemini Fast  
**Role:** Build verification, testing, quality assurance after code changes

### 8. Idea Agent (Discovery, Validation & Structuring)
**File:** `/android-global/agents/idea-agent.md`  
**Model:** Gemini Pro  
**Memory:** `[project-folder]/idea-memory.md`  
**Role:** Pre-development idea pressure-testing across 3 modes  
**Tier:** 0 — Runs before any code is written

**3 Modes:**
- **Mod 1 — Discovery:** Sıfırdan fikir keşfi (Zero to One + Originals)
- **Mod 2 — Devil's Advocate:** Fikri sorgula, varsayımları kır (Mom Test + Hard Thing)
- **Mod 3 — Structuring:** MVP tanımı, kill criteria, ilk test (Lean Startup + Rework)

**Mode Switching:**
- Auto: Konuşma tonunu okuyarak otomatik geçiş
- Manual: "Mod 1/2/3" veya "Discovery/Eleştiri/Yapılandırma"

### 9. Product Analyst (Product & UX Evaluation)
**File:** `/android-global/agents/product-analyst.md`  
**Model:** Gemini Pro  
**Role:** Product analysis from user perspective — problem-solution fit, UX evaluation, PMF signals  
**Tier:** 0.5 — Analyzes existing products (post-development, pre-iteration)

**Analyzes:**
- Problem-solution fit (hangi problemi nasıl çözüyor?)
- User experience (UX friction, onboarding, core flows)
- UI quality (accessibility, polish, consistency)
- Product-market fit signals (retention, monetization, competition)
- Strengths & weaknesses (pros/cons from user perspective)

**Differs from:**
- Project Analyzer → Technical (code, architecture)
- Product Analyst → Product/UX (user value, experience)

## Rules and Protocols

### Escalation Framework
**File:** `/android-global/rules/escalation-framework.md`  
Defines when and how to escalate from Gemini Pro to Opus 6.

### Context Isolation
**File:** `/android-global/rules/context-isolation.md`  
Prevents unnecessary context injection and token waste.

### Task Contract
**File:** `/android-global/rules/task-contract.md`  
Mandatory format for all tasks - ensures clarity and reduces errors.

### Token Economy
**File:** `/android-global/rules/token-economy.md`  
Guidelines for efficient model usage and cost control.

## Android Development Standards

### Conventions
**File:** `/android-global/standards/android-conventions.md`  
Naming conventions, project structure, architecture patterns.

### Kotlin Best Practices
**File:** `/android-global/standards/kotlin-best-practices.md`  
Code style, null safety, coroutines, flows.

### Jetpack Compose Patterns
**File:** `/android-global/standards/jetpack-compose-patterns.md`  
Composable design, state management, side effects.

## How to Use This System

### For New Projects
1. Create a new project folder: `/mnt/skills/user/project-[name]/`
2. Copy template: `/android-global/templates/new-project-template.md`
3. Fill in project-specific context
4. Import this global skill in your project's SKILL.md

### For Existing Projects
1. Create project skill file that imports this global system
2. Add only project-specific context (tech stack, domain knowledge, etc.)
3. All agents and rules from global system will apply automatically

### Example Project Structure
```
/mnt/skills/user/project-my-app/
├── SKILL.md                  # Imports android-global + adds project context
├── project-context.md        # What this app does
├── tech-stack.md             # Libraries, APIs, dependencies
└── domain-knowledge.md       # Business logic, special requirements
```

## Workflow Example

**User Request:** "Add user authentication to the app"

**Orchestrator receives request:**
1. Analyzes complexity
2. Checks if architectural decision needed
3. Breaks into subtasks
4. Assigns tasks to agents

**Task Flow:**
1. **Architect (Opus):** Design authentication architecture (if new pattern needed)
2. **UI Designer (Pencil):** Create mockups for login/signup screens
3. **Engineer (Gemini Pro):** Implement repository, use cases, ViewModel
4. **Worker (Gemini Fast):** Scaffold Compose UI from UI Designer's mockups
5. **Worker (Gemini Fast):** Parse build logs, report errors
6. **Engineer (Gemini Pro):** Fix any complex issues
7. **Orchestrator:** Verify completion, summarize results

## Token Efficiency Tips

1. **Always specify exact files needed** - Don't inject entire repository
2. **Start with lowest tier** - Worker first, escalate only if stuck
3. **Reuse context via skills** - Don't repeat project context in every task
4. **Use task contracts** - Clear inputs/outputs prevent back-and-forth
5. **Architect consults only** - Opus never does implementation

## Getting Started

1. Read this SKILL.md
2. Read agent files in `/agents/` folder
3. Read rules in `/rules/` folder
4. Review standards in `/standards/` folder
5. Use template in `/templates/` for your first project

## Maintenance

This global system should be updated when:
- New Android best practices emerge
- Team learns better patterns
- Token costs change significantly
- New models become available

**All updates propagate to all projects automatically** since they import this system.

---

**Version:** 1.0  
**Last Updated:** 2026-02-15  
**Maintained By:** Your Team