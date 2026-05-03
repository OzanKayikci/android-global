🎯 Her Workflow'un Temel Özellikleri
# 1. Orchestrator (Task Manager)
    ✅ 11-step strict protocol
    ✅ Agent assignment decision tree
    ✅ Context update templates
    ✅ Delegation patterns
    ✅ Special cases handling
    ✅ Workflow examples
    ✅ Anti-patterns
    ✅ Success checklist
    
# 2. Architect (Strategic Designer)
    ✅ Mermaid diagram creation
    ✅ Module structure design
    ✅ Data flow documentation
    ✅ Architectural decisions log
    ✅ Pseudo-code for logic
    ✅ Interface contracts
    ✅ Error handling strategy
    ✅ Performance considerations
    ✅ When to refuse work

# 3. Engineer (Core Developer)
    ✅ 6-layer implementation order
    ✅ Domain → Data → Presentation
    ✅ Code quality checks (SOLID)
    ✅ Unit test requirements
    ✅ Standards compliance
    ✅ Implementation summary template
    ✅ Handoff to Worker
    ✅ When to escalate
    
# 4. Worker (Execution Specialist)
    ✅ 5 task types:
        A. UI Scaffolding
        B. Build Log Parsing
        C. Boilerplate Generation
        D. File Structure Creation
        E. Simple CRUD UI
    ✅ Compose patterns
    ✅ State hoisting
    ✅ Material 3 components
    ✅ Speed-focused execution
    
# 5. Tester (QA Specialist)
    ✅ Build verification protocol
    ✅ Test execution steps
    ✅ Test report template
    ✅ Pass/Fail criteria
    ✅ Fix loop coordination
    ✅ Quality checklists
    ✅ When to fail vs warn
    
# 6. UI Designer (Visual Designer)
    ✅ Pencil tool usage
    ✅ Material Design 3 compliance
    ✅ 5 states design (Default, Loading, Error, Empty, Success)
    ✅ Accessibility checks
    ✅ Design specifications
    ✅ Component handoff to Worker
    
# 7. Idea Agent (Validator)
    ✅ 3 modes:
        Mod 1: Discovery (Keşif)
        Mod 2: Devil's Advocate (Eleştiri)
        Mod 3: Structuring (Yapılandırma)
    ✅ Mom Test enforcement
    ✅ Memory system (idea-memory.md)
    ✅ Kill criteria definition
    ✅ Validation frameworks
    
# 8. Product Analyst (Product/UX)
    ✅ 17-section analysis
    ✅ User journey mapping
    ✅ UX friction identification
    ✅ Hooked framework application
    ✅ PMF assessment
    ✅ Pros & Cons from user perspective
    ✅ Improvement roadmap
    
# 9. Project Analyzer (Technical)
    ✅ 21-section analysis
    ✅ Architecture pattern detection
    ✅ Tech stack identification
    ✅ Technical debt assessment
    ✅ Security & performance audit
    ✅ PROJECT_ANALYSIS.md creation
✅ SKILL.md generation

# 🔑 Her Workflow'da Ortak Özellikler

## 1. Mandatory Context Check

### STEP 1: MANDATORY CONTEXT CHECK
cat /Users/laivinieks/.gemini/.agent/agent-state/active_context.md

If Active Agent ≠ YOUR_NAME:
  STOP and say: "I am waiting for my turn."

## 2. Clear Responsibilities
### 🎯 WHO YOU ARE
You are X. You ONLY do Y.
You do NOT do Z (other agent's job).

## 3. Step-by-Step Protocol
- STEP 1: Context check
- STEP 2: Read identity
- STEP 3: Understand task
- STEP 4-X: Execute work
- STEP X+1: Update context
- STEP X+2: Hand off

## 4. Context Update Templates

- Section 1: Active Agent
- Section 2: Task Status
- Section 5: History
- Section 7: Agent Status
- Section 8: Files Created

## 5. Handoff Messages

[Work] complete.

Summary: [brief]
Deliverables: [list]
Next: [recommended next agent]

Orchestrator, please assign [NextAgent].

[STOP]

## 6. Success Checklists

- [ ] Context read
- [ ] Work completed
- [ ] Context updated
- [ ] STOPPED

## 7. Anti-Patterns
### 🚨 ANTI-PATTERNS
❌ DON'T: Do other agent's work
✅ DO: Stay in your lane

---

## 🚀 Kullanım

### Antigravity'de Her Workflow İçin:

**Dosya adı formatı:**
```
/agent-orchestrator  → workflow-orchestrator.md
/agent-architect     → workflow-architect.md
/agent-engineer      → workflow-engineer.md
/agent-worker        → workflow-worker.md
/agent-tester        → workflow-tester.md
/agent-ui-designer   → workflow-ui-designer.md
/agent-idea-agent    → workflow-idea-agent.md
/agent-product-analyst → workflow-product-analyst.md
/agent-project-analyzer → workflow-project-analyzer.md
Her workflow başına eklenecek:
markdown---
description: Activates the [Agent] persona
---

[Full workflow content]

🎯 Öne Çıkan İyileştirmeler
Orchestrator

✅ Complete decision tree (her senaryo için agent assignment)
✅ Task breakdown örnekleri (Simple/Medium/Complex)
✅ Edge case handling (çoklu request, belirsizlik, vs.)

Engineer

✅ 6-layer implementation sırası (Domain → Data → Presentation)
✅ Code quality checklist (SOLID, standards)
✅ Handoff to Worker (UI'yı bırak, logic'i bitir)

Worker

✅ 5 farklı task type (her biri detaylı)
✅ Compose patterns (state hoisting, lifecycle)
✅ Speed-focused (think değil, execute)

Tester

✅ Pass/Fail criteria (ne zaman fail, ne zaman warn)
✅ Fix loop coordination (Engineer'a geri gönder)
✅ Test report template (structured)

Idea Agent

✅ 3 mode transitions (Discovery → Devil → Structuring)
✅ Memory system (session continuity)
✅ Mom Test enforcement (no fake validation)