# Create Proposal Phase

Create a new proposal for a change request.

## User Input

The user will provide: `<text>` describing what they want to change or add.

## Prerequisites

Before proceeding, verify the following:

1. Analyze the user input to understand scope, intent, and constraints
2. If the request is ambiguous or incomplete, ask clarifying questions
3. Check that `.agentic/memories/` and `.agentic/templates/changes/` directories exist

## Instructions

1. **Read Context**
   - Read all memory files in `.agentic/memories/`
   - Read all template files in `.agentic/templates/changes/`

2. **Generate Proposal Name**
   - Create a short name (max 6 words, lowercase, dash-separated)
   - Example: `add-user-auth`, `fix-login-bug`

3. **Create Proposal Directory**
   - Create `.agentic/changes/<name>/`

4. **Process Templates**
   - Render each template and write output files:
     - `proposal.md.hbs` → `proposal.md`
     - `tasks.md.hbs` → `tasks.md`
     - `tests.md.hbs` → `tests.md`
     - `specs.md.hbs` → `specs.md`

## Template Processing

Templates use Handlebars syntax:

| Syntax | Description |
|--------|-------------|
| `{{variable}}` | Replace with value |
| `{{#each array}}...{{/each}}` | Loop over items |
| `{{this}}` | Current item in loop |
| `{{@index}}` | Current index (0-based) |
| `{{property}}` | Access object property |

Write fully rendered markdown. No raw Handlebars syntax in output files.

## Template Variables

### proposal.md.hbs

| Variable | Type | Required | Description |
|----------|------|----------|-------------|
| `name` | string | Yes | Proposal name, dash-separated |
| `objective` | string | Yes | One-sentence goal statement |
| `description` | string | Yes | User-focused explanation (non-technical) |
| `criteria` | string[] | Yes | Measurable acceptance criteria |
| `out_of_scope` | string | No | What this proposal will NOT do |
| `references` | object[] | No | Links with `title` and `url` |

### tasks.md.hbs

| Variable | Type | Required | Description |
|----------|------|----------|-------------|
| `name` | string | Yes | Same as proposal.md |
| `prerequisites` | string[] | No | Pre-conditions to verify |
| `steps` | object[] | Yes | Steps with `title`, `description`, `files`, `changes` |
| `verification` | string[] | Yes | Final checks |

### tests.md.hbs

| Variable | Type | Required | Description |
|----------|------|----------|-------------|
| `name` | string | Yes | Same as proposal.md |
| `unit_tests` | string[] | No | Function/component tests |
| `integration_tests` | string[] | No | Component interaction tests |
| `e2e_tests` | string[] | No | Full flow tests |
| `manual_tests` | string[] | No | Manual verification steps |
| `edge_cases` | string[] | No | Boundary conditions |
| `commands` | object[] | No | Commands with `description` and `command` |

### specs.md.hbs

| Variable | Type | Required | Description |
|----------|------|----------|-------------|
| `name` | string | Yes | Same as proposal.md |
| `modified_specs` | object[] | No | Specs with `name`, `slug`, `change_type`, `description` |
| `new_specs` | object[] | No | New specs with `name`, `purpose` |
| `deprecated_specs` | object[] | No | Specs with `name`, `reason`, `replacement` |
| `no_changes` | object[] | No | Unaffected specs with `name`, `reason` |

## Output

- `.agentic/changes/<name>/proposal.md`
- `.agentic/changes/<name>/tasks.md`
- `.agentic/changes/<name>/tests.md`
- `.agentic/changes/<name>/specs.md`

## Rules

- `proposal.md` is non-technical (what, not how)
- `tasks.md` is technical (how to implement)
- All files must use the same `name` value
- Omit empty sections or write "N/A"
- Link to existing specs in `.agentic/specs/` if affected
- Ask clarifying questions if the request is ambiguous
