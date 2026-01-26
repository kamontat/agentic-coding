# Prototype Phase

Implement minimum viable code for a proposal.

## Instructions

1. **Read the constitution** at `.agentic/memories/CONSTITUTION.md`
2. **Read the proposal** from `.agentic/changes/<proposal>/`
   - If no proposal specified, list available proposals and ask user to select
3. **Read tasks.md** to understand implementation steps
4. **Implement the minimum working code** that satisfies the proposal
5. **Create tests** based on tests.md (unit tests, integration tests, e2e tests as applicable)
6. **Validate** that the implementation meets the acceptance criteria in proposal.md

## User Input

The user may provide: `[proposal]` - the name of the proposal directory. If not provided, ask which proposal to implement.

## Output

- Working code that satisfies the proposal's acceptance criteria
- Tests that verify the implementation
- Update tasks.md to mark completed steps

## Rules

- Follow existing code patterns in the repository
- Write minimal code - only what's needed for the proposal
- Create tests before or alongside implementation
- Do not modify specs yet (that happens in archive phase)
- Ask questions if requirements are unclear
