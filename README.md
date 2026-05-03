# Android Global Development System

## Quick Start

This is a universal Android development system for use with Google Antigravity.

### What is this?

A structured AI organization with:
- **7 specialized agents** (Orchestrator, Architect, Engineer, Worker, UI Designer, Project Analyzer, Product Analyst)
- **Clear rules** (escalation, context isolation, task contracts, token economy)
- **Android standards** (conventions, Kotlin best practices, Compose patterns)

### How to use

**For a new project:**

1. Create project folder:
   ```
   /project-[your-app-name]/
   ```

2. Copy the template:
   ```
   cp /android-global/templates/new-project-template.md \
      /project-[your-app-name]/SKILL.md
   ```

3. Fill in your project details in the SKILL.md

4. Start working! The global system is automatically imported.

**Example conversation with Antigravity:**

```
You: "Add user authentication to my app"

Antigravity (using this system):
1. Orchestrator analyzes request
2. Assigns Architect to design auth architecture
3. Assigns Engineer to implement
4. Assigns Worker to create UI screens
5. Verifies everything works together
```

### System Components

- **Agents:** `/agents/` - Specialized AI roles
- **Rules:** `/rules/` - How the system operates
- **Standards:** `/standards/` - Android coding standards
  - android-conventions.md (architecture, structure, naming)
  - kotlin-best-practices.md (code style, coroutines, flows)
  - jetpack-compose-patterns.md (state management, UI patterns)
- **Templates:** `/templates/` - Project setup templates

### Key Benefits

- ✅ **Right tool for right job:** Use cheap models for simple tasks, expensive models for complex ones
- ✅ **Token efficient:** 70-90% cost savings through context isolation
- ✅ **Consistent quality:** Follows established patterns and standards
- ✅ **Reusable:** Set up once, use for all projects

### Model Usage

- **Idea Agent (Gemini Pro):** Pre-development validation, discovery, structuring (before coding)
- **Product Analyst (Gemini Pro):** Product/UX analysis, PMF evaluation (existing products)
- **Worker (Gemini Fast):** UI scaffolding, parsing, boilerplate (50-60% of tasks)
- **Tester (Gemini Fast):** Build verification, testing (after every code change)
- **Engineer (Gemini Pro):** Feature implementation, logic, debugging (25-30% of tasks)
- **UI Designer (Gemini Pro + Pencil):** Visual design, mockups, wireframes (10-15% of tasks)
- **Project Analyzer (Gemini Pro):** Codebase analysis, onboarding (<5% of dev tasks)
- **Architect (Opus 6):** Architecture design, critical decisions (<5% of tasks)

### Documentation

- Read `/SKILL.md` for full overview
- Read `/agents/` files to understand each agent's role
- Read `/rules/` files to understand system behavior
- Read `/standards/` files for Android conventions

### Examples

See `/project-nose-aesthetic/` for a sample project setup.

---

**Version:** 1.0  
**Maintained by:** Your Team