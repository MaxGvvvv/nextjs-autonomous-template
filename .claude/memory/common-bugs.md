# Common Bugs Catalog

This file is automatically updated by the Documenter agent after each `/bugfix`.

Format for each entry:
```markdown
### Bug Title
**Symptom**: What the user sees
**Root Cause**: Technical explanation
**Solution**: How it was fixed
**Prevention**: How to avoid in future
**Related Files**: Files commonly involved
**Tags**: [category tags for search]
```

---

<!-- Entries will be added automatically by autonomous workflows -->

## Example Entry (Remove after first real bug)

### Prisma Missing Relation
**Symptom**: Error "Relation 'profile' not found" during user creation
**Root Cause**: Forgot to include required relation in Prisma query
**Solution**: Add `include: { profile: true }` to query
**Prevention**: Always check `schema.prisma` for required relations before writing queries
**Related Files**: `prisma/schema.prisma`, `src/modules/auth/services/*.ts`
**Tags**: #prisma #database #relations
