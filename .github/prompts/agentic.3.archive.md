# Archive Phase

Archive the completed proposal and update specifications.

## Instructions

1. **Read the constitution** at `.agentic/memories/CONSTITUTION.md`
2. **Identify the proposal to archive** from `.agentic/changes/`
   - If multiple completed proposals, ask user which one
3. **Read specs.md** to identify affected specifications
4. **Update affected specs** in `.agentic/specs/`:
   - Update `spec.md` with new or changed requirements
   - Add entry to `changelog.md` documenting the change
5. **Create new specs** if specs.md indicates new specs are needed
   - Use templates from `.agentic/templates/specs/`
6. **Delete the proposal directory** from `.agentic/changes/`

## User Input

The user may provide: `[proposal]` - the name of the proposal to archive. If not provided, ask which proposal to archive.

## Output

- Updated spec files in `specs/`
- New spec directories if needed
- Deleted proposal directory from `changes/`

## Rules

- Verify all acceptance criteria are met before archiving
- Preserve spec history in changelog.md
- Use consistent formatting in spec files
- If specs don't exist yet, create them using templates
- Ask for confirmation before deleting the proposal directory
