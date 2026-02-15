# /security - Automated Security Audit & Remediation

## Description
Comprehensive security audit with autonomous vulnerability fixing.

## Usage
```
/security [--audit-only] [--auto-fix]
```

### Modes
- **Default**: Audit + present fixes for approval
- `--audit-only`: Only report issues, no fixes
- `--auto-fix`: Autonomous fixing (like /specify-auto)

## Workflow

### 1. Assessment (Automatic)
Launch Security Assessor agent:

Scans for:
- **Authentication/Authorization**
  - Weak password requirements
  - Missing authentication checks
  - Authorization bypasses
  - Session management issues

- **Injection Vulnerabilities**
  - SQL injection (raw queries)
  - XSS (unsanitized user input)
  - Command injection
  - Path traversal

- **Data Exposure**
  - Sensitive data in logs
  - API responses leaking info
  - Environment variables committed
  - Debug mode in production

- **Dependencies**
  - Vulnerable packages (`npm audit`)
  - Outdated critical dependencies

- **Configuration**
  - CORS misconfiguration
  - Missing security headers
  - Insecure cookies
  - CSRF vulnerabilities

Creates `security-report.md` with:
- Severity ratings (Critical/High/Medium/Low)
- Affected files
- Recommended fixes
- Priority order

### 2. User Review (Manual Checkpoint)
```
┌─────────────────────────────────────────────────────┐
│ 🔒 Security Audit Complete                          │
├─────────────────────────────────────────────────────┤
│ Issues Found: 8                                     │
│                                                      │
│ Critical (1):                                       │
│ ❌ SQL injection in leads search endpoint           │
│                                                      │
│ High (2):                                           │
│ ⚠️  Missing authentication on admin routes          │
│ ⚠️  XSS vulnerability in campaign name display      │
│                                                      │
│ Medium (3):                                         │
│ ⚠️  Weak password requirements                      │
│ ⚠️  Missing rate limiting on login                  │
│ ⚠️  Insecure cookie settings                        │
│                                                      │
│ Low (2):                                            │
│ ℹ️  Missing security headers                        │
│ ℹ️  Outdated dependency (non-critical)              │
│                                                      │
│ Estimated fix time: 45 minutes                      │
│ Estimated cost: $8                                  │
│                                                      │
│ [Fix All] [Fix Critical Only] [Audit Only] [Cancel] │
└─────────────────────────────────────────────────────┘
```

### 3. Fix Planning (If user approves fixes)
Task Generator creates `security-tasks.md`:
- Prioritized by severity
- Each task assigned tier based on complexity
- Critical issues get L3 (Opus) for safety

### 4. Orchestrated Fixes (Automatic)
Orchestrator assigns fixes:
- **Critical**: L3 (Opus) - No mistakes allowed
- **High**: L2/L3 (Sonnet/Opus)
- **Medium**: L2 (Sonnet)
- **Low**: L1 (Haiku)

Implements fixes with extra caution:
- Each fix includes test
- No shortcuts (proper fixes, not band-aids)
- Defensive coding

### 5. Validation (Automatic)
Security Validator re-runs audit:
- Verify all issues fixed
- No new vulnerabilities introduced
- All tests still passing
- Performance not degraded

### 6. Review & Document (Automatic)
- Comprehensive security review
- Update `.claude/memory/security-patterns.md`
- Generate commit message

## Example
```
User: /security --auto-fix

[Assessment - 3 minutes]
Scanning...
✓ Authentication/Authorization
✓ Injection vulnerabilities
✓ Data exposure
✓ Dependencies
✓ Configuration

Issues found: 5 (1 Critical, 2 High, 2 Medium)

[User approves: Fix All]

[Planning - 1 minute]
✓ 8 fix tasks created

[Orchestration - immediate]
Assigned:
- SQL injection fix → L3 (Opus)
- Auth bypass fix → L3 (Opus)
- XSS fix → L2 (Sonnet)
- Rate limiting → L2 (Sonnet)
- Security headers → L1 (Haiku)
...

[Execution - 35 minutes]
✓ SQL injection: Parameterized queries implemented
✓ Auth bypass: Middleware added to admin routes
✓ XSS: Input sanitization added
✓ Rate limiting: Applied to auth endpoints
✓ Security headers: Helmet.js configured
...

[Validation - 5 minutes]
Re-running security audit...
✓ All issues resolved
✓ No new vulnerabilities
✓ Tests passing

[Documentation]
Updated security-patterns.md with:
- SQL injection prevention pattern
- Auth middleware pattern
- Rate limiting configuration

┌─────────────────────────────────────────────────────┐
│ 🔒 Security Fixes Complete                          │
├─────────────────────────────────────────────────────┤
│ Fixed:                                               │
│ ✅ SQL injection (parameterized queries)            │
│ ✅ Auth bypass (added middleware)                   │
│ ✅ XSS (input sanitization)                         │
│ ✅ Rate limiting (added to auth)                    │
│ ✅ Security headers (Helmet.js)                     │
│                                                      │
│ Stats:                                               │
│ - Issues fixed: 5/5                                 │
│ - Tests added: 8                                    │
│ - Time: 44 minutes                                  │
│ - Cost: $7.20                                       │
│                                                      │
│ [Approve & Commit] [Review Changes] [Discard]       │
└─────────────────────────────────────────────────────┘
```

## Periodic Audits
Recommended: Run `/security --audit-only` weekly

Creates baseline report, tracks security posture over time.

## Integration with Memory
Every security fix updates `.claude/memory/security-patterns.md`:

```markdown
### SQL Injection Prevention
Always use parameterized queries with Prisma:
❌ prisma.$queryRaw`SELECT * FROM users WHERE id = ${id}`
✅ prisma.$queryRaw`SELECT * FROM users WHERE id = ${id}` (with proper typing)
✅ prisma.user.findUnique({ where: { id } }) (preferred)

### XSS Prevention
Always sanitize user input before displaying:
❌ <div>{userName}</div>
✅ <div>{DOMPurify.sanitize(userName)}</div>
```

Future projects benefit from accumulated security knowledge.
