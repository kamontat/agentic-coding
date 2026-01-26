# Archive Phase

Archive the completed proposal and update specifications.

## User Input

The user may provide: `[proposal]` - the name of the proposal to archive.

## Prerequisites

Before proceeding, verify the following:

1. If proposal name provided, verify it exists in `.agentic/changes/`
2. If not provided, list completed proposals and ask user which one to archive
3. Verify proposal contains all required files:
   - `proposal.md`
   - `tasks.md`
   - `tests.md`
   - `specs.md`
4. Verify completion (see Completion Verification section)
5. Do not archive incomplete proposals

## Instructions

1. **Read Context**
   - Read all memory files in `.agentic/memories/`
   - Read all spec templates in `.agentic/templates/specs/`

2. **Identify Proposal**
   - Locate proposal in `.agentic/changes/<proposal>/`

3. **Verify Completion**
   - Check all criteria in Completion Verification section

4. **Read specs.md**
   - Identify affected specifications

5. **Update Existing Specs**
   - For each spec in `modified_specs`, update `.agentic/specs/<slug>/`

6. **Create New Specs**
   - For each spec in `new_specs`, create `.agentic/specs/<slug>/`

7. **Confirm and Delete**
   - Ask for confirmation before deleting
   - Delete the proposal directory from `.agentic/changes/`

## Completion Verification

All items must pass before archiving:

| Check | Requirement |
|-------|-------------|
| Acceptance criteria | All criteria in `proposal.md` are checked or marked satisfied |
| Tests | All tests in `tests.md` pass (manual and automated) |
| Tasks | All steps in `tasks.md` are marked complete `[x]` |
| Review | Code has been reviewed (if applicable) |

### Interpreting Checklists

- Complete: marked `[x]` or explicitly stated as done
- N/A sections: treat as complete
- Unclear: ask user for confirmation

If any check fails, report what is incomplete and stop.

## Spec Update Guidelines

### Updating Existing Specs

For each spec in `modified_specs`:

1. Navigate to `.agentic/specs/<slug>/spec.md`
2. Update based on `change_type`:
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

For each spec in `new_specs`:

1. Create directory `.agentic/specs/<slug>/`
2. Process templates from `.agentic/templates/specs/`:
   - `spec.md.hbs` → `spec.md`
   - `changelog.md.hbs` → `changelog.md`
3. Fill in content based on proposal

## Template Variables

### spec.md.hbs

| Variable | Type | Required | Description |
|----------|------|----------|-------------|
| `name` | string | Yes | Spec name |
| `purpose` | string | Yes | One-sentence purpose |
| `constraints` | string[] | No | Constraints or limitations |
| `examples` | object[] | No | Examples with `language` and `code` |
| `notes` | string | No | Additional notes |

### changelog.md.hbs

| Variable | Type | Required | Description |
|----------|------|----------|-------------|
| `name` | string | Yes | Spec name |
| `versions` | object[] | No | Entries with `version`, `added`, `changed`, `deprecated`, `removed`, `fixed` |

## Output

- Updated spec files in `.agentic/specs/`
- New spec directories if needed (with `spec.md` and `changelog.md`)
- Deleted proposal directory from `.agentic/changes/`

## Rules

- Verify all acceptance criteria are met before archiving
- Preserve spec history in `changelog.md`
- Use consistent formatting matching existing spec files
- If specs don't exist yet, create them using templates
- Ask for confirmation before deleting the proposal directory
- Never archive incomplete proposals
- Keep changelog entries concise but informative
