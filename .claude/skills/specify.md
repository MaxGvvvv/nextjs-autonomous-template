# /specify - Semi-Autonomous Feature Development (Mode 1)

## Description
Creates specification, plan, and tasks for a feature, then awaits your approval before autonomous execution.

## Usage
```
/specify "feature description"
```

## Workflow

### Phase 1: Planning (Automatic)
1. Launch Specifier agent
   - Creates detailed `spec.md` with requirements
   - Defines acceptance criteria

2. Launch Planner agent
   - Reads `spec.md`
   - Creates `plan.md` with implementation strategy
   - Identifies risks and dependencies

3. Launch Task Generator agent
   - Reads `spec.md` + `plan.md`
   - Creates `tasks.md` with all work items
   - Assigns difficulty tiers (L1/L2/L3)
   - Sets task dependencies

### Phase 2: User Approval (Manual Checkpoint)
Present plan summary to user:
- Total tasks
- Estimated time
- Estimated cost
- Risk factors
- Files to be modified

User chooses:
- **Execute**: Proceed to Phase 3
- **Edit Plan**: User modifies plan, then execute
- **Cancel**: Abort workflow

### Phase 3: Execution (Automatic)
4. Launch Orchestrator agent
   - Reads `tasks.md`
   - Assigns tasks to appropriate tier agents (L1/L2/L3)
   - Launches agents in parallel where safe (max 2 parallel)
   - Monitors progress
   - Handles failures (retry with higher tier or break into subtasks)

5. Live progress dashboard shown to user

### Phase 4: Validation (Automatic)
6. Launch Validator agent
   - Runs full test suite (`npm test`)
   - Type checks (`npx tsc --noEmit`)
   - Lints code (`npm run lint`)
   - Verifies spec acceptance criteria met

7. If validation fails:
   - Launch Gap Analyzer agent
   - Creates new tasks to fix issues
   - Returns to Orchestrator (Phase 3)
   - Repeats until validation passes

### Phase 5: Review (Automatic)
8. Launch Reviewer agent
   - Comprehensive code review
   - Security audit
   - Performance check
   - Documentation review
   - Generates `review-report.md`

### Phase 6: Documentation (Automatic)
9. Launch Documenter agent
   - Updates `.claude/memory/` with learnings
   - Generates structured commit message
   - Updates architecture docs if needed

### Phase 7: Final User Review (Manual Checkpoint)
Present results to user:
- Summary of changes
- Test results
- Review report
- Cost and time stats

User chooses:
- **Approve & Commit**: Create commit with generated message
- **Request Changes**: Specify what needs fixing, returns to Phase 3
- **Discard**: Rollback all changes

## Safety Limits
```json
{
  "maxIterations": 20,
  "maxCost": 10.00,
  "maxTime": 30,
  "maxParallelAgents": 2,
  "maxTaskRetries": 3
}
```

## Circuit Breakers
- Same task fails 3 times → stop and ask user
- No progress for 5 iterations → stop
- Budget hits 75% → warn user
- Budget hits 100% → stop

## Rollback Safety
All work happens in feature branch:
```bash
git checkout -b feature/{slug}-autonomous
```

User can discard at any time:
```bash
git checkout main
git branch -D feature/{slug}-autonomous
```

## Success Criteria
- All tasks completed
- All tests passing
- Type check passing
- Lint check passing
- Spec acceptance criteria met
- No security issues
- User approves final review

## Example
```
User: /specify "Add email verification with OTP codes to user registration"

[Phase 1: Planning - 3 minutes]
✓ spec.md created (5 requirements, 3 acceptance criteria)
✓ plan.md created (database + service + API + UI approach)
✓ tasks.md created (18 tasks)

┌─────────────────────────────────────────────────────┐
│ Ready to Execute                                    │
├─────────────────────────────────────────────────────┤
│ Tasks: 18 (3 L1, 12 L2, 3 L3)                       │
│ Estimated: 25-35 minutes                            │
│ Estimated cost: $5-8                                │
│                                                      │
│ Changes:                                             │
│ - Schema: Add emailVerified, otpCode, otpExpiry     │
│ - New files: 5                                      │
│ - Modified files: 3                                 │
│ - Tests: 15 new tests                               │
│                                                      │
│ Risks:                                              │
│ ⚠️  Database migration (adds nullable fields)       │
│                                                      │
│ [Execute] [Edit Plan] [Cancel]                      │
└─────────────────────────────────────────────────────┘

User: [Execute]

[Phase 3: Execution - 28 minutes]
[Progress dashboard shown live...]

[Phase 4: Validation - 2 minutes]
✓ All tests passing (30/30)
✓ Type check passed
✓ Lint passed
✓ Spec criteria met

[Phase 5: Review - 1 minute]
✓ No security issues
✓ Performance acceptable
✓ Documentation complete

┌─────────────────────────────────────────────────────┐
│ Feature Complete                                    │
├─────────────────────────────────────────────────────┤
│ Summary:                                             │
│ - 18 tasks completed                                │
│ - 5 files created, 3 modified                       │
│ - 15 tests added (100% coverage)                    │
│ - Time: 34 minutes                                  │
│ - Cost: $6.80                                       │
│                                                      │
│ Branch: feature/email-verification-autonomous       │
│                                                      │
│ [Approve & Commit] [Request Changes] [Discard]      │
└─────────────────────────────────────────────────────┘
```
