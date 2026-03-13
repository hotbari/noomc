# Skill: PRD Generate

**Name**: `prd-generate`
**Description**: Generate comprehensive PRD from Figma analysis through domain expert interview
**Category**: Figma-to-App Workflow
**User-invocable**: Yes

---

## Purpose

Generates a comprehensive Product Requirements Document (PRD) and user scenarios by reverse-engineering requirements from Figma designs and conducting a structured domain knowledge interview with the user.

---

## Usage

```
/prd-generate
```

**Prerequisites**: Must have completed `/figma-import` first.

---

## Pre-conditions (Entry Gate)

Before starting:
- [x] GATE 1 passed: Figma analysis complete
- [x] `docs/design/COMPONENT_MAPPING.md` exists
- [x] `docs/design/DESIGN_SYSTEM.md` exists
- [ ] User is available for domain expert interview (10-20 minutes)

---

## Execution Flow

### Step 1: Initialize

Display welcome message:

```
📝 PRD Generation Starting
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

This skill will:
1. Analyze Figma components to extract initial requirements
2. Conduct domain expert interview with you
3. Generate comprehensive PRD
4. Generate user scenarios (happy path + edge cases)
5. Validate with Architect agent for technical feasibility

This process requires your active participation.
Estimated time: 15-30 minutes

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Step 2: Create Directory Structure

```bash
mkdir -p docs/requirements
```

### Step 3: Initial Requirements Extraction

Launch `prd-specialist` agent for initial analysis:

**Task for Agent**:
```
Read the Figma component mapping from docs/design/COMPONENT_MAPPING.md and generate an initial PRD draft.

Instructions:
1. Read docs/design/COMPONENT_MAPPING.md to understand UI structure
2. Infer functional requirements from Figma components:
   - Every button/link → an action requirement
   - Every form → data collection requirement
   - Every table/list → data display requirement
   - Every page → a user flow requirement
3. Create initial PRD draft structure in docs/requirements/PRD.md with:
   - Overview section (to be filled with user input)
   - Functional requirements (FR-XXX format) for each inferred feature
   - Placeholder non-functional requirements
   - High-level data model
4. Identify knowledge gaps and prepare questions for domain expert interview
5. Output: Initial PRD draft + list of questions

Do NOT finalize the PRD yet - this is just the initial analysis.
```

Display progress:
```
⏳ Analyzing Figma components for requirements...
   - Extracting features from UI components
   - Preparing domain expert questions
```

### Step 4: Domain Expert Interview

Once initial analysis is complete, begin interactive interview with user.

**Display interview intro**:
```
🎤 Domain Expert Interview
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

I've analyzed your Figma design and identified several features.
Now I need to understand the business logic behind them.

I'll ask you targeted questions about:
- Business rules and validation
- Data relationships and sources
- Error handling and edge cases
- Security and permissions
- Performance expectations

Please answer as specifically as possible. If you're unsure, we can
discuss options.

Let's begin!
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Interview process**:

Use the `prd-specialist` agent in interactive mode to conduct the interview. The agent will ask questions based on its expertise (refer to prd-specialist.md for question categories):

Example question flow:
1. **Business Logic Questions**
   - "I see a 'Create Post' button. What should happen when a user clicks it?"
   - "What validations are needed for the post title and content?"
   - "Can users edit posts after publishing? If so, what are the rules?"

2. **Data Questions**
   - "Where does the post data come from? User input only, or also from external sources?"
   - "Should posts have categories or tags?"
   - "What are the constraints? (Max title length, content length, etc.)"

3. **Edge Case Questions**
   - "What happens if a user tries to create a post without a title?"
   - "What if two users edit the same post simultaneously?"
   - "What if the backend is unreachable when submitting?"

4. **Performance Questions**
   - "How many posts do you expect users to have?"
   - "Should posts be paginated or load all at once?"
   - "Do you need search or filtering?"

5. **Security Questions**
   - "Who can create posts? Only authenticated users?"
   - "Can users delete other users' posts, or only their own?"
   - "Are there different user roles? (admin, moderator, user)"

**Conduct interview**:
- Ask questions one at a time or in logical groups
- Listen to user answers
- Ask follow-up questions for clarity
- Document answers in PRD

### Step 5: Synthesize PRD

After interview, task the `prd-specialist` agent to finalize the PRD:

**Task for Agent**:
```
Based on the domain expert interview answers, finalize the PRD and user scenarios.

Instructions:
1. Incorporate all user answers into docs/requirements/PRD.md
2. Write comprehensive functional requirements (FR-XXX format) with:
   - User stories
   - Acceptance criteria
   - Business rules
   - Data requirements
   - Error handling
3. Add non-functional requirements (performance, security, scalability)
4. Complete data model section
5. Create docs/requirements/USER_SCENARIOS.md with:
   - All happy path scenarios
   - Alternative flows (edge cases)
   - Error flows
6. Ensure every Figma component has corresponding requirements
7. Ensure no ambiguities remain

Refer to your built-in PRD structure template.

Output files:
- docs/requirements/PRD.md (complete)
- docs/requirements/USER_SCENARIOS.md (complete)
```

Display progress:
```
⏳ Finalizing PRD...
   - Writing functional requirements
   - Creating user scenarios
   - Documenting business rules
```

### Step 6: Architect Validation (GATE 2 Part 1)

Invoke the standard `Architect` agent for technical feasibility review:

**Task for Agent**:
```
Review the PRD at docs/requirements/PRD.md for technical feasibility.

Validate:
1. Are all requirements technically achievable with Next.js + FastAPI stack?
2. Are there any architectural implications not considered?
   - Real-time features → may need WebSocket
   - File uploads → may need S3-compatible storage
   - Complex queries → may need specific database features
3. Are performance requirements realistic?
4. Are there better technical alternatives for any requirements?
5. Are there any conflicts or contradictions in requirements?

Provide feedback as a list of:
- ✅ Approved items
- ⚠️ Concerns or suggestions
- ❌ Technically infeasible items (if any)

If everything is feasible, approve the PRD.
```

Display progress:
```
⏳ Validating technical feasibility with Architect...
```

### Step 7: Address Architect Feedback

If Architect raises concerns:
1. Display concerns to user
2. Discuss options with user
3. Update PRD based on decisions
4. Re-submit to Architect if significant changes made

Example:
```
⚠️ Architect Feedback:

1. Real-time notifications requirement
   - PRD states "users see notifications instantly"
   - This requires WebSocket implementation
   - Adds complexity to infrastructure

   Options:
   a) Keep real-time (WebSocket) - more complex
   b) Use polling (HTTP every 30s) - simpler
   c) Defer to Phase 2 - simplest for MVP

   Which do you prefer?

2. File upload size
   - PRD states "unlimited file size"
   - This is not practical

   Recommendation: Set limit (e.g., 10MB per file)
   Acceptable?
```

Wait for user decisions and update PRD.

### Step 8: Final Validation (GATE 2 Part 2)

Run automated completeness check:

```markdown
## GATE 2: PRD Validation Checklist

### Completeness
- [x] Every Figma screen has corresponding requirements
- [x] Every button/link has defined action
- [x] Every form has validation rules
- [x] Every data display has data source
- [x] All user roles defined
- [x] All permissions specified
- [x] All error states documented
- [x] Non-functional requirements specified

### Consistency
- [x] Terminology consistent throughout
- [x] No conflicting requirements
- [x] Data types consistent

### Clarity
- [x] No vague terms ("about", "some", "might")
- [x] All acronyms defined
- [x] No assumptions left unstated

### Technical Feasibility
- [x] Architect agent approved
- [x] No technically infeasible requirements
```

Display validation results.

### Step 9: User Approval

Present summary and request approval:

```
✅ PRD Generation Complete
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 PRD Summary:
   - Functional Requirements: {count}
   - User Scenarios: {scenario_count}
   - Non-Functional Requirements: {nfr_count}
   - User Roles: {role_count}

📄 Generated Files:
   ✓ docs/requirements/PRD.md
   ✓ docs/requirements/USER_SCENARIOS.md

🎯 Coverage:
   ✓ All Figma components mapped to requirements
   ✓ All user flows documented
   ✓ Architect validated for technical feasibility

🔍 Please review:
   1. Open docs/requirements/PRD.md
   2. Verify all requirements are correct and complete
   3. Open docs/requirements/USER_SCENARIOS.md
   4. Verify all scenarios match your expectations

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❓ Is this PRD complete and accurate? Ready to proceed to architecture design?

Type "yes" to approve, or provide feedback for revisions.
```

Wait for user response:
- If "yes": Proceed to exit
- If feedback: Update PRD, re-validate
- If "no": Ask what needs changes

### Step 10: Exit

Once approved:

```
🎉 GATE 2 PASSED: PRD Validated and Approved
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Next step: Design architecture based on this PRD

Run: /architecture-design

This will:
- Design DDD-based fullstack architecture
- Select technology stack (database, caching, etc.)
- Create detailed implementation plan
- Generate implementation checklist

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Exit Criteria (GATE 2: PRD Validation)

This skill is complete when:
- [x] `docs/requirements/PRD.md` created and complete
- [x] `docs/requirements/USER_SCENARIOS.md` created and complete
- [x] All Figma components have corresponding requirements
- [x] All user scenarios documented (happy + edge + error paths)
- [x] Business logic is unambiguous
- [x] Validation rules are complete
- [x] Error handling specified
- [x] Non-functional requirements defined
- [x] Architect agent confirmed technical feasibility
- [x] User approved the PRD

---

## Agents Used

- **prd-specialist** (custom): PRD writing and domain interview expert
- **Architect** (standard): Technical feasibility validation

---

## Error Handling

### Missing Component Mapping
```
❌ Error: Component mapping not found

Please run /figma-import first to analyze the Figma design.
```

### Incomplete Interview
```
⚠️ Warning: Interview incomplete

Some questions remain unanswered:
- Post validation rules
- User permissions

Would you like to:
1. Continue with assumptions (documented in PRD)
2. Resume interview
```

### Architect Rejects Requirements
```
❌ Architect Feedback: Technically Infeasible

The following requirements cannot be implemented with the
current tech stack:

- FR-015: Real-time collaborative editing
  Issue: Requires operational transformation or CRDT
  Recommendation: Use turn-based editing or defer to Phase 2

Please revise requirements or discuss alternatives.
```

---

## Tips for Users

1. **Be Specific**: The more specific your answers, the better the PRD
2. **Think About Errors**: Consider what should happen when things go wrong
3. **Consider Scale**: Think about how many users, how much data
4. **Security Matters**: Don't forget permissions and authentication
5. **Iterate**: It's okay to revise after seeing the PRD - clarity is key

---

## Related Skills

- **Previous**: `/figma-import` - Figma analysis (must complete first)
- **Next**: `/architecture-design` - Architecture design
- **Series**: Part 2 of 6 in Figma-to-App workflow

---

## Notes

- Interview duration varies based on app complexity (simple: 10 min, complex: 30+ min)
- PRD is the contract for implementation - invest time to get it right
- Architect validation prevents technical surprises later
- You can always return and update the PRD if requirements change
