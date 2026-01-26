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

1. `/agentic.0.initiate` - Initialize agentic coding framework
2. `/agentic.1.propose <text>` - Create a new proposal
3. `/agentic.2-a.prototype [proposal]` - Implement minimum viable code
4. `/agentic.2-b.refine <text>` - Iterate on the implementation
5. `/agentic.3.archive` - Archive proposal and update specs
6. `/agentic.4.finalize` - Update docs and commit

## Conventions

- **Changes** must always link to affected specs
- **Specs** are the single source of truth for requirements
- Proposal names: max 6 words, dash-separated (e.g., `add-user-auth`)
- Spec names: max 4 words, dash-separated (e.g., `user-auth`)
