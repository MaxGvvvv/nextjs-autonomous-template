# /bugfix - Systematic Bug Resolution

## Description
Analyzes bug, creates fix plan, implements solution, and updates memory to prevent recurrence.

## Usage
```
/bugfix "bug description or reproduction steps"
```

## Workflow

### 1. Assessment (Automatic)
Launch Assessor agent:
- Understand the bug
- Locate root cause
- Assess complexity and risk
- Create `assessment.md` + `tasks.md`

### 2. Orchestration (Automatic)
Launch Orchestrator agent:
- Read `tasks.md`
- Assign tasks to appropriate tier agents (L1/L2/L3)
- Launch implementers in parallel where safe

### 3. Implementation (Automatic)
Implementer agents execute:
- Write failing test that reproduces bug
- Implement fix
- Verify test now passes

### 4. Review (Automatic)
Launch Reviewer agent:
- Run full test suite
- Check for regressions
- Verify fix is minimal and correct

### 5. Documentation (Automatic)
Launch Documenter agent:
- Update `.claude/memory/common-bugs.md` with:
  - Symptom
  - Root cause
  - Solution
  - Prevention strategy
- Update `MEMORY.md` with pattern
- Generate structured commit message

### 6. Commit (User Approval)
Show user:
- Bug fix summary
- Tests added
- Memory entry
- Proposed commit message

User approves or requests changes.

## Safety
- All work in feature branch: `bugfix/{slug}`
- Max cost: $5
- Max time: 15 minutes
- If fix unclear after assessment, asks user for clarification

## Example
```
User: /bugfix "User registration fails with 'relation not found' error"

[Assessment - 1 minute]
✓ Bug reproduced
✓ Root cause: Missing `include: { profile: true }` in Prisma query
✓ Complexity: L2 (Medium)
✓ Tasks created: 3

[Orchestration - immediate]
✓ Task assignment:
  - Write failing test (L2 - Sonnet)
  - Fix query (L2 - Sonnet)
  - Update docs (L1 - Haiku)

[Implementation - 4 minutes]
✓ Failing test added
✓ Query fixed with proper include
✓ Documentation updated

[Review - 2 minutes]
✓ All tests passing (including new test)
✓ No regressions
✓ Fix is minimal

[Documentation - 1 minute]
✓ Added to common-bugs.md:

  ### Prisma Missing Relations
  **Symptom**: "Relation not found" errors during operations
  **Root Cause**: Forgot to `include` required relation in query
  **Solution**: Always check schema.prisma for required relations
  **Prevention**: Add integration test for full object creation

✓ Updated MEMORY.md
✓ Commit message generated

┌─────────────────────────────────────────────────────┐
│ Bug Fix Complete                                    │
├─────────────────────────────────────────────────────┤
│ Summary:                                             │
│ - Fixed missing Prisma relation include             │
│ - Added integration test                            │
│ - Updated bug catalog                               │
│                                                      │
│ Files changed: 2                                    │
│ Tests added: 1                                      │
│ Time: 8 minutes                                     │
│ Cost: $1.20                                         │
│                                                      │
│ Commit message:                                     │
│ fix(auth): add missing profile relation in user     │
│ registration                                         │
│                                                      │
│ Fixes registration failure caused by incomplete     │
│ Prisma query.                                        │
│                                                      │
│ Co-Authored-By: Claude Sonnet 4.5                   │
│                                                      │
│ [Approve & Commit] [Request Changes] [Discard]      │
└─────────────────────────────────────────────────────┘
```

## Memory Integration
Every bug fix becomes institutional knowledge:

**Before first bug fix:**
`.claude/memory/common-bugs.md` is empty

**After 10 bug fixes:**
10 entries cataloging symptoms, causes, solutions

**Benefit:**
When bug #11 happens, Assessor reads `common-bugs.md` first and often finds similar issue, leading to faster resolution.

## Agent Tiers
- **L1 (Haiku)**: Typos, config changes, simple logic errors
- **L2 (Sonnet)**: Business logic bugs, API issues, DB queries (default)
- **L3 (Opus)**: Complex race conditions, architectural issues, security vulnerabilities
