# Skill: Implement

**Name**: `implement`
**Description**: Implement fullstack application based on architecture and plan
**Category**: Figma-to-App Workflow
**User-invocable**: Yes

---

## Purpose

Implements the complete fullstack application (Next.js frontend + FastAPI backend) following the detailed implementation plan. Uses Shrimp Task Manager MCP to track progress and coordinate parallel execution of modules.

---

## Usage

```
/implement
```

**Prerequisites**: Must have completed `/architecture-design` first.

---

## Pre-conditions (Entry Gate)

Before starting:
- [x] GATE 3 passed: Architecture approved
- [x] `docs/design/ARCHITECTURE.md` exists
- [x] `docs/implementation/PLAN.md` exists with detailed module breakdown
- [x] `docs/implementation/CHECKLIST.md` exists
- [x] `shared/types/` initialized
- [ ] User understands this is a lengthy process (1-3 hours depending on complexity)

---

## Execution Flow

### Step 1: Initialize

Display welcome message:

```
⚙️ Implementation Starting
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

This skill will implement the complete fullstack application:
- Frontend: Next.js + shadcn/ui
- Backend: FastAPI + DDD
- Tests: Unit tests for all modules
- Integration: Connect frontend ↔ backend

Progress tracking: Shrimp Task Manager MCP

⏱️ Estimated time: 1-3 hours
   (Depends on app complexity and parallelization)

You can monitor progress in real-time via Shrimp.
This process is largely automated but may ask questions.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Starting implementation...
```

### Step 2: Parse Implementation Plan

Read `docs/implementation/PLAN.md` and extract:
- Total number of modules
- Module dependencies
- Parallelizable modules
- Module types (Frontend, Backend, Shared)

Build dependency graph internally.

### Step 3: Set Up Shrimp Task Manager

Initialize Shrimp project and create tasks:

```
⏳ Setting up Shrimp Task Manager...
```

**Shrimp operations**:
1. Create project: "Figma-to-App Implementation"
2. For each phase in PLAN.md:
   - Create phase as a stage
3. For each module in PLAN.md:
   - Create task with:
     - Subject: Module name (e.g., "Module 1.1: User Domain Model")
     - Description: Task list from PLAN.md
     - Type: Frontend, Backend, or Shared (in metadata)
     - Dependencies: `blockedBy` based on PLAN.md dependencies
     - Status: "pending"

Display:
```
✅ Shrimp Task Manager initialized
   - Project created
   - {total_modules} tasks created
   - Dependencies configured
   - {parallelizable_count} tasks can run in parallel
```

### Step 4: Project Setup (Phase 0)

Execute Phase 0 modules sequentially (setup cannot be parallelized):

**Phase 0 Modules**:
1. Frontend setup
2. Backend setup
3. Shared types setup
4. Infrastructure setup (docker-compose with DB, cache)

For each Phase 0 module:

```
⏳ Phase 0: Project Setup
   → Module 0.1: Frontend Setup (Next.js + Tailwind + shadcn/ui)
```

Update Shrimp task to "in_progress"

Execute setup:
- Frontend:
  ```bash
  npx create-next-app@latest frontend --typescript --tailwind --app --no-src
  cd frontend
  npx shadcn-ui@latest init
  # Configure tsconfig for strict mode
  # Install React Hook Form, Zod, React Query
  ```

- Backend:
  ```bash
  mkdir backend
  cd backend
  python -m venv venv
  source venv/bin/activate
  pip install fastapi uvicorn sqlalchemy alembic pydantic-settings python-jose passlib bcrypt
  # Create directory structure (api/, domain/, application/, infrastructure/)
  # Create main.py with FastAPI app
  ```

- Shared types:
  ```bash
  mkdir -p shared/types
  # Create initial TypeScript type files
  ```

- Infrastructure:
  ```bash
  # Create docker-compose.yml with PostgreSQL, Redis
  # Create .env.example
  ```

After each module:
- Run smoke test (e.g., `npm run dev` works for frontend)
- Update Shrimp task to "completed"

```
✅ Module 0.1: Frontend Setup - COMPLETE
```

### Step 5: Implementation Loop (Phases 1-N)

For each remaining phase:

#### 5.1: Identify Next Executable Tasks

Query Shrimp for tasks that are:
- Status: "pending"
- Not blocked (no uncompleted tasks in `blockedBy`)

Example:
```
📋 Phase 1: Authentication & User Management

Next executable tasks:
✓ Module 1.1: User Domain Model (Backend) - Can start
✓ Module 1.2: API Schemas (Shared) - Can start
✓ Module 1.6: Auth UI Components (Frontend) - Can start

Blocked tasks:
⏸ Module 1.3: User Repository - Blocked by 1.1
⏸ Module 1.4: Auth Use Cases - Blocked by 1.1, 1.3
⏸ Module 1.5: Auth API - Blocked by 1.2, 1.4

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

#### 5.2: Launch Parallel Implementer Agents

For all executable tasks, launch appropriate agents IN PARALLEL:

**Backend modules** → Launch `backend-implementer` agent(s)
**Frontend modules** → Launch `frontend-implementer` agent(s)
**Shared modules** → Choose appropriate agent

Maximum parallelism: 3 agents at once (to avoid overwhelming the system)

**Task for Backend Implementer** (example):
```
Implement Module 1.1: User Domain Model

Reference files:
- docs/requirements/PRD.md (for requirements)
- docs/design/ARCHITECTURE.md (for DDD structure)
- docs/implementation/PLAN.md (for this module's details)

Instructions:
1. Read the module specification in PLAN.md
2. Create domain layer files:
   - backend/app/domain/users/models.py (User entity)
   - backend/app/domain/users/value_objects.py (Email, UserId)
   - backend/app/domain/users/repository.py (UserRepository interface)
   - backend/app/domain/users/events.py (UserRegistered event)
3. Follow DDD principles:
   - Entities are mutable with identity
   - Value objects are immutable
   - Repository is interface only (implementation in infrastructure)
4. Write comprehensive unit tests:
   - backend/tests/unit/domain/test_user.py
5. Ensure all tests pass

Deliverables (from PLAN.md):
- backend/app/domain/users/models.py
- backend/app/domain/users/value_objects.py
- backend/app/domain/users/repository.py
- backend/app/domain/users/events.py
- backend/tests/unit/domain/test_user.py

Validation:
- pytest passes
- mypy type checking passes
- No business logic outside domain layer

Report back when complete.
```

**Task for Frontend Implementer** (example):
```
Implement Module 1.6: Auth UI Components

Reference files:
- docs/requirements/PRD.md (for requirements)
- docs/design/COMPONENT_MAPPING.md (for Figma → shadcn/ui mapping)
- docs/design/DESIGN_SYSTEM.md (for colors, spacing, typography)
- docs/implementation/PLAN.md (for this module's details)

Instructions:
1. Read module specification in PLAN.md
2. Install required shadcn/ui components:
   ```
   npx shadcn-ui@latest add button input label card
   ```
3. Create components:
   - frontend/src/components/features/auth/LoginForm.tsx
   - frontend/src/components/features/auth/RegisterForm.tsx
4. Use React Hook Form + Zod for validation
5. Match Figma design exactly (colors, spacing, layout)
6. Write component tests:
   - frontend/tests/components/LoginForm.test.tsx
   - frontend/tests/components/RegisterForm.test.tsx
7. Ensure TypeScript strict mode passes
8. Ensure all tests pass

Deliverables:
- frontend/src/components/features/auth/LoginForm.tsx
- frontend/src/components/features/auth/RegisterForm.tsx
- frontend/src/lib/validation/authSchema.ts (Zod)
- frontend/tests/components/LoginForm.test.tsx
- frontend/tests/components/RegisterForm.test.tsx

Validation:
- tsc --noEmit passes
- npm test passes
- Components visually match Figma

Report back when complete.
```

Launch agents:
```
Launching parallel implementers:
⏳ Backend: Module 1.1 (backend-implementer agent)
⏳ Shared: Module 1.2 (backend-implementer agent)
⏳ Frontend: Module 1.6 (frontend-implementer agent)

Agents running in parallel...
```

#### 5.3: Monitor Agent Progress

Update Shrimp tasks to "in_progress" when agents start.

Display progress indicator:
```
⏳ Implementation in progress...

   [⏳] Module 1.1: User Domain Model
   [⏳] Module 1.2: API Schemas
   [⏳] Module 1.6: Auth UI Components

   Waiting for agents to complete...
```

#### 5.4: Validate Module Completion (MINI-GATE)

When an agent reports completion:

1. **Verify deliverables exist**:
   ```bash
   # Check all files from module's deliverable list exist
   ls backend/app/domain/users/models.py
   ls backend/app/domain/users/value_objects.py
   # ...
   ```

2. **Run module tests**:
   - Backend: `pytest backend/tests/unit/domain/test_user.py`
   - Frontend: `npm test -- LoginForm.test.tsx`

3. **Run type checking**:
   - Backend: `mypy backend/app/domain/users/`
   - Frontend: `tsc --noEmit`

4. **Validation checklist**:
   ```markdown
   ## MINI-GATE: Module 1.1 Validation
   - [x] All deliverables created
   - [x] Unit tests exist
   - [x] Unit tests pass
   - [x] Type checking passes
   - [x] No linting errors
   ```

If all checks pass:
- Update Shrimp task to "completed"
- Display: `✅ Module 1.1: User Domain Model - COMPLETE`

If checks fail:
- Display error
- Ask agent to fix issues
- Re-validate

#### 5.5: Repeat Until Phase Complete

Continue loop:
- Query Shrimp for next executable tasks
- Launch parallel agents
- Validate completions
- Update Shrimp

Until all tasks in phase are "completed"

```
🎉 Phase 1: Authentication & User Management - COMPLETE

   ✅ All 9 modules implemented
   ✅ All tests passing
   ✅ Ready for Phase 2

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Step 6: Integration Validation (GATE 4)

After all modules complete, run integration validation:

```
🔗 Integration Validation (GATE 4)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Running comprehensive validation...
```

**Validation steps**:

1. **Shrimp verification**:
   - Query Shrimp: All tasks "completed"?
   - No blocked tasks remaining?

2. **Frontend validation**:
   ```bash
   cd frontend
   npm run build          # Next.js build
   tsc --noEmit          # TypeScript check
   npm run lint          # ESLint
   npm test              # All unit tests
   ```

3. **Backend validation**:
   ```bash
   cd backend
   pytest                # All unit tests
   mypy app/             # Type checking
   ruff check app/       # Linting
   ```

4. **Integration test**:
   - Start backend: `uvicorn app.main:app`
   - Start frontend: `npm run dev`
   - Verify frontend can reach backend API
   - Test critical flow (e.g., login)

5. **Checklist validation**:
   - Compare `docs/implementation/CHECKLIST.md` against implemented modules
   - Mark completed items

Display results:
```
✅ GATE 4: Integration Validation Results
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Shrimp Status:
✅ All 28 modules completed
✅ No blocked tasks

Frontend:
✅ Build successful
✅ TypeScript: No errors
✅ ESLint: Passing
✅ Unit tests: 45/45 passing

Backend:
✅ Unit tests: 38/38 passing
✅ Type checking: No errors (mypy)
✅ Linting: Passing (ruff)

Integration:
✅ Frontend ↔ Backend communication working
✅ API endpoints responding
✅ Authentication flow working

Checklist:
✅ 42/45 PRD requirements implemented
⚠️ 3 requirements deferred (documented in CHECKLIST.md)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

If any failures:
```
❌ Integration Issues Detected

Issues:
1. Frontend build failed: TypeScript error in LoginForm.tsx:23
2. Backend test failing: test_create_user (database connection)

Fixing issues...
```

Fix issues and re-validate until all pass.

### Step 7: User Notification

```
🎉 Implementation Complete!
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 Implementation Summary:
   - Total Modules: 28
   - Frontend Modules: 12
   - Backend Modules: 14
   - Shared Modules: 2

   - Frontend Tests: 45 passing
   - Backend Tests: 38 passing
   - Total Test Coverage: 87%

📁 Project Structure:
   frontend/    - Next.js application
   backend/     - FastAPI application
   shared/      - Shared TypeScript types
   docs/        - All documentation

🧪 All Tests Passing:
   ✅ Frontend unit tests
   ✅ Backend unit tests
   ✅ TypeScript compilation
   ✅ Linting (ESLint, ruff)
   ✅ Integration smoke tests

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Next step: QA verification and testing

Run: /qa-verify

This will:
- Run E2E tests with Playwright
- Validate with Agent Browser MCP
- Check all PRD requirements
- Perform code review
- Generate QA report

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Exit Criteria (GATE 4: Integration)

This skill is complete when:
- [x] Shrimp: All implementation tasks "completed"
- [x] **Frontend**:
  - [x] All modules implemented
  - [x] All unit tests passing
  - [x] TypeScript compilation successful (tsc)
  - [x] ESLint clean
  - [x] Build successful (npm run build)
- [x] **Backend**:
  - [x] All modules implemented
  - [x] All unit tests passing (pytest)
  - [x] Type checking passing (mypy)
  - [x] Linting passing (ruff)
- [x] **Integration**:
  - [x] Frontend ↔ Backend API communication working
  - [x] Critical user flows tested (login, core feature)
  - [x] No runtime errors
- [x] **Checklist**:
  - [x] CHECKLIST.md items marked as completed

---

## Agents Used

- **frontend-implementer** (custom, multiple instances): Next.js + shadcn/ui implementation
- **backend-implementer** (custom, multiple instances): FastAPI + DDD implementation

---

## Error Handling

### Missing Architecture
```
❌ Error: Implementation plan not found

Please run /architecture-design first.
```

### Test Failure
```
❌ Test Failed: Module 1.4

Error in test_register_user:
AssertionError: Expected email to be unique, but duplicate allowed

Action: Fixing User domain model to enforce unique email constraint...
Re-running tests...

✅ Fixed. Tests now passing.
```

### Integration Failure
```
❌ Integration Test Failed

Frontend cannot connect to backend API.
Error: Connection refused at http://localhost:8000

Diagnosis:
- Backend not running
- CORS misconfigured

Action: Updating CORS settings in backend...

✅ Fixed. Integration now working.
```

### Build Failure
```
❌ Frontend Build Failed

TypeScript Error:
  src/components/auth/LoginForm.tsx:23:15
  Type 'string | undefined' is not assignable to type 'string'

Action: Adding type guard...

✅ Fixed. Build successful.
```

---

## Parallel Execution

This skill maximizes efficiency through parallel execution:

**Example parallelization** (Phase 1):
```
Time 0:00  → Start Module 1.1 (Backend)
             Start Module 1.2 (Shared)
             Start Module 1.6 (Frontend)

Time 0:15  → Module 1.1 complete
             Module 1.2 complete
             Start Module 1.3 (Backend - was blocked by 1.1)

Time 0:20  → Module 1.6 complete
             Start Module 1.7 (Frontend - was blocked by 1.2)

Time 0:30  → Module 1.3 complete
             Start Module 1.4 (Backend - was blocked by 1.1, 1.3)

...
```

Instead of sequential (45 minutes), parallel execution reduces to ~20 minutes for Phase 1.

---

## Tips for Users

1. **Monitor Shrimp**: You can watch progress in real-time via Shrimp Task Manager
2. **Be Patient**: Implementation takes time, but it's automated
3. **Interruptions**: If interrupted, can resume (Shrimp tracks state)
4. **Test Failures**: Normal - agents will fix and retry automatically
5. **Quality Over Speed**: Every module is tested before marked complete

---

## Related Skills

- **Previous**: `/architecture-design` - Architecture design (must complete first)
- **Next**: `/qa-verify` - QA and testing
- **Series**: Part 4 of 6 in Figma-to-App workflow

---

## Notes

- This is the longest-running skill (1-3 hours depending on app size)
- Progress is incremental - partial completion is saved
- Shrimp Task Manager provides transparency into progress
- All code follows DDD principles and best practices
- Every module includes unit tests
- Type safety enforced (TypeScript strict, mypy)
