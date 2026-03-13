# Skill: Figma Import

**Name**: `figma-import`
**Description**: Analyze Figma design and create component mapping documentation
**Category**: Figma-to-App Workflow
**User-invocable**: Yes

---

## Purpose

Analyzes a Figma design file and generates comprehensive documentation mapping Figma components to shadcn/ui components, extracting design tokens, and establishing visual implementation guidelines.

---

## Usage

```
/figma-import <figma-url>
```

**Example**:
```
/figma-import https://www.figma.com/file/abc123/MyApp
```

---

## Pre-conditions (Entry Gate)

Before starting:
- [ ] User provides valid Figma URL
- [ ] Figma MCP server is available and configured
- [ ] Project directory exists (for creating `docs/design/`)

**Note**: This is the first step in the Figma-to-App workflow - no previous steps required.

---

## Execution Flow

### Step 1: Initialize

Display welcome message and confirm Figma URL:

```
🎨 Figma Import Starting
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Figma URL: {figma_url}

This skill will:
1. Analyze all Figma components and screens
2. Map components to shadcn/ui equivalents
3. Extract design tokens (colors, typography, spacing)
4. Generate COMPONENT_MAPPING.md
5. Generate DESIGN_SYSTEM.md

Estimated time: 5-10 minutes
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Step 2: Create Directory Structure

Create necessary directories:
```bash
mkdir -p docs/design
```

### Step 3: Launch Figma Analyzer Agent

Invoke the `figma-analyzer` custom agent with the following task:

**Task for Agent**:
```
Analyze the Figma design at {figma_url} and generate:

1. COMPONENT_MAPPING.md - Complete mapping of every Figma component to shadcn/ui
2. DESIGN_SYSTEM.md - Design tokens and visual system documentation

Instructions:
- Use Figma MCP to read the design file structure
- Identify all components, frames, and screens
- Map each Figma component to the most appropriate shadcn/ui component
- For components without direct shadcn/ui equivalent, specify "Custom" and describe implementation
- Extract all design tokens:
  - Colors (primary, secondary, semantic, neutral)
  - Typography (font families, sizes, weights, line heights)
  - Spacing system (padding, margin, gap values)
  - Border radius values
  - Shadow/elevation system
- Document responsive breakpoints if visible in Figma
- Assign implementation priority based on dependencies

Output files:
- docs/design/COMPONENT_MAPPING.md
- docs/design/DESIGN_SYSTEM.md

Refer to your built-in expertise for proper documentation structure.
```

**Agent invocation**:
```
Use the Task tool with:
- subagent_type: "figma-analyzer" (custom agent)
- prompt: [task above]
- description: "Analyze Figma design"
```

### Step 4: Monitor Progress

While agent works, display progress indicator:
```
⏳ Analyzing Figma design...
   - Reading Figma file structure
   - Identifying components
   - Mapping to shadcn/ui
   - Extracting design tokens
```

### Step 5: Validate Outputs

Once agent completes, verify outputs exist:

```bash
# Check files exist
ls docs/design/COMPONENT_MAPPING.md
ls docs/design/DESIGN_SYSTEM.md
```

Read both files to confirm content quality:
- COMPONENT_MAPPING.md contains component inventory and mappings
- DESIGN_SYSTEM.md contains color palette, typography, spacing

### Step 6: Verification (GATE 1: Figma Analysis)

Run automated validation checklist:

```markdown
## GATE 1: Figma Analysis Validation

### Automated Checks
- [x] COMPONENT_MAPPING.md exists
- [x] DESIGN_SYSTEM.md exists
- [x] All Figma components are inventoried
- [x] Each component has shadcn/ui mapping or "Custom" designation
- [x] Color palette extracted (primary, secondary, semantic)
- [x] Typography system documented
- [x] Spacing system documented
- [x] Implementation priority assigned

### Manual Verification Required
- [ ] Component mappings are logical and accurate
- [ ] Custom components are well-specified
- [ ] Design tokens are complete (no missing colors/fonts)
- [ ] No obvious components are missed
```

Display validation results to user.

### Step 7: User Approval

Present summary and request approval:

```
✅ Figma Analysis Complete
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 Analysis Summary:
   - Total Figma Components: {count}
   - Mapped to shadcn/ui: {mapped_count}
   - Custom Components: {custom_count}
   - Design Tokens Extracted: {token_count}

📄 Generated Files:
   ✓ docs/design/COMPONENT_MAPPING.md
   ✓ docs/design/DESIGN_SYSTEM.md

🔍 Please review the generated files:
   1. Open docs/design/COMPONENT_MAPPING.md
   2. Verify all components are correctly mapped
   3. Open docs/design/DESIGN_SYSTEM.md
   4. Verify design tokens match your Figma design

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❓ Does this analysis look correct? Ready to proceed to PRD generation?

Type "yes" to approve and continue, or provide feedback for revisions.
```

Wait for user response:
- If "yes" or affirmative: Proceed to exit
- If feedback provided: Pass to figma-analyzer agent for revisions, re-validate
- If "no": Ask what needs to be corrected

### Step 8: Exit

Once approved, display completion message:

```
🎉 GATE 1 PASSED: Figma Analysis Approved
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Next step: Generate PRD from this analysis

Run: /prd-generate

This will:
- Extract requirements from the Figma design
- Conduct domain expert interview with you
- Create comprehensive PRD and user scenarios

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Exit Criteria (GATE 1: Figma Analysis)

This skill is complete when:
- [x] `docs/design/COMPONENT_MAPPING.md` created
- [x] `docs/design/DESIGN_SYSTEM.md` created
- [x] All Figma components mapped to shadcn/ui or marked as "Custom"
- [x] Design tokens extracted (colors, typography, spacing, etc.)
- [x] Implementation priority assigned
- [x] User has reviewed and approved the analysis

---

## Agents Used

- **figma-analyzer** (custom): Figma analysis and shadcn/ui mapping expert

---

## Error Handling

### Figma MCP Not Available
```
❌ Error: Figma MCP server not available

Please ensure the Figma MCP server is configured and running.
Check your MCP settings and try again.
```

### Invalid Figma URL
```
❌ Error: Cannot access Figma file

Possible issues:
- Invalid Figma URL
- File is private (check sharing settings)
- Figma API token not configured

Please verify the URL and try again.
```

### Incomplete Analysis
```
⚠️ Warning: Analysis may be incomplete

The following issues were detected:
- Missing color tokens
- No spacing system defined

Would you like to:
1. Proceed anyway (you can add tokens manually)
2. Retry analysis
3. Provide additional Figma context
```

---

## Example Output Files

### COMPONENT_MAPPING.md (excerpt)
```markdown
# Figma Component Mapping

## Overview
Total Components: 24
Screens: 8
shadcn/ui Mapped: 18
Custom Components: 6

## Component Inventory

### Navigation Components
- **Header** → Custom layout with shadcn/ui Button
- **Sidebar** → Custom layout with shadcn/ui NavigationMenu
- **Breadcrumb** → shadcn/ui Breadcrumb

### Form Components
- **Login Form** → shadcn/ui Form + Input + Button
- **Register Form** → shadcn/ui Form + Input + Button
- **Post Editor** → Custom rich text editor + shadcn/ui Textarea

[...]
```

### DESIGN_SYSTEM.md (excerpt)
```markdown
# Design System

## Color Palette

### Primary Colors
- Primary 500: #3B82F6 (Blue)
- Primary 600: #2563EB
- Primary 700: #1D4ED8

### Semantic Colors
- Success: #10B981
- Error: #EF4444
- Warning: #F59E0B

## Typography
- Font Family: Inter, sans-serif
- Sizes: 12px, 14px, 16px, 20px, 24px, 32px
- Weights: 400 (normal), 500 (medium), 600 (semibold), 700 (bold)

[...]
```

---

## Tips for Users

1. **Figma Preparation**: Before running this skill, ensure your Figma file is organized with named components and consistent styles
2. **Access**: Make sure the Figma file is shared with the appropriate permissions
3. **Review Carefully**: The generated mappings are the foundation for implementation - verify them thoroughly
4. **Iterate**: If mappings are incorrect, provide specific feedback and re-run

---

## Related Skills

- **Next**: `/prd-generate` - Generate PRD from Figma analysis
- **Series**: Part 1 of 6 in Figma-to-App workflow

---

## Notes

- This skill does NOT modify the Figma file - it only reads and analyzes
- Design tokens can be manually edited after generation if needed
- Custom components will require manual implementation planning in later stages
- The generated documentation serves as the contract between design and implementation
