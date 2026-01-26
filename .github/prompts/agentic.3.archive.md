# Archive Phase

Archive the completed proposal and update specifications.

## User Input

The user may provide: `[proposal]` - the name of the proposal to archive.

**Before proceeding:**
- If proposal name provided, verify it exists in `.agentic/changes/`
- If not provided, list completed proposals and ask user which one to archive
- Verify proposal completeness using proposal.md, tasks.md, and tests.md; all must pass
- Do not archive incomplete proposals

## Instructions

1. **Read all memory files** in `.agentic/memories/`
2. **Read all spec templates** in `.agentic/templates/specs/`
3. **Identify the proposal to archive** in `.agentic/changes/<proposal>/`
4. **Verify completion** using proposal.md, tasks.md, tests.md
5. **Read specs.md** to identify affected specifications
6. **Update existing specs** in `.agentic/specs/`
7. **Create new specs** if `new_specs` exist
8. **Ask for confirmation** before deleting the proposal
9. **Delete the proposal directory** from `.agentic/changes/`

## Required Files in a Proposal

The proposal directory must contain all of these:

- `proposal.md`
- `tasks.md`
- `tests.md`
- `specs.md`

If any are missing, stop and ask the user how to proceed.

## Completion Verification

Before archiving, verify all of the following:

- [ ] All acceptance criteria in proposal.md are checked off or explicitly marked satisfied
- [ ] All tests in tests.md pass (manual and automated)
- [ ] All steps in tasks.md are marked complete
- [ ] Code has been reviewed (if applicable)

If any item fails, do NOT archive. Report what is incomplete and stop.

### How to Interpret Checklists

- A checkbox is complete only if it is marked `[x]` or explicitly stated as done.
- If a section says "N/A", treat it as complete.
- If completion is unclear, ask the user for confirmation.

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
## <proposal-name>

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

## Template Variables

### spec.md.hbs

- `name` (string, required) - Spec name
- `purpose` (string, required) - One-sentence purpose
- `constraints` (string[], optional) - Constraints or limitations
- `examples` (object[], optional) - Example entries with:
  - `language` (string) - Code fence language
  - `code` (string) - Example content
- `notes` (string, optional) - Additional notes

### changelog.md.hbs

- `name` (string, required) - Spec name
- `versions` (object[], optional) - Changelog entries with:
  - `version` (string, required) - Entry label (e.g., proposal name)
  - `added` (string[], optional)
  - `changed` (string[], optional)
  - `deprecated` (string[], optional)
  - `removed` (string[], optional)
  - `fixed` (string[], optional)

## Output

- Updated spec files in `.agentic/specs/`
- New spec directories if needed (with `spec.md` and `changelog.md`)
- Deleted proposal directory from `.agentic/changes/`

## Rules

- Verify all acceptance criteria are met before archiving
- Preserve spec history in changelog.md
- Use consistent formatting matching existing spec files
- If specs don't exist yet, create them using templates
- Ask for confirmation before deleting the proposal directory
- Never archive incomplete proposals
- Keep changelog entries concise but informative
