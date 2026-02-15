# Quick Start Guide

## 1. Create New Project

```bash
# Copy the template
cp -r ~/starters/nextjs-autonomous my-project-name
cd my-project-name

# Initialize git
git init
git add .
git commit -m "Initial commit from autonomous template"
```

## 2. Install Dependencies

```bash
npm install
```

## 3. Set Up Environment

```bash
# Copy environment template
cp .env.example .env

# Edit with your values
# Minimum required:
# - DATABASE_URL
# - NEXTAUTH_SECRET
# - NEXTAUTH_URL
```

## 4. Set Up Database

```bash
# Create database and run migrations
npm run db:setup

# Seed with development data (optional)
npm run db:seed
```

## 5. Start Development

```bash
npm run dev
```

Visit http://localhost:3000

## 6. Try Your First Autonomous Workflow

```bash
# In Claude Code, try:
/specify "Add a user profile page with avatar upload"
```

Watch as the system:
1. Creates detailed spec and plan
2. Generates task breakdown
3. Asks for your approval
4. Implements autonomously
5. Presents final result for review

## 7. Customize for Your Project

1. **Update CLAUDE.md** with project-specific conventions
2. **Adjust limits** in `.claude/config/loop-limits.json` for your budget
3. **Add domain modules** in `src/modules/`
4. **Update package.json** with your project name and details

## 8. Optional: Create GitHub Template

```bash
# Create repo on GitHub
gh repo create my-username/my-template --private --source=. --remote=origin

# Push template
git push -u origin main

# On GitHub, go to Settings → Check "Template repository"
```

Now you can create new projects with "Use this template" button.

## Next Steps

- Read [WORKFLOW.md](./WORKFLOW.md) to understand autonomous workflows
- Run `/security --audit-only` to establish security baseline
- Start building features with `/specify`
- Watch your `.claude/memory/` grow as you build

## Troubleshooting

**Database connection fails:**
- Check DATABASE_URL in .env
- Ensure PostgreSQL is running
- Try: `npm run db:reset`

**TypeScript errors:**
- Run: `npx prisma generate`
- Run: `npm run build`

**Autonomous workflow won't start:**
- Check Claude Code is running latest version
- Verify `.claude/skills/` directory exists
- Try: `/help` to see available commands

**Need help?**
- Read [WORKFLOW.md](./WORKFLOW.md)
- Check `.claude/memory/common-bugs.md` for similar issues
- Ask in project discussions
