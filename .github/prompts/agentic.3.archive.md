# Archive Phase

Archive the completed proposal and update specifications.

## User Input

The user may provide: `[proposal]` - the name of the proposal to archive.

**Before proceeding:**
- If proposal name provided, verify it exists in `.agentic/changes/`
- If not provided, list completed proposals and ask user which one to archive
- Verify the proposal is actually complete before proceeding (all acceptance criteria met)
- Do not archive incomplete proposals

## Instructions

1. **Read all memory files** in `.agentic/memories/` directory
2. **Read all template files** in `.agentic/templates/specs/` directory
3. **Identify the proposal to archive** from `.agentic/changes/`
4. **Verify completion** - All acceptance criteria in proposal.md must be met
5. **Read specs.md** to identify affected specifications
6. **Update existing specs** in `.agentic/specs/`:
   - Update `spec.md` with new or changed requirements
   - Add entry to `changelog.md` documenting the change
7. **Create new specs** if specs.md indicates new specs are needed
   - Use templates from `.agentic/templates/specs/`
8. **Ask for confirmation** before deleting proposal
9. **Delete the proposal directory** from `.agentic/changes/`

## Completion Verification

Before archiving, verify:

- [ ] All acceptance criteria in proposal.md are checked off or satisfied
- [ ] All tests in tests.md pass
- [ ] All steps in tasks.md are marked complete
- [ ] Code has been reviewed (if applicable)

If any item fails, do NOT archive. Instead, report what's incomplete.

## Spec Update Guidelines

### Updating Existing Specs

For each spec listed in `modified_specs`:

1. Navigate to `.agentic/specs/<slug>/spec.md`
2. Update relevant sections based on `change_type`:
   - **Update** - Modify existing content
   - **Extend** - Add new sections or items
   - **Revise** - Rewrite sections significantly
3. Add changelog entry to `.agentic/specs/<slug>/changelog.md`:

```markdown
## [YYYY-MM-DD] - <proposal-name>

### Changed
- Description of what changed

### Added
- Description of what was added
```

### Creating New Specs

For each spec listed in `new_specs`:

1. Create directory `.agentic/specs/<slug>/`
2. Process templates from `.agentic/templates/specs/`:
   - `spec.md.hbs` → `spec.md`
   - `changelog.md.hbs` → `changelog.md`
3. Fill in initial content based on proposal

## Output

- Updated spec files in `.agentic/specs/`
- New spec directories if needed (with spec.md and changelog.md)
- Deleted proposal directory from `.agentic/changes/`

## Rules

- Verify all acceptance criteria are met before archiving
- Preserve spec history in changelog.md with dates
- Use consistent formatting matching existing spec files
- If specs don't exist yet, create them using templates
- Ask for confirmation before deleting the proposal directory
- Never archive incomplete proposals
- Keep changelog entries concise but informative
