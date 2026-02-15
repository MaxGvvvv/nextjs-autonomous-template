# [Project Name] - Development Guidelines

## Tech Stack
- TypeScript 5.x (strict mode) on Node.js 20 LTS
- Next.js 15 (App Router)
- Prisma ORM with PostgreSQL
- NextAuth.js (session-based auth)
- Tailwind CSS 4
- React 19
- Vitest + Playwright for testing

## Project Structure

```
src/
├── app/              # Next.js App Router (pages, API routes, layouts)
├── modules/          # Domain modules (self-contained vertical slices)
│   └── shared/       # Cross-cutting concerns
prisma/               # Database schema and migrations
tests/                # E2E tests
```

## Commands

### Development
- `npm run dev` -- Start development server
- `npm run build` -- Production build
- `npm run lint` -- ESLint check
- `npx tsc --noEmit` -- Type check

### Testing
- `npm test` -- Full test suite
- `npx vitest run src/modules/{module}/` -- Test specific module
- `npx playwright test` -- E2E tests

### Database
- `npm run db:setup` -- Initialize database
- `npm run db:migrate` -- Run migrations
- `npm run db:seed` -- Seed development data

## Code Style
- TypeScript strict mode
- Imports: Cross-module via `@/modules/{domain}`, internal via relative paths
- Server actions: `'use server'` directive, return `ActionResult<T>`

## TDD Workflow
This project follows Red-Green-Refactor TDD:
1. **Red**: Write failing tests that define expected behavior
2. **Green**: Implement minimal code to pass tests
3. **Refactor**: Clean up while keeping tests green

**Critical**: Read ALL failing tests FIRST and extract exact expectations before writing implementation.

## Autonomous Workflows

This project uses AI-powered autonomous workflows. See [docs/WORKFLOW.md](./docs/WORKFLOW.md) for details.

### Quick Reference

**Feature Development:**
```
/specify "feature description"           # Semi-autonomous (with approval)
/specify-auto "feature description"      # Fully autonomous (with checkpoints)
```

**Bug Fixing:**
```
/bugfix "bug description or reproduction steps"
```

**Security Audits:**
```
/security                    # Audit + present fixes
/security --auto-fix         # Autonomous fixing
```

## Memory System

This project has a **self-improving memory system** in `.claude/memory/`:
- `MEMORY.md` -- Core patterns (auto-loaded every session)
- `common-bugs.md` -- Bug catalog with solutions
- `security-patterns.md` -- Security best practices
- `performance-patterns.md` -- Optimization techniques
- `anti-patterns.md` -- Mistakes to avoid

**Every workflow updates this memory**, making future development faster.

## Windows Development Environment
- This project runs on Windows — use forward slashes in code imports
- Never create files with reserved Windows names (`nul`, `con`, `aux`, `prn`, etc.)
- Use bash syntax for scripts (not Windows cmd)

## Project-Specific Notes

<!-- Add your project-specific conventions, architecture decisions, and important context here -->
