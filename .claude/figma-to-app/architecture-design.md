# Skill: Architecture Design

**Name**: `architecture-design`
**Description**: Design DDD-based fullstack architecture and create implementation plan
**Category**: Figma-to-App Workflow
**User-invocable**: Yes

---

## Purpose

Designs a comprehensive Domain-Driven Design (DDD) based fullstack architecture for Next.js + FastAPI, makes technology stack decisions, and creates a detailed module-by-module implementation plan.

---

## Usage

```
/architecture-design [--stack="tech1,tech2"]
```

**Optional Arguments**:
- `--stack`: User-specified technologies (e.g., `--stack="postgresql,redis"`)

**Example**:
```
/architecture-design
/architecture-design --stack="postgresql,redis,rabbitmq"
```

**Prerequisites**: Must have completed `/prd-generate` first.

---

## Pre-conditions (Entry Gate)

Before starting:
- [x] GATE 2 passed: PRD validated
- [x] `docs/requirements/PRD.md` exists
- [x] `docs/requirements/USER_SCENARIOS.md` exists
- [ ] User available for architecture approval discussion (10-15 minutes)

---

## Execution Flow

### Step 1: Initialize

Display welcome message:

```
🏗️ Architecture Design Starting
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

This skill will:
1. Analyze PRD requirements
2. Design DDD-based fullstack architecture
3. Select technology stack (or use your specified stack)
4. Create detailed implementation plan
5. Generate implementation checklist
6. Request your approval on key decisions

Estimated time: 15-25 minutes

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Step 2: Check User-Specified Stack

If user provided `--stack`:
```
📦 Using specified technology stack:
   - {tech1}
   - {tech2}
   - {tech3}

These will be prioritized in architecture design.
```

If not:
```
📦 Technology stack will be selected based on PRD requirements.
```

### Step 3: Create Directory Structure

```bash
mkdir -p docs/design docs/implementation shared/types
```

### Step 4: Launch Fullstack DDD Architect Agent

Invoke `fullstack-ddd-architect` agent:

**Task for Agent**:
```
Design a complete fullstack DDD architecture based on the PRD.

Input files:
- docs/requirements/PRD.md
- docs/requirements/USER_SCENARIOS.md
{if --stack provided: - User-specified stack: {stack_list}}

Instructions:

1. TECHNOLOGY STACK SELECTION
   {if --stack:
   - Use the user-specified technologies: {stack_list}
   - Verify they're appropriate for the requirements
   - Document why they're suitable
   }
   {if not --stack:
   - Analyze PRD requirements
   - Choose appropriate technologies:
     * Database: PostgreSQL, MongoDB, or MySQL
     * Caching: Redis, Memcached, or none
     * ORM: SQLAlchemy (backend), Prisma (frontend if needed)
     * State management: React Query + Zustand/Jotai/Context
     * Message queue (if needed): RabbitMQ, Kafka, or none
   - Document selection rationale
   }

2. DDD ARCHITECTURE DESIGN
   - Identify bounded contexts from PRD
   - Define aggregates, entities, value objects for each context
   - Define repository interfaces
   - Define domain services
   - Design context map (relationships between contexts)
   - Plan domain events (if needed)

3. FULLSTACK LAYER DESIGN
   Backend (FastAPI):
   - API layer structure (endpoints)
   - Application layer (use cases)
   - Domain layer (DDD models)
   - Infrastructure layer (repositories, DB, external services)

   Frontend (Next.js):
   - App Router structure (pages, layouts)
   - Component organization (ui, features, layouts)
   - API client structure
   - State management approach

   Shared:
   - API contract types (shared/types/)

4. IMPLEMENTATION PLAN
   Create docs/implementation/PLAN.md with:
   - Technology stack decision table
   - Architecture overview
   - Bounded contexts and aggregates
   - Detailed module breakdown by phase:
     * Phase 0: Project setup
     * Phase 1: Authentication & user management
     * Phase 2+: Feature domains (from PRD)

   For EACH module:
   - Module name and ID (e.g., "Module 1.1: User Domain Model")
   - Type: Frontend, Backend, or Shared
   - Dependencies: Which modules must complete first
   - Parallel execution: Can it run in parallel with others?
   - Detailed task list
   - Deliverables (files to create)

   Include dependency graph showing parallelizable modules

5. IMPLEMENTATION CHECKLIST
   Create docs/implementation/CHECKLIST.md mapping:
   - Each PRD requirement (FR-XXX) to implementation tasks
   - Each NFR to validation criteria
   - All deliverables

6. API SCHEMAS
   Create initial shared/types/ TypeScript definitions:
   - User types
   - Auth types
   - [Other domain types from PRD]

Refer to your built-in DDD expertise and architecture templates.

Output files:
- docs/design/ARCHITECTURE.md
- docs/implementation/PLAN.md
- docs/implementation/CHECKLIST.md
- shared/types/*.ts (initial schemas)
```

Display progress:
```
⏳ Designing architecture...
   - Analyzing PRD requirements
   - Selecting technology stack
   - Modeling domain with DDD
   - Planning implementation phases
   - Creating module breakdown
```

### Step 5: Present Technology Stack Decision

Once agent completes stack selection, present to user for approval:

```
📦 Technology Stack Recommendation
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Fixed Stack:
- Frontend: Next.js 14+, TypeScript, Tailwind CSS, shadcn/ui
- Backend: FastAPI, Python 3.11+
- Deployment: Docker Compose

Selected Stack:
- Database: PostgreSQL 15
  Reason: PRD requires complex queries (filtering, sorting,
  pagination) and relational data (users → posts → comments)

- Caching: Redis 7
  Reason: PRD mentions high traffic and real-time features;
  Redis provides session storage and pub/sub

- ORM: SQLAlchemy (backend), Prisma (frontend if needed)

- State Management: React Query (server state) + Zustand (UI state)
  Reason: Separation of concerns; React Query for API data,
  Zustand for lightweight global UI state

- Message Queue: None (deferred)
  Reason: No background job requirements in MVP

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Alternative Options Considered:
- MongoDB: Rejected because data is highly relational
- Redis only (no PostgreSQL): Rejected because need persistent storage
- Redux Toolkit: Rejected in favor of simpler Zustand

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❓ Does this technology stack make sense for your project?

Type "yes" to approve, or suggest alternatives.
```

Wait for user response:
- If approved: Continue
- If alternatives suggested: Discuss trade-offs, update architecture

### Step 6: Present Architecture Overview

Present high-level architecture:

```
🏗️ Architecture Overview
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Bounded Contexts:
1. Authentication: User login, registration, JWT
2. User Management: Profiles, roles, permissions
3. Posts: Create, read, update, delete posts
4. Comments: Comment on posts

Context Map:
- Authentication → User Management (upstream)
- User Management → Posts (user owns posts)
- Posts → Comments (post has comments)

Key Aggregates:
- User (root: User entity)
- Post (root: Post entity, contains Comment entities)

Backend Layer Structure:
- API layer (FastAPI routers)
- Application layer (use cases)
- Domain layer (DDD models)
- Infrastructure layer (repositories, DB)

Frontend Structure:
- App Router (Next.js pages)
- Features (domain-specific components)
- UI (shadcn/ui components)
- API client (API calls)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Full details in: docs/design/ARCHITECTURE.md

❓ Does this architecture direction make sense?

Review the file and provide feedback or approve.
```

### Step 7: Present Implementation Plan

Show implementation plan summary:

```
📋 Implementation Plan Summary
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Total Modules: 28
Phases: 4

Phase 0: Project Setup (4 modules)
- Frontend: Next.js + Tailwind + shadcn/ui
- Backend: FastAPI + SQLAlchemy
- Shared: API type definitions
- Infrastructure: PostgreSQL + Redis

Phase 1: Authentication & User Management (9 modules)
- Backend modules: 5 (User domain, repository, use cases, API)
- Frontend modules: 4 (Login/register forms, auth state, pages)
- Parallelizable: 6 modules can run in parallel

Phase 2: Posts Domain (8 modules)
- Backend modules: 4
- Frontend modules: 4
- Parallelizable: 5 modules

Phase 3: Comments Domain (7 modules)
- Backend modules: 3
- Frontend modules: 4
- Parallelizable: 4 modules

Dependency Graph:
Phase 0 → Phase 1 → Phase 2 → Phase 3
Within phases: Multiple modules can run in parallel

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Full details in: docs/implementation/PLAN.md
Checklist in: docs/implementation/CHECKLIST.md

❓ Does this implementation order make sense?

Review and provide feedback.
```

### Step 8: Trade-off Discussion

Present any major trade-offs for user decision:

```
⚖️ Architectural Trade-offs
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. Caching Strategy

   Option A: Redis caching (Recommended)
   - Pros: Fast reads, scales well, supports pub/sub
   - Cons: Additional infrastructure complexity
   - Use when: High traffic expected

   Option B: No caching (Simpler)
   - Pros: Simpler setup, fewer moving parts
   - Cons: Slower performance, more DB load
   - Use when: Low traffic, simplicity preferred

   Current selection: Option A (Redis)
   Reason: PRD mentions high traffic expectations

   ❓ Keep Redis or simplify?

2. Real-time Updates

   Option A: WebSocket (Complex)
   - Pros: True real-time, instant updates
   - Cons: Requires WebSocket server, more complex

   Option B: Polling (Simple)
   - Pros: Simple HTTP, easier to implement
   - Cons: Not instant (30s delay), more requests

   Current selection: Option B (Polling)
   Reason: Simpler for MVP, good enough for most use cases

   ❓ Is polling acceptable, or do you need WebSocket?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Please provide your preferences.
```

Wait for user decisions. Update architecture accordingly.

### Step 9: Validation (GATE 3 Part 1)

Automated validation:

```markdown
## GATE 3: Design Review Checklist

### DDD Principles
- [x] Bounded contexts identified
- [x] Aggregates properly defined
- [x] Repository interfaces in domain layer
- [x] Domain layer has no framework dependencies
- [x] Entities and value objects separated

### Architecture Quality
- [x] Dependencies resolved (clear order)
- [x] Parallel execution opportunities identified
- [x] Scalability considered
- [x] Test strategy included

### Implementation Plan
- [x] All PRD requirements mapped to modules
- [x] Each module has clear deliverables
- [x] Dependencies explicitly stated
- [x] Frontend and backend clearly separated

### Completeness
- [x] Technology stack decided and justified
- [x] ARCHITECTURE.md created
- [x] PLAN.md created
- [x] CHECKLIST.md created
- [x] shared/types/ initialized
```

### Step 10: Final User Approval

Request final approval:

```
✅ Architecture Design Complete
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 Design Summary:
   - Bounded Contexts: 4
   - Total Modules: 28
   - Implementation Phases: 4
   - Technology Stack: Defined and justified

📄 Generated Files:
   ✓ docs/design/ARCHITECTURE.md (DDD architecture)
   ✓ docs/implementation/PLAN.md (detailed plan)
   ✓ docs/implementation/CHECKLIST.md (PRD mapping)
   ✓ shared/types/*.ts (API schemas)

🎯 Key Decisions:
   ✓ Technology stack approved
   ✓ Architecture direction confirmed
   ✓ Implementation order defined
   ✓ Trade-offs decided

🔍 Please review:
   1. Technology stack makes sense
   2. Architecture direction is sound
   3. Implementation order is logical
   4. All trade-offs are acceptable
   5. No questions remain

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❓ Final approval: Is this architecture ready for implementation?

Type "yes" to approve and proceed to implementation phase.
```

Wait for user approval:
- If "yes": Proceed to exit
- If concerns: Address them, update architecture

### Step 11: Exit

Once approved:

```
🎉 GATE 3 PASSED: Architecture Approved
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Next step: Implement the application based on this architecture

Run: /implement

This will:
- Set up frontend and backend projects
- Implement all modules according to PLAN.md
- Track progress with Shrimp Task Manager
- Write unit tests for each module
- Validate against CHECKLIST.md

This is the most time-intensive phase. Grab a coffee! ☕

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Exit Criteria (GATE 3: Design Review)

This skill is complete when:
- [x] Technology stack selected and justified
- [x] DDD architecture designed (bounded contexts, aggregates)
- [x] `docs/design/ARCHITECTURE.md` created
- [x] `docs/implementation/PLAN.md` created with module breakdown
- [x] `docs/implementation/CHECKLIST.md` created
- [x] `shared/types/` initialized with API schemas
- [x] All dependencies identified
- [x] Parallel execution opportunities identified
- [x] Trade-offs discussed and decided
- [x] User approved architecture direction
- [x] User approved technology stack
- [x] User approved implementation order

---

## Agents Used

- **fullstack-ddd-architect** (custom): DDD architecture and implementation planning expert

---

## Error Handling

### Missing PRD
```
❌ Error: PRD not found

Please run /prd-generate first.
```

### User Rejects Stack
```
⚠️ User rejected technology stack

User concerns:
- Prefers MongoDB over PostgreSQL

Updating architecture to use MongoDB...
(Re-running architect agent with new constraint)
```

### Conflicting Requirements
```
❌ Architecture Issue: Conflicting Requirements

FR-005 requires immediate real-time updates (WebSocket)
FR-012 requires simplicity (no complex infrastructure)

These conflict. Please clarify priority:
1. Prioritize real-time (accept complexity)
2. Prioritize simplicity (use polling instead)
3. Revise requirements
```

---

## Tips for Users

1. **Technology Preferences**: If you have strong technology preferences, use `--stack` argument
2. **Trade-offs**: There's no perfect architecture - choose based on your priorities (simplicity vs features)
3. **Iteration**: Architecture can evolve - start simple, add complexity when needed
4. **Trust the Process**: DDD may seem complex initially, but it pays off in maintainability

---

## Related Skills

- **Previous**: `/prd-generate` - PRD generation (must complete first)
- **Next**: `/implement` - Implementation
- **Series**: Part 3 of 6 in Figma-to-App workflow

---

## Notes

- This skill focuses on planning, not implementation
- Architecture documents serve as blueprints for `/implement` skill
- Module-level breakdown enables parallel development by multiple agents
- Checklist ensures traceability from PRD to code
