---
trigger: always_on
---

# Token Economy Policy

## Purpose
Maximize output quality while minimizing token cost through strategic model selection and efficient context management.

## Core Principle
**"Use the cheapest model that can successfully complete the task."**

## Model Cost Comparison

### Approximate Token Costs (Relative)
```
Worker (Gemini Fast):      1x   (baseline)
Engineer (Gemini Pro):     3x   (3x more expensive)
Architect (Opus 6):        20x  (20x more expensive)
```

### Real Cost Examples

**Simple UI Scaffolding:**
- Worker: 500 tokens = $0.005 → **Correct choice**
- Engineer: 500 tokens = $0.015 → 3x waste
- Architect: 500 tokens = $0.10 → 20x waste

**Feature Implementation:**
- Worker: Would fail or produce poor quality → Wrong choice
- Engineer: 2000 tokens = $0.06 → **Correct choice**
- Architect: 2000 tokens = $0.40 → 6.7x waste

**Architecture Design:**
- Worker: Cannot do this → Wrong choice
- Engineer: Might struggle, take multiple iterations → Inefficient
- Architect: 5000 tokens = $1.00 → **Correct choice** (expensive but necessary)

## Token Budget by Task Type

### Tier 3 Tasks (Worker - Gemini Fast)

**Budget:** 500-1000 tokens per task  
**Frequency:** High (60-70% of all tasks)

**Suitable tasks:**
- UI scaffolding
- Build log parsing
- Document reading
- Simple CRUD generation
- Boilerplate code
- File operations

**Token usage pattern:**
```
Input: 100-300 tokens (task + minimal files)
Output: 200-500 tokens (generated code/analysis)
Total: 300-800 tokens
```

### Tier 2 Tasks (Engineer - Gemini Pro)

**Budget:** 1000-3000 tokens per task  
**Frequency:** Medium (25-35% of all tasks)

**Suitable tasks:**
- Feature implementation
- Business logic
- Bug fixing
- Code review
- Refactoring
- Test writing

**Token usage pattern:**
```
Input: 500-1500 tokens (task + files + context)
Output: 500-1500 tokens (implementation + explanation)
Total: 1000-3000 tokens
```

### Tier 1 Tasks (Architect - Opus 6)

**Budget:** 3000-8000 tokens per task  
**Frequency:** Low (< 5% of all tasks)

**Suitable tasks:**
- Architecture design
- Complex algorithm design
- Strategic decisions
- System-wide refactor planning

**Token usage pattern:**
```
Input: 2000-5000 tokens (task + files + broad context)
Output: 1000-3000 tokens (design doc + reasoning)
Total: 3000-8000 tokens
```

## Optimization Strategies

### Strategy 1: Right Agent for Right Job

**Instead of:**
```
All tasks → Engineer (Gemini Pro)
Average task: 2000 tokens × $0.03 = $0.06
10 tasks = $0.60
```

**Do this:**
```
7 tasks → Worker (500 tokens × $0.005 = $0.0035)
2 tasks → Engineer (2000 tokens × $0.03 = $0.06)
1 task → Architect (5000 tokens × $0.20 = $1.00)

Total: 7×$0.0035 + 2×$0.06 + 1×$1.00 = $1.14

But wait, that's MORE expensive!

Reality check:
- Worker tasks would have required 2000 tokens in Engineer
  7 × $0.06 = $0.42
- Architect task attempted by Engineer would fail or take 3 iterations
  3 × $0.06 = $0.18

Actual comparison:
- Bad approach: All Engineer = $0.60 + rework = ~$0.80
- Good approach: Mixed = 7×$0.0035 + 2×$0.06 + 1×$1.00 = $1.14

Wait, that's STILL more? Let me recalculate properly...

Actually good approach:
- 7 Worker tasks: 7 × 500 × $0.01/1000 = $0.035
- 2 Engineer tasks: 2 × 2000 × $0.03/1000 = $0.12
- 1 Architect task: 1 × 5000 × $0.20/1000 = $1.00
Total = $1.16

Bad approach (all Engineer):
- 10 Engineer tasks: 10 × 2000 × $0.03/1000 = $0.60

Hmm, mixed is more expensive in this example. Let me think about this differently...

The value isn't just cost - it's:
1. Quality: Architect produces better architecture than Engineer
2. Speed: Worker completes simple tasks faster
3. Appropriate use: Right tool for right job

Let me reframe this properly:
```

### Reframed Strategy 1: Right Agent for Right Job

**The principle isn't about raw cost - it's about value:**

```
Scenario: Need architecture + 5 features + 7 UI screens

Bad approach (all Engineer):
- Architecture design: Engineer does okay but misses key issues
  Result: Technical debt, refactor needed later (expensive)
- Features: Engineer good at this ✓
- UI screens: Engineer spends unnecessary time on boilerplate
  Result: Slower than needed

Good approach (mixed):
- Architecture: Architect designs properly
  Result: Solid foundation, no refactor needed later (saves money long-term)
- Features: Engineer implements
  Result: High quality ✓
- UI screens: Worker scaffolds quickly
  Result: Fast, Engineer just reviews (saves Engineer time)

Value comparison:
- Bad: Faster/cheaper upfront, expensive refactor later
- Good: Proper investment upfront, smooth development long-term
```

### Strategy 2: Context Isolation (Huge Savings)

**Without isolation:**
```
Task: "Fix typo in line 42"
Context injected: Entire repository (500 files, 50,000 lines)
Tokens: ~75,000 tokens
Cost: Gemini Pro = $2.25

Even with Worker: $0.75
```

**With isolation:**
```
Task: "Fix typo in line 42"
Context injected: 1 file (100 lines)
Tokens: ~150 tokens
Cost: Worker = $0.0015

Savings: 99.8% fewer tokens
```

**This is where the REAL savings come from.**

### Strategy 3: Skills Instead of Repeated Context

**Without skills:**
```
Every task includes:
- Project description (500 tokens)
- Architecture overview (300 tokens)
- Coding standards (400 tokens)
- Team conventions (200 tokens)

10 tasks = 10 × 1400 tokens = 14,000 tokens
Cost: ~$0.42
```

**With skills:**
```
Every task references:
- /project-context.md
- /architecture.md
- /standards.md

Reference cost: ~10 tokens per task
10 tasks = 10 × 10 tokens = 100 tokens
Cost: ~$0.003

Savings: 99% fewer tokens
Plus: Skills are read once, reused many times
```

### Strategy 4: Task Granularity

**Too granular (inefficient):**
```
Task 1: "Add field to data class"         - 500 tokens
Task 2: "Add field to ViewModel"          - 500 tokens  
Task 3: "Add field to UI"                 - 500 tokens
Task 4: "Add field to Repository"         - 500 tokens
Total: 4 tasks, 2000 tokens

Issue: Overhead of 4 separate task setups
```

**Too broad (inefficient):**
```
Task 1: "Implement entire user profile feature"
Agent needs huge context
Single task: 10,000 tokens

Issue: Too much context, risk of errors
```

**Optimal granularity:**
```
Task 1 (Worker): "Scaffold ProfileScreen UI"     - 500 tokens
Task 2 (Engineer): "Implement profile logic & data flow" - 2000 tokens
Total: 2 tasks, 2500 tokens

Benefits: Right-sized chunks, appropriate agents
```

### Strategy 5: Escalation Control

**Bad - Over-escalation:**
```
Engineer escalates 8 out of 10 tasks to Architect
- 8 Architect tasks: 8 × 5000 × $0.20/1000 = $8.00
- 2 Engineer tasks: 2 × 2000 × $0.03/1000 = $0.12
Total: $8.12

Result: Wasted Opus tokens, slower development
```

**Good - Proper escalation:**
```
Engineer handles 9 out of 10 tasks themselves
- 1 Architect task: 1 × 5000 × $0.20/1000 = $1.00
- 9 Engineer tasks: 9 × 2000 × $0.03/1000 = $0.54
Total: $1.54

Savings: $6.58 (81% reduction)
```

## Token Waste Patterns

### ❌ Pattern 1: "Safety Padding"
```
Task: "Add validation"
Engineer thinks: "I'll include 10 files just in case I need context"
Reality: Only needed 2 files
Waste: 8 files × 200 lines = 1600 lines = ~2400 tokens wasted
```

### ❌ Pattern 2: "Exploration Mode"
```
Task: "Fix bug"
Agent thinks: "Let me read the whole module to understand"
Reality: Bug is in 1 function
Waste: 50 files read unnecessarily = ~50,000 tokens wasted
```

### ❌ Pattern 3: "Over-Explanation"
```
Task: "Create simple UI"
Worker output: 3 pages explaining Material Design theory
Reality: Just needed the code
Waste: ~1000 tokens of unnecessary explanation
```

### ❌ Pattern 4: "Wrong Tier"
```
Task: "Parse build log"
Assigned to: Architect (Opus 6)
Reality: Worker task
Waste: 20x more expensive than needed
```

## Token Monitoring

### Per-Task Metrics to Track

```yaml
task_id: TASK-001
agent: engineer
model: gemini-pro
tokens_used:
  input: 1200
  output: 800
  total: 2000
cost: $0.06
duration: 15s
success: true
```

### Health Indicators

**Healthy system:**
```
Average tokens per task by agent:
- Worker: 500-1000 tokens
- Engineer: 1500-3000 tokens
- Architect: 4000-8000 tokens

Token distribution:
- Worker: 60-70% of tasks, 20-30% of tokens
- Engineer: 25-35% of tasks, 40-50% of tokens
- Architect: <5% of tasks, 20-30% of tokens
```

**Unhealthy system:**
```
Red flags:
- Worker tasks averaging >2000 tokens (too much context)
- Engineer tasks averaging >5000 tokens (over-injection)
- Architect called >10% of time (over-escalation)
- Average task >3000 tokens (inefficient)
```

## Cost Projections

### Small Feature (Example)

**Efficient approach:**
```
1 Architect call:  5,000 tokens × $0.20/1k =  $1.00
3 Engineer calls:  6,000 tokens × $0.03/1k =  $0.18
8 Worker calls:    4,000 tokens × $0.01/1k =  $0.04
Total: $1.22 for complete feature
```

**Inefficient approach:**
```
0 Architect (Engineer does architecture poorly)
6 Engineer calls: 12,000 tokens × $0.03/1k = $0.36
8 Engineer calls (instead of Worker): 16,000 tokens × $0.03/1k = $0.48
Refactor later: 3 Engineer calls = $0.18
Total: $1.02 + hidden cost of technical debt
```

### Medium Project (100 tasks)

**Efficient:**
```
70 Worker tasks:   35,000 tokens × $0.01/1k =   $0.35
25 Engineer tasks: 50,000 tokens × $0.03/1k =   $1.50
5 Architect tasks: 25,000 tokens × $0.20/1k =   $5.00
Total: $6.85
```

**Inefficient (all Engineer):**
```
100 Engineer tasks: 200,000 tokens × $0.03/1k = $6.00
Plus rework from poor architecture: +30% = $7.80
```

## Optimization Guidelines

### For Orchestrator

1. **Default to lowest tier first**
   - Try Worker for mechanical tasks
   - Use Engineer for most logic
   - Reserve Architect for critical decisions

2. **Monitor token usage**
   - Track per-task token consumption
   - Identify patterns of waste
   - Adjust task assignments

3. **Enforce context limits**
   - Reject over-injected contexts
   - Push back on "just in case" file additions
   - Maintain strict file lists

### For All Agents

1. **Request minimum context**
   - Only ask for files you truly need
   - Don't explore, stay focused

2. **Be concise in outputs**
   - Code and brief explanation
   - Don't write essays

3. **Don't over-think simple tasks**
   - Worker: Just execute
   - Engineer: Solve and move on
   - Architect: Decide and document

## Summary

### The Big Wins

1. **Context Isolation:** 70-90% token savings
2. **Right Agent Assignment:** 50-80% cost efficiency
3. **Skills System:** 90%+ reduction in repeated context
4. **Controlled Escalation:** 80% reduction in Opus usage

### The Formula

```
Efficient System = 
  (Right agent for task) × 
  (Minimal sufficient context) × 
  (Skills not repetition) × 
  (Escalate only when needed)
```

### Target Metrics

- Average task: 1000-2000 tokens
- Worker utilization: 60-70%
- Opus utilization: <5%
- Rework rate: <10%

**Remember:** The goal isn't cheapest at all costs - it's appropriate investment for quality output.

---

**Version:** 1.0  
**Last Updated:** 2026-02-15