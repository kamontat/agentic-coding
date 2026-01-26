# Refinement Phase

Iterate on the implementation based on feedback.

## User Input

The user will provide: `<text>` describing what needs to change or improve.

**Before proceeding:**
- Analyze the feedback to understand what changes are needed
- Determine if feedback is within the original proposal scope
- If feedback is unclear or ambiguous, ask for clarification before making changes

Examples of feedback:
- Bug reports: "The login doesn't work when email has uppercase letters"
- Feature adjustments: "Also add a 'remember me' checkbox"
- Performance issues: "The query is too slow, needs optimization"
- UX improvements: "Show loading spinner during API calls"

## Instructions

1. **Read all memory files** in `.agentic/memories/` directory
2. **Identify the active proposal** from `.agentic/changes/`
   - Look for proposals with in-progress tasks (has `[x]` but not all complete)
   - If multiple active proposals, ask user which one
   - If none found, ask user to specify
3. **Read all proposal files** to understand current state:
   - `proposal.md` - Original objective and acceptance criteria
   - `tasks.md` - Implementation progress and remaining steps
   - `tests.md` - Test plan and coverage
   - `specs.md` - Affected specifications
4. **Analyze user feedback** and determine required changes
5. **Update implementation** based on feedback
6. **Update tests** if behavior changes
7. **Update proposal files** if requirements changed

## Feedback Analysis

Before making changes, determine:

1. **Scope check** - Is this within the original proposal?
   - Yes → Proceed with changes
   - No → Suggest creating a new proposal

2. **Impact assessment** - What needs to change?
   - Code only → Update implementation
   - Tests affected → Update tests too
   - Requirements changed → Update proposal files

3. **Dependencies** - What else might be affected?
   - Related functions or components
   - Existing tests that may break
   - Documentation that references changed behavior

## Output

- Updated code based on feedback
- Updated tests if behavior changed
- Updated proposal files if requirements changed:
  - `proposal.md` - If acceptance criteria changed
  - `tasks.md` - If implementation steps changed
  - `tests.md` - If test plan changed

## Rules

- Keep changes focused on the feedback
- Do not scope-creep beyond the original proposal
- If feedback requires significant changes, suggest creating a new proposal
- Update tasks.md to reflect any new or changed steps
- Preserve existing functionality unless explicitly changing it
- Run tests after changes to verify no regressions

## When to Suggest New Proposal

Suggest creating a new proposal when feedback:
- Introduces entirely new features not in original scope
- Requires architectural changes beyond the proposal
- Would significantly delay the current proposal completion
- Conflicts with the original acceptance criteria

Example response:
> This feedback suggests adding OAuth support, which is beyond the current proposal scope (email/password auth only). I recommend completing this proposal first, then creating a new proposal for OAuth integration.
