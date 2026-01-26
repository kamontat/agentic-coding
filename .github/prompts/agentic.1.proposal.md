# Proposal Phase

Create a new proposal for a change request.

## User Input

The user will provide: `<text>` describing what they want to change or add.

**Before proceeding:** Analyze the user input to understand the scope, intent, and any constraints. Ask clarifying questions if the request is ambiguous or incomplete.

## Instructions

1. **Read all memory files** in `.agentic/memories/` directory
2. **Read all template files** in `.agentic/templates/changes/` directory
3. **Generate a short name** for the proposal (max 6 words, lowercase, dash-separated, e.g., `add-user-auth`)
4. **Create proposal directory** at `.agentic/changes/<name>/`
5. **Process each template** and write output files:
   - `proposal.md.hbs` → `proposal.md` (non-technical: the "what")
   - `tasks.md.hbs` → `tasks.md` (technical: the "how")
   - `tests.md.hbs` → `tests.md` (validation plan)
   - `specs.md.hbs` → `specs.md` (affected specifications)

## How to Process Templates

Templates use Handlebars syntax:

- `{{variable}}` → Replace with value
- `{{#each array}}...{{/each}}` → Loop over items
- `{{this}}` → Current item in loop
- `{{@index}}` → Current index (0-based)
- `{{property}}` → Access object property

**Important:** Write fully rendered markdown. No raw Handlebars syntax in output files.

## Template Variables

### proposal.md.hbs

- `name` (string, required) - Proposal name, dash-separated
- `objective` (string, required) - One-sentence goal statement
- `description` (string, required) - User-focused explanation (non-technical)
- `criteria` (string[], required) - Measurable acceptance criteria
- `out_of_scope` (string, optional) - What this proposal will NOT do
- `references` (object[], optional) - Links with `title` and `url`

### tasks.md.hbs

- `name` (string, required) - Same as proposal.md
- `prerequisites` (string[], optional) - Pre-conditions to verify
- `steps` (object[], required) - Implementation steps with:
  - `title` - Step name
  - `description` - What to do
  - `files` - Files to modify
  - `changes` - Specific changes
- `verification` (string[], required) - Final checks

### tests.md.hbs

- `name` (string, required) - Same as proposal.md
- `unit_tests` (string[], optional) - Function/component tests
- `integration_tests` (string[], optional) - Component interaction tests
- `e2e_tests` (string[], optional) - Full flow tests
- `manual_tests` (string[], optional) - Manual verification steps
- `edge_cases` (string[], optional) - Boundary conditions
- `commands` (object[], optional) - Test commands with `description` and `command`

### specs.md.hbs

- `name` (string, required) - Same as proposal.md
- `modified_specs` (object[], optional) - Specs to update with `name`, `slug`, `change_type`, `description`
- `new_specs` (object[], optional) - New specs with `name`, `purpose`
- `deprecated_specs` (object[], optional) - Deprecated specs with `name`, `reason`, `replacement`
- `no_changes` (object[], optional) - Unaffected specs with `name`, `reason`

## Output

Create `.agentic/changes/<name>/` with all four rendered markdown files.

## Rules

- proposal.md is non-technical (what, not how)
- tasks.md is technical (how to implement)
- All files must use the same `name` value
- Omit empty sections or write "N/A"
- Link to existing specs in `.agentic/specs/` if affected
- Ask clarifying questions if the request is ambiguous
