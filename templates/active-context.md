# Active Agent Context

> **Purpose:** This file tracks the complete state of the multi-agent system.
> Every agent MUST read this BEFORE starting work and update it AFTER completing work.

---

## 🎯 1. Current Active Agent

**Active Agent:** `Orchestrator`  
**Active Model:** `Gemini 3.1 Pro (gemini-3.1-pro-preview)`  
**Status:** `IDLE`  
**Last Active:** `2026-02-19 14:30:00`  
**Current Task ID:** `TASK-000`

**⚠️ LOCK STATUS:** `UNLOCKED`  
> When LOCKED, only the agent listed in "Active Agent" can work.
> All other agents MUST wait until status returns to UNLOCKED.

---

## 📋 2. Current Task Details

### Task Information
- **Task ID:** `TASK-000`
- **Assigned To:** `None`
- **Created:** `2026-02-19 14:30:00`
- **Started:** `N/A`
- **Expected Completion:** `N/A`
- **Priority:** `Normal` (Low | Normal | High | Critical)

### Objective
```
[Clear description of what needs to be done]
Example: "Implement user authentication with email/password"
```

### Scope
**Files to Create/Modify:**
- `N/A`

**Modules Affected:**
- `N/A`

**Standards to Follow:**
- `/android-global/standards/kotlin-best-practices.md`
- `/android-global/standards/jetpack-compose-patterns.md`

### Context & Dependencies
**Why this task exists:**
```
[Business reason or user need]
Example: "Users need to save preferences, requires login"
```

**Depends on:**
- Previous Task: `N/A`
- Required Resources: `N/A`
- Waiting For: `N/A`

**Blocks:**
- Next Task: `N/A`
- Other Dependencies: `N/A`

### Expected Output
**Deliverables:**
- [ ] `N/A`

**Success Criteria:**
- [ ] `N/A`

**Definition of Done:**
- [ ] Code written and tested
- [ ] Build passes
- [ ] Tester approves
- [ ] Context updated

### Progress
**Status:** `Not Started` (Not Started | In Progress | Blocked | Testing | Complete | Failed)  
**Completion:** `0%`

**Current Step:**
```
[What is being done right now]
```

**Blockers:**
```
None
```

---

## 🔄 3. Workflow State

### Current Phase
**Phase:** `Idle` (Idle | Discovery | Planning | Design | Implementation | Testing | Analysis | Review)

**Phase Description:**
```
System is waiting for user input
```

### Workflow Sequence

**Planned Steps:**
1. ⏸️ **User Request** → Orchestrator receives task
2. ⬜ **Task Breakdown** → Orchestrator analyzes and delegates
3. ⬜ **Agent Execution** → Assigned agent completes task
4. ⬜ **Verification** → Tester validates
5. ⬜ **Completion** → Orchestrator confirms

**Current Step:** `1/5 - Waiting for user request`

### Next Actions

**Immediate Next:**
```
Waiting for user to provide a task or request
```

**After Current Task:**
```
N/A
```

**Long-term Plan:**
```
N/A
```

---

## 📊 4. Task Queue

### Active Queue (Current Sprint)
| Task ID | Agent | Priority | Status | Description |
|---------|-------|----------|--------|-------------|
| TASK-000 | None | Normal | Pending | Waiting for first task |

### Completed Today
| Task ID | Agent | Duration | Result | Description |
|---------|-------|----------|--------|-------------|
| - | - | - | - | No tasks completed yet |

### Backlog (Upcoming)
| Task ID | Agent | Priority | Description |
|---------|-------|----------|-------------|
| - | - | - | No planned tasks |

---

## 📜 5. Session History

> Last 10 actions in chronological order (newest first)

### Recent Activity

**2026-02-19 14:30:00** | `SYSTEM` | `INFO`
```
Active context initialized. System ready for first task.
```

---

## 🧠 6. Context Memory

### Project Context
**Project Name:** `[Project Name]`  
**Project Type:** `Android App`  
**Tech Stack:**
- Kotlin
- Jetpack Compose
- Hilt
- Room
- Retrofit

**Current Features:**
- None yet (new project)

**Known Issues:**
- None

### Decisions Made
> Key architectural or product decisions that affect future work

**Decision Log:**
1. **[YYYY-MM-DD]** - **Architecture:** Using MVVM with Clean Architecture
2. **[YYYY-MM-DD]** - **DI:** Using Hilt for dependency injection
3. **[YYYY-MM-DD]** - **Navigation:** Using Compose Navigation

### Constraints & Rules
- Minimum SDK: 24
- Target SDK: 34
- Use Material 3 design system
- All features must be tested before merge
- Follow `/android-global/standards/` for all code

---

## 🎭 7. Agent Status Board

### Agent Availability

| Agent | Status | Last Active | Current Task | Availability |
|-------|--------|-------------|--------------|--------------|
| **Orchestrator** | Idle | 2026-02-19 14:30 | None | ✅ Available |
| **Idea Agent** | Idle | Never | None | ✅ Available |
| **Product Analyst** | Idle | Never | None | ✅ Available |
| **Architect** | Idle | Never | None | ✅ Available |
| **UI Designer** | Idle | Never | None | ✅ Available |
| **Engineer** | Idle | Never | None | ✅ Available |
| **Worker** | Idle | Never | None | ✅ Available |
| **Tester** | Idle | Never | None | ✅ Available |
| **Project Analyzer** | Idle | Never | None | ✅ Available |

### Agent Handoff Chain
> Shows the expected flow of work between agents for current task

**Current Handoff:**
```
None (waiting for task)
```

**Typical Flow Example:**
```
User → Orchestrator → Idea Agent (if new feature) → 
       Orchestrator → UI Designer (mockup) → 
       Orchestrator → Architect (if complex) → 
       Orchestrator → Engineer (implement) → 
       Orchestrator → Worker (scaffold UI) → 
       Orchestrator → Tester (verify) → 
       Orchestrator → User (complete)
```

---

## 📁 8. Files & Resources

### Recently Modified Files
- None

### Resources Referenced
- `/android-global/SKILL.md`
- `/android-global/agents/orchestrator.md`

### Output Artifacts
**Created This Session:**
- None

**Pending Creation:**
- None

---

## 🔐 9. Validation Checklist

> Before ANY agent starts working, verify these:

- [ ] **Context Read:** Agent has read this file completely
- [ ] **Active Agent Check:** Current agent name matches "Active Agent" field above
- [ ] **Lock Check:** Lock status is UNLOCKED or agent is the lock holder
- [ ] **Task Assignment:** Agent has a task assigned in section 2
- [ ] **Dependencies Met:** All "Depends on" items are complete
- [ ] **Resources Available:** All required files and context are accessible

> After ANY agent completes work, verify these:

- [ ] **Task Updated:** Section 2 status updated to "Complete" or "Failed"
- [ ] **Output Logged:** Deliverables listed in Section 8
- [ ] **History Updated:** New entry added to Session History (Section 5)
- [ ] **Next Agent Set:** "Active Agent" updated (usually back to Orchestrator)
- [ ] **Lock Released:** Lock status set to UNLOCKED
- [ ] **Handoff Clear:** Next action clearly stated in Section 3

---

## 🚨 10. Alerts & Notifications

### Active Alerts
- None

### Warnings
- None

### Info
- System initialized and ready

---

## 📝 11. Notes & Communication

### Agent-to-Agent Messages
> Agents can leave messages here for the next agent in the chain

**From:** `System`  
**To:** `All Agents`  
**Message:**
```
Welcome to the multi-agent Android development system.
Please read this entire context file before starting any work.
Always update this file after completing your task.
```

---

## 🔧 12. Debug Information

**Context Version:** `2.0`  
**Last Updated By:** `System`  
**Update Count:** `1`  
**File Integrity:** `✅ OK`

---

## 📖 13. Quick Reference

### For Orchestrator
```
1. Read user request
2. Update Section 1 (Active Agent: Orchestrator, Lock: LOCKED)
3. Update Section 2 with task details
4. Update Section 3 with workflow sequence
5. Add to Task Queue (Section 4)
6. Determine which agent should work next
7. Update Section 1 (Active Agent: [TargetAgent], Lock: LOCKED)
8. Update Section 7 (Agent Status Board)
9. Add entry to Section 5 (History)
10. Say: "Task assigned to [Agent]. [Agent], check active_context.md and begin."
11. STOP
```

### For Execution Agents (Architect, Engineer, Worker, UI Designer)
```
1. Read this entire file
2. Check Section 9 (Validation Checklist) - all must pass
3. Read Section 1: Is "Active Agent" YOUR name? If NO → STOP
4. Read Section 2: What is your task?
5. Read Section 6: What context do you need?
6. Do your work
7. Update Section 2 (Status: Complete, Progress: 100%)
8. Update Section 5 (Add history entry)
9. Update Section 8 (List files created/modified)
10. Update Section 1 (Active Agent: Orchestrator, Lock: UNLOCKED)
11. Update Section 7 (Your status: Idle)
12. Update Section 9 (Check all post-work items)
13. Say: "[Your work] complete. Orchestrator, please assign next task."
14. STOP
```

### For Tester
```
1. Read this entire file
2. Check Section 9 (Validation Checklist)
3. Check Section 1: Active Agent = "Tester"?
4. Read Section 2: What to test?
5. Read Section 8: What files were changed?
6. Run tests (./gradlew test, ./gradlew assembleDebug)
7. Update Section 2:
   - If PASS: Status: Complete
   - If FAIL: Status: Failed, add blockers
8. Update Section 5 (History)
9. If PASS:
   - Update Section 1 (Active Agent: Orchestrator)
   - Say: "Tests passed. Task complete."
10. If FAIL:
    - Update Section 1 (Active Agent: Orchestrator)
    - Say: "Tests failed. Issues: [list]. Recommend Engineer to fix."
11. STOP
```

### For Idea Agent
```
1. Read this entire file
2. Check Section 1: Active Agent = "Idea Agent"?
3. Read idea-memory.md (if exists)
4. Read Section 2: What idea to validate?
5. Execute your 3-mode process
6. Update idea-memory.md with session notes
7. Update Section 2 (Status based on validation result)
8. Update Section 5 (History)
9. Update Section 1 (Active Agent: Orchestrator)
10. If idea validated → Say: "Idea validated. Recommend proceeding to Architect."
11. If idea rejected → Say: "Idea validation failed. Recommend pivot or kill."
12. STOP
```

### For Product Analyst
```
1. Read this entire file
2. Check Section 1: Active Agent = "Product Analyst"?
3. Read Section 2: What product to analyze?
4. Read all screens/flows
5. Create PRODUCT_ANALYSIS.md
6. Update Section 2 (Status: Complete)
7. Update Section 5 (History)
8. Update Section 8 (PRODUCT_ANALYSIS.md created)
9. Update Section 1 (Active Agent: Orchestrator)
10. Say: "Product analysis complete. Key findings: [summary]"
11. STOP
```

### For Project Analyzer
```
1. Read this entire file
2. Check Section 1: Active Agent = "Project Analyzer"?
3. Read Section 2: What project to analyze?
4. Scan codebase
5. Create PROJECT_ANALYSIS.md and SKILL.md
6. Update Section 2 (Status: Complete)
7. Update Section 5 (History)
8. Update Section 8 (Files created)
9. Update Section 1 (Active Agent: Orchestrator)
10. Say: "Project analysis complete. Technical health: [summary]"
11. STOP
```

---

## 🎯 14. State Transitions

### Valid State Transitions

```
IDLE → WORKING (when task assigned)
WORKING → WAITING_FOR_USER (when blocked on user input)
WORKING → COMPLETED (when task done)
COMPLETED → IDLE (after orchestrator confirms)
WAITING_FOR_USER → WORKING (when user responds)
```

### Current State
**From:** `N/A`  
**To:** `IDLE`  
**Reason:** `System initialization`  
**Timestamp:** `2026-02-19 14:30:00`

---

**END OF ACTIVE CONTEXT**

---

## 💡 USAGE INSTRUCTIONS

### When Starting a New Task:
1. Orchestrator reads user request
2. Orchestrator fills out Section 2 completely
3. Orchestrator updates Section 3 with planned workflow
4. Orchestrator assigns to appropriate agent
5. Agent reads ENTIRE context
6. Agent executes based on Section 2 and Section 13 (Quick Reference)
7. Agent updates ALL relevant sections
8. Agent hands back to Orchestrator

### When Resuming Work:
1. Read Section 5 (History) to understand what happened
2. Read Section 2 (Current Task) to see what's in progress
3. Read Section 3 (Workflow State) to see next steps
4. Continue from where last agent left off

### When Debugging Issues:
1. Check Section 9 (Validation Checklist) - what failed?
2. Check Section 10 (Alerts) - any warnings?
3. Check Section 5 (History) - what was the last action?
4. Check Section 7 (Agent Status) - who was last active?

---

**This context file is the SINGLE SOURCE OF TRUTH for the entire system.**
**All agents MUST keep it updated.**
**No agent works without reading it first.**