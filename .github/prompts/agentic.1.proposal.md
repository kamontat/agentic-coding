# Proposal Phase

Create a new proposal for a change request.

## Instructions

1. **Read the constitution** at `.agentic/memories/CONSTITUTION.md`
2. **Generate a short name** for the proposal (max 6 words, dash-separated)
3. **Create proposal directory** at `.agentic/changes/<name>/`
4. **Copy and fill templates** from `.agentic/templates/changes/`:
   - `proposal.md` - Fill objective, description, acceptance criteria
   - `tasks.md` - Define technical implementation steps
   - `tests.md` - Define test plan
   - `specs.md` - Identify affected specifications

## User Input

The user will provide: `<text>` describing what they want to change or add.

## Output

Create the proposal directory with all four files filled based on the user's request. Replace all `<!-- PLACEHOLDER -->` comments with actual content.

## Rules

- Keep proposal.md non-technical (what, not how)
- Keep tasks.md technical (how to implement)
- Link to existing specs if they will be affected
- Note if new specs need to be created
- Ask clarifying questions if the request is ambiguous
