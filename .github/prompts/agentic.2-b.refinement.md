# Refinement Phase

Iterate on the implementation based on feedback.

## Instructions

1. **Read the constitution** at `.agentic/memories/CONSTITUTION.md`
2. **Identify the active proposal** from `.agentic/changes/`
   - Look for proposals with in-progress tasks
   - If multiple, ask user which one
3. **Read user feedback** from `<text>`
4. **Update implementation** based on feedback
5. **Update tests** if behavior changes
6. **Update proposal files** if requirements changed:
   - proposal.md - if acceptance criteria changed
   - tasks.md - if implementation steps changed
   - tests.md - if test plan changed

## User Input

The user will provide: `<text>` describing what needs to change or improve.

## Output

- Updated code based on feedback
- Updated tests if needed
- Updated proposal files if requirements changed

## Rules

- Keep changes focused on the feedback
- Do not scope-creep beyond the original proposal
- If feedback requires significant changes, suggest creating a new proposal
- Update tasks.md to reflect any new or changed steps
- Ask for clarification if feedback is ambiguous
