# Commands & Hooks Reference

Quick reference for all autonomous workflows, hooks, and important commands.

---

## 🤖 Autonomous Workflows (Skills)

### `/specify` - Semi-Autonomous Feature Development
**Mode**: Semi-autonomous (user approval before execution)
**Best for**: First-time workflows, complex features, learning

```bash
/specify "Add email verification with OTP codes"
```

**Process:**
1. ✅ Auto: Create spec + plan + tasks
2. 🛑 **YOU APPROVE** execution plan
3. ✅ Auto: Execute all tasks with live progress
4. ✅ Auto: Validate + review + document
5. 🛑 **YOU APPROVE** final result
6. Commit or discard

**Limits**: $10 max, 30min max, 20 iterations max

---

### `/specify-auto` - Fully Autonomous with Checkpoints
**Mode**: Fully autonomous (with periodic checkpoints)
**Best for**: Trusted workflows, well-defined specs, speed

```bash
/specify-auto "Add dark mode support" --budget 15 --checkpoint-freq 10
```

**Options:**
- `--budget <amount>` — Max cost (default: $10)
- `--max-time <minutes>` — Max time (default: 30)
- `--checkpoint-freq <N>` — Pause every N tasks (default: 5)
- `--no-checkpoints` — YOLO mode (not recommended)

**Process:**
1. ✅ Auto: Create spec + plan + tasks
2. 🕐 Checkpoint (10s to abort, else continues)
3. ✅ Auto: Execute all tasks
4. 🕐 Checkpoint every 5 tasks
5. ✅ Auto: Validation loop (retries automatically)
6. ✅ Auto: Review + document
7. 🛑 **YOU APPROVE** final result

**Limits**: $15 max, 45min max, 25 iterations max

---

### `/bugfix` - Systematic Bug Resolution
**Mode**: Fully automatic (except final approval)
**Best for**: Any bug, building bug catalog

```bash
/bugfix "User registration throws database error"
```

**Process:**
1. ✅ Auto: Analyze bug + locate root cause
2. ✅ Auto: Create fix tasks + assign agents
3. ✅ Auto: Write failing test + implement fix
4. ✅ Auto: Run full test suite + check regressions
5. ✅ Auto: Update `.claude/memory/common-bugs.md`
6. 🛑 **YOU APPROVE** commit

**Limits**: $5 max, 15min max, 10 iterations max

**Self-improvement**: Every bug adds to memory catalog, making future similar bugs faster to fix.

---

### `/security` - Automated Security Audit
**Mode**: Flexible (audit-only or auto-fix)
**Best for**: Pre-deployment, weekly audits, after auth changes

```bash
# Audit + present fixes for approval (default)
/security

# Only audit, no fixes
/security --audit-only

# Autonomous fixing (like /specify-auto)
/security --auto-fix
```

**Scans for:**
- Authentication/Authorization issues
- Injection vulnerabilities (SQL, XSS, Command)
- Data exposure (secrets, logs, API leaks)
- Vulnerable dependencies
- Misconfigurations (CORS, headers, cookies, CSRF)

**Process:**
1. ✅ Auto: Comprehensive security scan
2. 🛑 **YOU REVIEW** issues and choose fix strategy
3. ✅ Auto: Orchestrated fixes (Critical → Opus, High/Med → Sonnet)
4. ✅ Auto: Re-run audit to verify
5. ✅ Auto: Update `.claude/memory/security-patterns.md`
6. 🛑 **YOU APPROVE** commit

**Limits**: $20 max, 60min max, 30 iterations max

---

## 🧠 Memory System

### Auto-Loaded Every Session
- `.claude/memory/MEMORY.md` — Core patterns (keep < 200 lines)

### Updated by Workflows
- `.claude/memory/common-bugs.md` — Bug catalog (updated by `/bugfix`)
- `.claude/memory/security-patterns.md` — Security patterns (updated by `/security`)
- `.claude/memory/performance-patterns.md` — Performance tips (future)
- `.claude/memory/anti-patterns.md` — Mistakes to avoid

**How it works:**
Every workflow completion → Documenter agent → Extracts learnings → Updates memory

**Benefit:**
Your project gets smarter over time. Bug #10 gets fixed faster than bug #1 because the system learned from bugs #1-9.

---

## 🛡️ Safety Features

### Hard Limits (Configurable in `.claude/config/loop-limits.json`)
```json
{
  "maxIterations": 20,        // Stop after N cycles
  "maxCost": 10.0,            // Stop if cost > $X
  "maxTime": 30,              // Stop after N minutes
  "maxParallelAgents": 2,     // Prevent rate limiting
  "maxTaskRetries": 3         // Stop retrying failed task
}
```

### Circuit Breakers (Automatic)
- Same task fails 3x → stop, ask user
- No progress for 5 iterations → stop (infinite loop protection)
- Budget hits 75% → warning
- Budget hits 100% → stop
- Validation fails 3x → stop, manual debugging needed

### Rollback Safety
Every workflow runs in isolated feature branch:
```bash
# Auto-created
git checkout -b feature/{slug}-autonomous

# Easy rollback
git checkout main
git branch -D feature/{slug}-autonomous
```

---

## 🎯 Agent Tier System

All workflows use tiered agents for cost/speed optimization:

| Tier | Model | Cost | Speed | Use Cases |
|------|-------|------|-------|-----------|
| **L1** | Haiku | $ | ⚡⚡⚡ | Simple changes, docs, config, typos |
| **L2** | Sonnet | $$ | ⚡⚡ | Standard dev work (default for most tasks) |
| **L3** | Opus | $$$$ | ⚡ | Complex architecture, security-critical code |

**Automatic assignment** by Orchestrator based on:
- Lines of code changed
- Files affected
- Complexity rating
- Risk level (security issues always use Opus)

---

## 📁 File Organization

### Where Things Live

```
.claude/
├── skills/                   # Workflow commands (you trigger these)
│   ├── specify.md            # /specify
│   ├── specify-auto.md       # /specify-auto
│   ├── bugfix.md             # /bugfix
│   └── security.md           # /security
│
├── memory/                   # Self-improving knowledge base
│   ├── MEMORY.md             # Core patterns (auto-loaded)
│   ├── common-bugs.md        # Bug catalog
│   ├── security-patterns.md  # Security learnings
│   ├── performance-patterns.md
│   └── anti-patterns.md
│
└── config/
    └── loop-limits.json      # Safety limits configuration

.vscode/
├── settings.json             # File nesting + formatting
└── extensions.json           # Recommended extensions

docs/
├── QUICK-START.md            # Getting started
├── WORKFLOW.md               # Detailed workflow guide
├── SUMMARY.md                # Template overview
└── COMMANDS-REFERENCE.md     # This file

scripts/                      # Utility scripts (keep root clean)

src/modules/shared/           # Minimal module structure template
```

---

## 🚀 Quick Start

### Create New Project
```bash
# Copy template
cp -r ~/starters/nextjs-autonomous my-new-project
cd my-new-project

# Install
npm install

# Configure
cp .env.example .env
# Edit .env with your values

# Set up database
npm run db:setup

# Start
npm run dev
```

### Try First Workflow
```bash
# In Claude Code:
/specify "Add a user profile page"
```

---

## 💡 Best Practices

### When to Use Each Workflow

| Situation | Use | Why |
|-----------|-----|-----|
| New feature, first time | `/specify` | You approve plan before execution |
| Similar to previous feature | `/specify-auto` | Faster, trusted workflow |
| Any bug | `/bugfix` | Builds bug catalog, prevents recurrence |
| Before deploy | `/security` | Catch vulnerabilities early |
| Weekly | `/security --audit-only` | Track security posture |

### Cost Management
```
Typical monthly costs (active project):
- 10 features: ~$80
- 20 bug fixes: ~$24
- 4 security audits: ~$28
Total: ~$130/month

Time saved: 40-60 hours
ROI: 15-25x
```

### Workflow Selection Decision Tree
```
Is it a bug?
├─ YES → /bugfix
└─ NO → Is it a security concern?
    ├─ YES → /security
    └─ NO → Is it a new feature?
        ├─ YES → First time with this pattern?
        │   ├─ YES → /specify
        │   └─ NO → /specify-auto
        └─ NO → Manual work
```

---

## 🔧 Customization

### Adjust Budget Limits
Edit `.claude/config/loop-limits.json`:
```json
{
  "specify": {
    "maxCost": 5.0,    // Lower for tighter budget
    "maxTime": 20      // Shorter time limit
  }
}
```

### Add Project Conventions
Edit `CLAUDE.md` with your standards:
```markdown
## Project-Specific Notes
- Always use X pattern for Y
- Never do Z because...
- Team prefers A over B
```

Memory system will learn and apply these.

---

## 📊 Monitoring

### After Each Workflow
Review the summary:
```
✅ Feature complete
Tasks: 18/18
Time: 34 minutes
Cost: $6.80
```

### Track ROI
```
Feature X: $8 cost, saved 3 hours → ROI: 22x
Bug fix: $1.20 cost, saved 30min → ROI: 25x
```

### Check Memory Growth
```bash
# See what you've learned
cat .claude/memory/common-bugs.md
cat .claude/memory/security-patterns.md
```

---

## 🆘 Troubleshooting

### Workflow Stuck
1. Look at last checkpoint output
2. Check for repeated failures
3. Use abort button
4. Continue manually if needed

### Costs Too High
1. Lower limits in `loop-limits.json`
2. Use `/specify` (Mode 1) for more control
3. Break large features into smaller pieces

### Quality Issues
1. Make specs more detailed
2. Use Mode 1 (`/specify`) with approval checkpoints
3. Review generated tests
4. Add specific requirements to `CLAUDE.md`

---

## 📚 Learn More

- [QUICK-START.md](./docs/QUICK-START.md) — Step-by-step setup
- [WORKFLOW.md](./docs/WORKFLOW.md) — Deep dive into workflows
- [SUMMARY.md](./docs/SUMMARY.md) — Template overview
- [Claude Code Docs](https://docs.anthropic.com/claude-code) — Official docs

---

**Remember**: This system gets smarter with use. Start small, build confidence, watch productivity compound. 🚀
