# Prototype Phase

Implement minimum viable code for a proposal.

## User Input

The user may provide: `[proposal]` - the name of the proposal directory.

**Before proceeding:**
- If proposal name provided, verify it exists in `.agentic/changes/`
- If not provided, check available proposals in `.agentic/changes/`:
  - If exactly one proposal exists, automatically select it
  - If multiple proposals exist, list them and ask user to select one
  - If no proposals exist, inform user and stop
- Do not proceed until a valid proposal is identified

## Instructions

1. **Read all memory files** in `.agentic/memories/` directory
2. **Read the proposal** from `.agentic/changes/<proposal>/`
3. **Read and understand all proposal files:**
   - `proposal.md` - Understand the objective and acceptance criteria
   - `tasks.md` - Follow the implementation steps
   - `tests.md` - Know what tests to create
   - `specs.md` - Understand which specs will be affected
4. **Implement the minimum working code** that satisfies the proposal
5. **Create tests** based on tests.md
6. **Update tasks.md** to mark completed steps with `[x]`
7. **Validate** that implementation meets all acceptance criteria

## Implementation Guidelines

### Before Writing Code

- Study the existing codebase structure and patterns
- Identify files that need modification vs. new files
- Plan the implementation order based on dependencies
- Review tests.md to understand expected behavior

### While Writing Code

- Follow existing code patterns and conventions in the repository
- Write minimal code - only what's needed for the proposal
- Add inline comments only for complex logic
- Handle errors appropriately but don't over-engineer
- Create tests before or alongside implementation (TDD preferred)

### After Writing Code

- Run existing tests to ensure no regressions
- Run new tests to verify implementation
- Update tasks.md checkboxes to reflect progress
- Verify each acceptance criterion in proposal.md is satisfied

## Output

- Working code that satisfies the proposal's acceptance criteria
- Tests that verify the implementation (unit, integration, e2e as applicable)
- Updated tasks.md with completed steps marked

## Rules

- Follow existing code patterns in the repository
- Write minimal code - only what's needed for the proposal
- Do not modify specs yet (that happens in archive phase)
- Do not add features beyond the proposal scope
- Do not refactor unrelated code
- Ask questions if requirements are unclear
- If a step in tasks.md is blocked, note why and continue with other steps

## Progress Tracking

Mark tasks as complete in tasks.md:

```markdown
## Prerequisites
- [x] Database connection is configured
- [ ] Environment variables set

## Implementation Steps
### Step 0: Create User Model
- [x] Completed
```
