# Agentic Coding

This directory contains the agentic coding framework for AI-assisted development.

## Directory Structure

```
.agentic/
├── changes/            # Active plans and changes
│   └── <name>/         # Each plan has its own directory
│       ├── proposal.md # Objective and requirements (non-technical)
│       ├── tasks.md    # Technical implementation steps
│       ├── tests.md    # Test plan
│       └── specs.md    # Affected specifications
├── specs/              # Canonical specifications (source of truth)
│   └── <name>/         # Each spec has its own directory
│       ├── spec.md     # Purpose and requirements
│       └── changelog.md# History of changes
├── memories/           # AI memory and rules
│   ├── CONSTITUTION.md # Rules AI must always follow
│   └── <name>.md       # Additional memory files
└── templates/          # Templates for new files
    ├── changes/        # Templates for plans
    └── specs/          # Templates for specifications
```

## Workflow

Use the following commands (GitHub Copilot slash commands):

- `/agentic.0.initiate <text>` - Initialize agentic coding framework
- `/agentic.1-a.create-plan <text>` - Create a new plan
- `/agentic.1-b.refine-plan <text>` - Refine plan until approved *(optional)*
- `/agentic.2-a.build-app [plan]` - Implement minimum viable code
- `/agentic.2-b.iterate-app <text>` - Iterate on the implementation *(optional)*
- `/agentic.3.archive [plan]` - Archive plan and update specs
- `/agentic.4.deploy` - Update docs and commit

**Note:** Phases 1b and 2b are optional. Skip them if the result from 1a or 2a already meets expectations.

### Workflow Diagram

```
0. Initiate
     ↓
1a. Create Plan → [1b. Refine Plan] (optional, loop until approved)
     ↓
2a. Build App → [2b. Iterate App] (optional, loop until done)
     ↓
3. Archive
     ↓
4. Deploy
```

## Conventions

- **Changes** must always link to affected specs
- **Specs** are the single source of truth for requirements
- Plan names: max 6 words, dash-separated (e.g., `add-user-auth`)
- Spec names: max 4 words, dash-separated (e.g., `user-auth`)
