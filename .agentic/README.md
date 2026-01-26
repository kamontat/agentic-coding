# Agentic Coding

This directory contains the agentic coding framework for AI-assisted development.

## Directory Structure

```
.agentic/
├── changes/            # Active proposals and changes
│   └── <name>/         # Each proposal has its own directory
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
    ├── changes/        # Templates for proposals
    └── specs/          # Templates for specifications
```

## Workflow

Use the following commands (GitHub Copilot slash commands):

| Phase | Command | Description |
|-------|---------|-------------|
| 0 | `/agentic.0.initiate` | Initialize agentic coding framework |
| 1a | `/agentic.1-a.create-proposal <text>` | Create a new proposal |
| 1b | `/agentic.1-b.revise-proposal <text>` | Revise proposal until approved *(optional)* |
| 2a | `/agentic.2-a.prototype [proposal]` | Implement minimum viable code |
| 2b | `/agentic.2-b.refine <text>` | Iterate on the implementation *(optional)* |
| 3 | `/agentic.3.archive` | Archive proposal and update specs |
| 4 | `/agentic.4.finalize` | Update docs and commit |

**Note:** Phases 1b and 2b are optional. Skip them if the result from 1a or 2a already meets expectations.

### Workflow Diagram

```
0. Initiate
     ↓
1a. Create Proposal → [1b. Revise Proposal] (optional, loop until approved)
     ↓
2a. Prototype → [2b. Refine] (optional, loop until done)
     ↓
3. Archive
     ↓
4. Finalize
```

## Conventions

- **Changes** must always link to affected specs
- **Specs** are the single source of truth for requirements
- Proposal names: max 6 words, dash-separated (e.g., `add-user-auth`)
- Spec names: max 4 words, dash-separated (e.g., `user-auth`)
