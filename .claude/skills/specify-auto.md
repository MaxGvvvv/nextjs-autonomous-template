# /specify-auto - Autonomous Feature Development with Checkpoints (Mode 2)

## Description
Fully autonomous feature development loop with periodic checkpoints for user oversight.

## Usage
```
/specify-auto "feature description" [options]
```

### Options
- `--budget <amount>`: Max cost (default: $10)
- `--max-time <minutes>`: Max time (default: 30)
- `--checkpoint-freq <number>`: Pause every N tasks (default: 5)
- `--no-checkpoints`: Run without pauses (DANGEROUS)

## Workflow

The loop runs **fully automatically** with strategic checkpoints for user control.

### Phase 1: Planning (Automatic)
Same as `/specify`:
1. Specifier → `spec.md`
2. Planner → `plan.md`
3. Task Generator → `tasks.md`

**Checkpoint 1**: Show plan summary
- User can abort, edit plan, or continue
- Default after 10s: continue

### Phase 2: Execution Loop (Automatic)
Orchestrator manages continuous execution:

```
WHILE (tasks remaining AND under limits):
  - Pick next available task (respect dependencies)
  - Assign to appropriate tier agent
  - Execute task
  - Update progress

  IF (tasks completed % checkpoint_freq == 0):
    **Checkpoint**: Show progress, user can abort/continue
    Default after 10s: continue

  IF (task failed 3 times):
    **Checkpoint**: Task stuck, user can:
      - Skip task
      - Retry with higher tier
      - Manual fix
      - Abort
```

### Phase 3: Validation Loop (Automatic)
```
LOOP:
  - Run tests + type check + lint
  - Check spec acceptance criteria

  IF (validation passed):
    BREAK → Continue to Review

  IF (validation failed):
    - Gap Analyzer creates fix tasks
    - Add tasks to queue
    - Continue execution

  IF (validation fails 3 times):
    **Checkpoint**: Validation stuck, user intervention needed
```

### Phase 4: Review & Document (Automatic)
- Reviewer generates report
- Documenter updates memory
- Generate commit message

**Final Checkpoint**: User approves or requests changes

## Checkpoints

### Checkpoint Triggers
1. After planning phase
2. Every N tasks completed (configurable)
3. When task fails 3 times
4. When validation fails 3 times
5. When budget hits 75%
6. Before final commit

### Checkpoint UI
```
┌─────────────────────────────────────────────────────┐
│ 🔔 Checkpoint: Progress Update                      │
├─────────────────────────────────────────────────────┤
│ Progress: ████████████░░░░░░░░ 60% (12/20 tasks)    │
│                                                      │
│ Last 5 tasks:                                       │
│ ✅ Add emailVerified to schema                      │
│ ✅ Create OTP service                               │
│ ✅ Add verification endpoint                        │
│ ✅ Build verification UI                            │
│ ✅ Write integration tests                          │
│                                                      │
│ Stats:                                               │
│ - Time: 18m / 30m                                   │
│ - Cost: $4.20 / $10.00                              │
│                                                      │
│ Next 3 tasks:                                       │
│ - Add rate limiting                                 │
│ - Write E2E tests                                   │
│ - Update documentation                              │
│                                                      │
│ [Continue] [Abort] [View Details]                   │
│                                                      │
│ Auto-continuing in 10 seconds...                    │
└─────────────────────────────────────────────────────┘
```

## Safety Limits
Same as `/specify`, plus:

```json
{
  "checkpointFrequency": 5,
  "autoContinueTimeout": 10,
  "maxValidationRetries": 3,
  "budgetWarningThreshold": 0.75
}
```

## Differences from /specify

| Feature | /specify (Mode 1) | /specify-auto (Mode 2) |
|---------|-------------------|------------------------|
| User approval before execution | Required | Optional (10s timeout) |
| Execution pause frequency | None | Every 5 tasks |
| Validation loop | Manual on failure | Automatic retry |
| Best for | First time using feature | Trusted workflows |
| Speed | Slower (waits for approval) | Faster (auto-continues) |
| Safety | Maximum | High |

## When to Use Mode 2

✅ **Use /specify-auto when:**
- You trust the autonomous system (after using Mode 1 successfully)
- The spec is well-defined and unambiguous
- You're working on familiar patterns
- You want speed over control
- You can monitor progress periodically

❌ **Use /specify (Mode 1) when:**
- First time implementing this type of feature
- Complex architectural changes
- Critical production code
- Learning a new domain
- Vague or exploratory requirements

## Example
```
User: /specify-auto "Add dark mode support" --budget 15 --checkpoint-freq 10

[Planning - 2 minutes]
✓ spec.md created
✓ plan.md created
✓ tasks.md created (25 tasks)

Checkpoint 1: Plan summary shown
Auto-continuing in 10s... [User doesn't interrupt]

[Execution - autonomous]
✓ Task 1/25 complete
✓ Task 2/25 complete
...
✓ Task 10/25 complete

Checkpoint 2: Progress update shown
Progress: 40% (10/25)
Cost: $3.50 / $15.00
Auto-continuing in 10s... [User doesn't interrupt]

✓ Task 11/25 complete
...
✓ Task 20/25 complete

Checkpoint 3: Progress update shown
Progress: 80% (20/25)
Cost: $7.20 / $15.00
Auto-continuing in 10s... [User doesn't interrupt]

✓ Task 25/25 complete

[Validation - automatic]
✓ Tests passing
✓ Type check passing
✓ Lint passing

[Review & Document - automatic]
✓ Review complete
✓ Memory updated

Final Checkpoint: Feature complete
Time: 38 minutes
Cost: $9.40

[Approve & Commit] [Request Changes] [Discard]
```

## Emergency Stop
At any checkpoint, user can:
- **Abort**: Stop immediately, keep changes in feature branch
- **Continue**: Resume autonomous loop
- **View Details**: Inspect current state, logs, code changes
- **Switch to Manual**: Exit autonomous mode, continue manually

## Recovery
If loop crashes or times out:
```
/resume-loop feature/dark-mode-autonomous
```

Reads saved state and continues from last checkpoint.
