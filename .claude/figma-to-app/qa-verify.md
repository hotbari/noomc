# Skill: QA Verify

**Name**: `qa-verify`
**Description**: Comprehensive QA verification with E2E tests and browser validation
**Category**: Figma-to-App Workflow
**User-invocable**: Yes

---

## Purpose

Performs comprehensive quality assurance including E2E test implementation, Agent Browser MCP validation, PRD requirement verification, and code review. Ensures the application meets all specifications before deployment.

---

## Usage

```
/qa-verify
```

**Prerequisites**: Must have completed `/implement` first.

---

## Pre-conditions (Entry Gate)

Before starting:
- [x] GATE 4 passed: Implementation complete
- [x] Frontend and backend code implemented
- [x] All unit tests passing
- [x] Integration smoke tests passing
- [ ] Application is running (frontend + backend)

---

## Execution Flow

### Step 1: Initialize

Display welcome message:

```
🧪 QA Verification Starting
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

This skill will comprehensively verify the application:
1. Write and run E2E tests (Playwright)
2. Validate user flows with Agent Browser MCP
3. Verify all PRD requirements
4. Perform code review (patterns, tests, security)
5. Generate QA report

Estimated time: 30-60 minutes

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Starting QA process...
```

### Step 2: Environment Verification

Ensure application is running:

```bash
# Check if servers are up
curl http://localhost:3000 -I    # Frontend
curl http://localhost:8000/health # Backend
```

If not running:
```
⚠️ Application not running

Starting services:
- Backend: uvicorn app.main:app --reload
- Frontend: npm run dev

Waiting for services to be ready...

✅ Services ready
   - Frontend: http://localhost:3000
   - Backend: http://localhost:8000
```

### Step 3: E2E Test Implementation

Launch `qa-specialist` agent to write E2E tests:

**Task for Agent**:
```
Write comprehensive E2E tests using Playwright based on USER_SCENARIOS.md

Reference files:
- docs/requirements/USER_SCENARIOS.md (all scenarios to test)
- docs/requirements/PRD.md (requirements)
- docs/design/COMPONENT_MAPPING.md (UI elements)

Instructions:

1. Set up Playwright:
   ```bash
   cd frontend
   npm install -D @playwright/test
   npx playwright install
   ```

2. Create E2E test files for each scenario in USER_SCENARIOS.md:
   - tests/e2e/auth.spec.ts (login, registration, logout)
   - tests/e2e/posts.spec.ts (create, read, update, delete posts)
   - tests/e2e/comments.spec.ts (add comments)
   - tests/e2e/[other-scenarios].spec.ts

3. For EACH scenario, write tests for:
   - Happy path (normal flow)
   - Alternative flows (edge cases)
   - Error flows (validation errors, API failures)

4. Use Page Object Model for maintainability

5. Include:
   - Form validation tests
   - API integration tests
   - Navigation tests
   - Error handling tests
   - Empty state tests

6. Run all tests and ensure they pass

Deliverables:
- tests/e2e/*.spec.ts (all E2E tests)
- tests/e2e/pages/*.ts (Page Objects)
- playwright.config.ts
- All tests passing

Validation:
- npx playwright test passes
- All USER_SCENARIOS covered
```

Display progress:
```
⏳ Writing E2E tests...
   - Analyzing user scenarios
   - Creating test files
   - Implementing Page Objects
   - Running tests
```

Monitor agent progress and display results:
```
✅ E2E Tests Written

   Test Suites: 5
   Total Tests: 32
   Passing: 30
   Failing: 2

   Failures:
   ❌ tests/e2e/posts.spec.ts:56 - Delete post redirects incorrectly
   ❌ tests/e2e/auth.spec.ts:89 - Password reset flow broken

   Debugging failures...
```

### Step 4: Debug and Fix Test Failures

For each failing test:

1. **Analyze failure**:
   - Read test code
   - Read error message
   - Check screenshots (Playwright captures automatically)

2. **Compare with PRD**:
   - What does PRD say should happen?
   - Is test wrong, or is implementation wrong?

3. **Fix** (either test or implementation):
   - If implementation bug: Update code, re-run test
   - If test bug: Update test

4. **Re-validate**:
   - Re-run all tests
   - Ensure fix doesn't break other tests

Example fix process:
```
🔍 Debugging: Delete post redirect failure

PRD (FR-008): "After deleting a post, user should be redirected to dashboard"
Implementation: Currently redirects to post detail page (bug)

Action: Updating frontend/src/components/posts/DeletePostButton.tsx
        Line 23: router.push('/dashboard') instead of router.push(`/posts/${postId}`)

Re-running test...

✅ Test now passing
```

Repeat until all tests pass:
```
✅ All E2E Tests Passing

   Test Suites: 5
   Total Tests: 32
   Passing: 32
   Failing: 0

   Execution time: 2m 34s
```

### Step 5: Agent Browser MCP Validation

Use Agent Browser MCP to manually validate critical flows:

**Task for Agent**:
```
Use Agent Browser MCP to validate the application's critical user flows
and verify visual fidelity against Figma design.

Critical Flows to Test:

1. User Registration Flow
   - Navigate to http://localhost:3000/register
   - Fill registration form
   - Submit and verify redirect to dashboard
   - Verify user data displayed correctly
   - Take screenshot

2. User Login Flow
   - Navigate to http://localhost:3000/login
   - Fill login form
   - Submit and verify redirect
   - Take screenshot

3. Create Post Flow
   - Navigate to dashboard
   - Click "New Post" button
   - Fill post form (title, content)
   - Submit and verify post created
   - Verify post appears in list
   - Take screenshot

4. Visual Fidelity Check
   - Compare screenshots with Figma design
   - Verify colors match DESIGN_SYSTEM.md
   - Verify spacing matches
   - Verify typography matches
   - Document any discrepancies

5. Responsive Design Check
   - Resize browser to mobile (375px)
   - Verify layout adapts correctly
   - Resize to tablet (768px)
   - Resize to desktop (1024px)
   - Take screenshots at each size

6. Error Handling Check
   - Submit forms with invalid data
   - Verify error messages display correctly
   - Verify error styling matches design

Report findings:
- All flows working? Yes/No
- Visual discrepancies found? List them
- Responsive design working? Yes/No
- Error handling correct? Yes/No
```

Display progress:
```
⏳ Agent Browser MCP Validation in progress...
   - Testing user registration flow
   - Testing user login flow
   - Testing create post flow
   - Checking visual fidelity
   - Testing responsive design
```

Review agent findings:
```
📊 Agent Browser MCP Results
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✅ User Flows:
   ✓ Registration flow: Working
   ✓ Login flow: Working
   ✓ Create post flow: Working
   ✓ Delete post flow: Working (after fix)

⚠️ Visual Fidelity:
   ✓ Colors match Figma
   ✓ Typography matches Figma
   ✗ Header spacing: 16px instead of 24px (DESIGN_SYSTEM.md)
   ✗ Button border radius: 8px instead of 6px

✅ Responsive Design:
   ✓ Mobile (375px): Layout adapts correctly
   ✓ Tablet (768px): Layout adapts correctly
   ✓ Desktop (1024px+): Layout correct

✅ Error Handling:
   ✓ Form validation errors display correctly
   ✓ API errors show user-friendly messages

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Action needed: Fix visual discrepancies
```

### Step 6: Fix Visual Discrepancies

If Agent Browser MCP found visual issues:

```
🎨 Fixing visual discrepancies...

Issue 1: Header spacing (16px → 24px)
   File: frontend/src/components/layouts/Header.tsx
   Change: className="p-4" → className="p-6"

Issue 2: Button border radius (8px → 6px)
   File: frontend/tailwind.config.ts
   Change: borderRadius.DEFAULT = "0.5rem" → "0.375rem"

Re-validating with Agent Browser MCP...

✅ Visual discrepancies fixed
```

### Step 7: PRD Requirements Validation

Validate against `docs/implementation/CHECKLIST.md`:

**Task for Agent**:
```
Go through CHECKLIST.md item by item and verify each requirement is implemented.

Process:
1. Read docs/implementation/CHECKLIST.md
2. For each requirement (FR-XXX):
   - Test the feature manually or verify E2E test exists
   - Check implementation exists in code
   - Mark as validated or note missing

3. For non-functional requirements:
   - Performance: Run Lighthouse tests
   - Security: Verify authentication, authorization
   - Accessibility: Run axe accessibility scanner

4. Generate validation report with:
   - Total requirements
   - Validated requirements
   - Missing requirements (if any)
   - Non-functional requirement status

Output: Updated CHECKLIST.md with validation status
```

Display progress:
```
⏳ Validating PRD requirements...
   - Checking functional requirements (45 total)
   - Checking non-functional requirements (8 total)
   - Running performance tests
   - Running accessibility tests
```

Results:
```
📋 PRD Validation Results
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Functional Requirements:
✅ Validated: 43/45
⚠️ Partially Implemented: 2/45
❌ Missing: 0/45

Partial implementations:
- FR-015: Email notifications (deferred to Phase 2)
- FR-022: Export data (deferred to Phase 2)

Non-Functional Requirements:
✅ Performance: All targets met
   - Page load: 1.2s (target: < 2s)
   - API response: 280ms p95 (target: < 500ms)

✅ Security: All requirements met
   - Authentication: JWT working
   - Authorization: Role-based access working
   - Input validation: All endpoints validated

✅ Accessibility: WCAG 2.1 Level AA
   - axe scanner: 0 violations
   - Keyboard navigation: Working
   - Screen reader: All forms labeled

✅ Browser Compatibility:
   - Chrome: Passing
   - Firefox: Passing
   - Safari: Passing

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Overall: 96% requirements validated
```

### Step 8: Code Review

Launch `qa-specialist` agent for code review:

**Task for Agent**:
```
Perform comprehensive code review of frontend and backend code.

Review Criteria:

Backend (FastAPI):
1. Error Handling
   - All endpoints have try/catch
   - Proper HTTP status codes returned
   - User-friendly error messages

2. Testing
   - Unit tests exist for all use cases
   - Integration tests for all API endpoints
   - Test coverage > 80%

3. Logging
   - Important actions logged (registration, login, errors)
   - Sensitive data not logged (passwords, tokens)

4. Security
   - No hardcoded secrets
   - Passwords hashed (bcrypt)
   - JWT tokens validated
   - SQL injection protection (parameterized queries)

5. DDD Patterns
   - Business logic in domain layer
   - Repositories follow interface
   - Use cases are thin orchestrators

6. Code Quality
   - Type hints used (mypy passes)
   - Linting clean (ruff)
   - No code duplication

Frontend (Next.js):
1. Error Handling
   - API errors displayed to users
   - Form validation errors shown
   - Network errors handled gracefully

2. Loading States
   - Loading indicators during API calls
   - Skeleton screens for data loading

3. Empty States
   - Handled when no data (e.g., no posts yet)

4. TypeScript
   - No 'any' types
   - Strict mode enabled
   - Shared types used

5. Accessibility
   - Semantic HTML
   - ARIA labels on custom components
   - Keyboard navigation works

6. Performance
   - No unnecessary re-renders
   - Lazy loading where appropriate
   - Images optimized

Generate review report with:
- Issues found (categorized by severity: Critical, High, Medium, Low)
- Recommendations
- Overall code quality score

Output: docs/qa/CODE_REVIEW.md
```

Display progress:
```
⏳ Code review in progress...
   - Reviewing backend code
   - Reviewing frontend code
   - Checking patterns and practices
```

Review results:
```
📝 Code Review Results
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Overall Code Quality: 8.5/10

Issues Found:
❌ Critical (0):
   None

⚠️ High (2):
   1. Backend: Missing rate limiting on auth endpoints
      Impact: Vulnerable to brute force attacks
      Fix: Add rate limiter middleware

   2. Frontend: API keys exposed in client code
      Impact: Security risk
      Fix: Move to environment variables

⚠️ Medium (5):
   1. Backend: Some database queries not indexed
   2. Frontend: Large bundle size (3.2MB)
   3. Backend: Inconsistent error messages
   4. Frontend: Missing loading states on 3 pages
   5. Backend: Test coverage 78% (target: 80%)

ℹ️ Low (8):
   [Minor code style issues, non-critical improvements]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Action: Fix high-priority issues before deployment

Full report: docs/qa/CODE_REVIEW.md
```

### Step 9: Fix Critical & High Issues

Address high-priority issues found in code review:

```
🔧 Fixing high-priority issues...

Issue 1: Adding rate limiting to auth endpoints
   File: backend/app/api/middleware/rate_limit.py
   Adding: Slowapi rate limiter (5 requests/minute)

Issue 2: Removing exposed API keys
   File: frontend/src/lib/api/client.ts
   Moving: API_URL to environment variable

Re-validating security...

✅ Issues fixed
```

### Step 10: Generate TEST_SCENARIOS.md

Create comprehensive test scenario documentation:

```
📄 Generating TEST_SCENARIOS.md...
```

**Content**:
```markdown
# Test Scenarios & Results

## E2E Test Results
- Total Tests: 32
- Passing: 32
- Failing: 0
- Execution Time: 2m 34s

## Browser Validation Results
- User Flows: All working
- Visual Fidelity: Match Figma design
- Responsive Design: Working on all breakpoints
- Error Handling: Working correctly

## PRD Validation Results
- Functional Requirements: 43/45 validated (2 deferred)
- Non-Functional Requirements: All met
- Overall: 96% complete

## Code Review Results
- Critical Issues: 0
- High Issues: 2 (fixed)
- Medium Issues: 5 (documented for Phase 2)
- Low Issues: 8

## Performance Test Results
- Page Load Time: 1.2s (target: < 2s) ✅
- API Response Time: 280ms p95 (target: < 500ms) ✅
- Lighthouse Score: 92/100 ✅

## Security Test Results
- Authentication: Working ✅
- Authorization: Working ✅
- Input Validation: Working ✅
- Rate Limiting: Implemented ✅

## Accessibility Test Results
- WCAG 2.1 Level AA: Compliant ✅
- Keyboard Navigation: Working ✅
- Screen Reader: Working ✅
- Color Contrast: Passing ✅

## Recommendation
✅ Application is ready for deployment
```

Save to `docs/qa/TEST_SCENARIOS.md`

### Step 11: Final Validation (GATE 5)

Run final validation checklist:

```markdown
## GATE 5: QA Approval Checklist

### E2E Testing
- [x] All E2E tests written
- [x] All E2E tests passing
- [x] All user scenarios covered

### Browser Validation
- [x] Agent Browser MCP testing complete
- [x] All user flows validated
- [x] Visual design matches Figma
- [x] Responsive design working

### PRD Validation
- [x] All functional requirements validated
- [x] All non-functional requirements met
- [x] Deferred items documented

### Code Review
- [x] No critical issues
- [x] High-priority issues fixed
- [x] Code quality acceptable

### Testing Coverage
- [x] Performance tests passing
- [x] Security tests passing
- [x] Accessibility tests passing
- [x] Browser compatibility verified

### Documentation
- [x] TEST_SCENARIOS.md generated
- [x] CODE_REVIEW.md generated
- [x] All issues documented
```

### Step 12: User Approval

Present final QA summary:

```
🎉 QA Verification Complete!
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 QA Summary:

✅ E2E Tests: 32/32 passing
✅ User Flows: All validated (Agent Browser MCP)
✅ PRD Requirements: 96% validated (2 deferred to Phase 2)
✅ Code Review: No critical issues
✅ Performance: All targets met
✅ Security: All requirements met
✅ Accessibility: WCAG 2.1 AA compliant

📄 Generated Reports:
   ✓ docs/qa/TEST_SCENARIOS.md
   ✓ docs/qa/CODE_REVIEW.md

🐛 Issues:
   - Critical: 0
   - High: 0 (all fixed)
   - Medium: 5 (documented for Phase 2)
   - Low: 8 (documented)

🎯 Status: READY FOR DEPLOYMENT ✅

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❓ Approve for deployment?

Review the QA reports and type "yes" to proceed to deployment setup.
```

Wait for user approval.

### Step 13: Exit

Once approved:

```
🎉 GATE 5 PASSED: QA Approved
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Next step: Set up deployment environment

Run: /deploy-setup

This will:
- Create Docker configurations
- Set up docker-compose for full stack
- Configure environment variables
- Generate deployment documentation
- Validate deployment works

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Exit Criteria (GATE 5: QA Approval)

This skill is complete when:
- [x] All E2E tests written and passing
- [x] All user scenarios validated (Agent Browser MCP)
- [x] PRD requirements checked (CHECKLIST.md)
- [x] Visual design matches Figma
- [x] Performance targets met
- [x] Security requirements met
- [x] Accessibility compliant (WCAG 2.1 AA)
- [x] Code review completed
- [x] Critical and high-priority issues fixed
- [x] TEST_SCENARIOS.md generated
- [x] CODE_REVIEW.md generated
- [x] User approved for deployment

---

## Agents Used

- **qa-specialist** (custom): E2E testing, Agent Browser MCP, code review expert

---

## Error Handling

### Application Not Running
```
❌ Error: Application not responding

Please ensure both frontend and backend are running:
- Backend: uvicorn app.main:app --reload
- Frontend: npm run dev

Retry when ready.
```

### E2E Tests Won't Run
```
❌ Error: Playwright not installed

Installing Playwright:
npx playwright install

Retrying...
```

### Critical Bugs Found
```
❌ Critical Bug: Authentication Bypass

Issue: User can access protected routes without login
PRD Reference: FR-002, NFR-002 (Security)
Severity: CRITICAL

Action: Implementation team must fix before deployment.
QA cannot approve until resolved.
```

---

## Tips for Users

1. **Keep App Running**: Ensure frontend and backend stay running during QA
2. **Review Reports**: Read TEST_SCENARIOS.md and CODE_REVIEW.md carefully
3. **Prioritize Fixes**: Critical and high issues must be fixed; medium/low can be deferred
4. **Iterative QA**: QA can be re-run after fixes
5. **Trust the Process**: Comprehensive QA prevents production bugs

---

## Related Skills

- **Previous**: `/implement` - Implementation (must complete first)
- **Next**: `/deploy-setup` - Deployment setup
- **Series**: Part 5 of 6 in Figma-to-App workflow

---

## Notes

- E2E tests become regression tests for future changes
- Agent Browser MCP provides human-like validation
- Code review catches issues automated tests miss
- All issues are documented even if not fixed (for transparency)
- QA report serves as deployment checklist
