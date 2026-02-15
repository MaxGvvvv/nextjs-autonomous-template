# Autonomous Workflow Guide

## Philosophy

This template uses a **multi-agent orchestration system** where:

1. **Assessment** happens before action
2. **Planning** creates clear roadmap
3. **Orchestration** assigns right resources
4. **Execution** is parallelized when safe
5. **Validation** catches mistakes
6. **Review** ensures quality
7. **Documentation** preserves learnings

## Available Workflows

### 1. `/specify` - Semi-Autonomous (Mode 1)

**When to use:**
- First time implementing this type of feature
- Complex architectural changes
- Learning a new domain
- Want full control over execution

**How it works:**
```
User provides spec
  ↓
[Automatic] Create spec.md, plan.md, tasks.md
  ↓
[USER CHECKPOINT] Review and approve plan
  ↓
[Automatic] Execute all tasks with live progress
  ↓
[Automatic] Validate, review, document
  ↓
[USER CHECKPOINT] Approve final result
  ↓
Commit or discard
```

**Example:**
```
/specify "Add two-factor authentication to user login"

[3 min] Planning phase...
✓ spec.md created (7 requirements)
✓ plan.md created (TOTP-based approach)
✓ tasks.md created (22 tasks)

┌─────────────────────────────────────┐
│ Ready to Execute                    │
│ Estimated: 35-45 min, $7-10         │
│ [Execute] [Edit] [Cancel]           │
└─────────────────────────────────────┘

[You approve]

[42 min] Execution with live progress...
[3 min] Validation and review...

✓ Feature complete
✓ All tests passing
✓ Ready to commit
```

---

### 2. `/specify-auto` - Fully Autonomous (Mode 2)

**When to use:**
- Trusted workflow (you've used Mode 1 successfully before)
- Well-defined, unambiguous spec
- Familiar patterns
- Want speed over control

**How it works:**
```
User provides spec + budget/time limits
  ↓
[Automatic] Create spec.md, plan.md, tasks.md
  ↓
[10-second checkpoint] Auto-continues if no abort
  ↓
[Automatic] Execute all tasks
  ↓
[Checkpoint every 5 tasks] Show progress
  ↓
[Automatic] Validation loop (retries if fails)
  ↓
[Automatic] Review and document
  ↓
[USER CHECKPOINT] Final approval
  ↓
Commit or discard
```

**Options:**
```bash
/specify-auto "feature description" [options]

--budget <amount>         # Max cost (default: $10)
--max-time <minutes>      # Max time (default: 30)
--checkpoint-freq <N>     # Pause every N tasks (default: 5)
--no-checkpoints          # YOLO mode (not recommended)
```

**Example:**
```
/specify-auto "Add export to CSV for leads" --budget 8

[2 min] Planning... ✓
[Checkpoint 1] Auto-continuing in 10s... ✓

[Autonomous execution - 18 min]
Checkpoint 2: 40% complete (8/20 tasks), $3.20
Checkpoint 3: 80% complete (16/20 tasks), $6.10

[2 min] Validation... ✓
[1 min] Review... ✓

Feature complete in 23 minutes, $7.40
[Approve & Commit]
```

---

### 3. `/bugfix` - Systematic Bug Resolution

**When to use:**
- Encountering any bug
- Want systematic analysis before fixing
- Want to prevent similar bugs in future

**How it works:**
```
User describes bug
  ↓
[Automatic] Assessor analyzes and locates root cause
  ↓
[Automatic] Orchestrator assigns fix tasks to agents
  ↓
[Automatic] Implementers write test + fix
  ↓
[Automatic] Reviewer verifies no regressions
  ↓
[Automatic] Documenter updates common-bugs.md
  ↓
[USER CHECKPOINT] Approve commit
```

**Self-improvement:**
Every bug becomes a memory entry. Future similar bugs are fixed faster.

**Example:**
```
/bugfix "Dashboard shows wrong commission totals"

[1 min] Assessment...
✓ Root cause: Missing decimal precision in Prisma query
✓ Complexity: L2 (Medium)

[5 min] Implementation...
✓ Failing test added
✓ Query fixed with proper decimal handling
✓ Documentation updated

[2 min] Review...
✓ All tests passing

Memory updated:
  common-bugs.md += "Prisma Decimal Precision"
  MEMORY.md += "Always use .toString() for Decimal fields"

[Approve & Commit]
```

---

### 4. `/security` - Automated Security Audit

**When to use:**
- Before deploying to production
- After adding authentication/authorization
- Periodic audits (weekly recommended)
- After dependency updates

**How it works:**
```
User triggers security audit
  ↓
[Automatic] Security Assessor scans entire codebase
  ↓
[USER CHECKPOINT] Review issues, choose fix strategy
  ↓
[Automatic] Orchestrator assigns fixes (Critical = Opus)
  ↓
[Automatic] Implementers fix vulnerabilities
  ↓
[Automatic] Validator re-runs audit
  ↓
[Automatic] Documenter updates security-patterns.md
  ↓
[USER CHECKPOINT] Approve commit
```

**Modes:**
```bash
/security                # Audit + present fixes for approval
/security --audit-only   # Only report, no fixes
/security --auto-fix     # Autonomous fixing (like /specify-auto)
```

**Example:**
```
/security

[3 min] Scanning...
✓ Found 6 issues (1 Critical, 2 High, 3 Medium)

┌─────────────────────────────────────┐
│ Critical:                           │
│ ❌ SQL injection in search endpoint │
│                                     │
│ High:                               │
│ ⚠️  Missing auth on admin routes    │
│ ⚠️  XSS in user-generated content   │
│                                     │
│ [Fix All] [Fix Critical] [Report]  │
└─────────────────────────────────────┘

[You choose: Fix All]

[35 min] Autonomous fixes...
✓ All issues resolved
✓ 8 tests added

Memory updated with security patterns.
[Approve & Commit]
```

---

## Agent Tier System

All workflows use tiered agents for cost/speed optimization:

| Tier | Model | Cost | Use Cases |
|------|-------|------|-----------|
| **L1** | Haiku | $ | Simple changes, docs, config |
| **L2** | Sonnet | $$ | Standard development (default) |
| **L3** | Opus | $$$$ | Complex architecture, security-critical |

Orchestrator automatically assigns tiers based on task complexity.

---

## Safety System

### Hard Limits
Every workflow has configurable limits in `.claude/config/loop-limits.json`:

```json
{
  "maxIterations": 20,    // Stop after N execution cycles
  "maxCost": 10.0,        // Stop if cost exceeds $X
  "maxTime": 30,          // Stop after N minutes
  "maxParallelAgents": 2  // Prevent rate limiting
}
```

### Circuit Breakers
Auto-stop conditions:
- Same task fails 3 times → manual intervention required
- No progress for 5 iterations → possible infinite loop
- Budget hits 75% → warning, 100% → stop
- Validation fails 3 times → manual debugging needed

### Rollback Safety
All workflows run in feature branches:
```bash
# Automatic branch creation
git checkout -b feature/{slug}-autonomous

# Easy rollback at any time
git checkout main
git branch -D feature/{slug}-autonomous
```

---

## Memory System

### How It Works
1. Every workflow completion → Documenter agent runs
2. Documenter extracts learnings
3. Updates appropriate memory files:
   - `common-bugs.md` ← bug fixes
   - `security-patterns.md` ← security fixes
   - `performance-patterns.md` ← optimizations
   - `anti-patterns.md` ← mistakes
4. Summarizes key points in `MEMORY.md` (auto-loaded every session)

### Self-Improvement Loop
```
Bug #1: SQL injection
  ↓
Fix + Memory update
  ↓
Bug #2: Similar SQL injection
  ↓
Assessor reads common-bugs.md
  ↓
Recognizes pattern, fixes faster
```

After 10-20 workflows, your project has institutional knowledge that makes development consistently faster.

---

## Best Practices

### When to Use Each Workflow

**Use `/specify` when:**
- Building a new feature
- First time implementing this pattern
- Architectural changes
- Want control over execution

**Use `/specify-auto` when:**
- You've successfully used `/specify` for similar features
- The spec is crystal clear
- You want maximum speed
- You trust the system

**Use `/bugfix` for:**
- Any bug, no matter how small
- Build the bug catalog
- Learn from mistakes

**Use `/security` for:**
- Before production deploys
- After auth/authorization changes
- Weekly audits
- When dependencies update

### Cost Management

Track spending with each workflow:
```
Feature X: $8.40 (42 min) → Value: 3 hours of work = ROI 21x
Bug fix:   $1.20 (8 min)  → Value: 30 min debugging = ROI 25x
Security:  $7.00 (40 min) → Value: Prevented vulnerability = Priceless
```

Typical monthly costs for active project:
- 10 features: $80
- 20 bug fixes: $24
- 4 security audits: $28
- **Total: ~$130/month**

If this saves 40+ hours of work: **ROI is massive**

---

## Troubleshooting

### Workflow Gets Stuck
1. Check last checkpoint output
2. Look for repeated task failures
3. Use escape hatch: abort and continue manually
4. Report issue for workflow improvement

### Costs Higher Than Expected
1. Check `.claude/config/loop-limits.json`
2. Lower `maxCost` or `maxTime`
3. Use `/specify` (Mode 1) instead of `/specify-auto` for more control
4. Review task complexity assignments (might be using Opus too much)

### Quality Issues
1. Ensure specs are detailed and unambiguous
2. Review generated tests (might be too shallow)
3. Use manual review checkpoints
4. Add specific requirements to CLAUDE.md

---

## Next Steps

1. Try `/specify` with a small feature
2. Review the generated spec/plan/tasks before execution
3. Watch the autonomous execution
4. Review the memory updates
5. Try `/specify-auto` after you trust the system
6. Build your institutional knowledge

The more you use these workflows, the smarter they get. 🚀
