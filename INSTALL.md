# Installation Guide

This guide explains how to install the Agentic Coding Framework in any repository.

## Prerequisites

- Git must be initialized in your repository (`.git/` directory exists)
- An AI assistant that supports prompt files (e.g., Claude, GitHub Copilot)

## Installation Methods

### Method 1: Quick Start (Recommended)

Copy the framework files from this repository to your target repository.

#### Step 1: Clone or Download

```bash
# Clone this repository
git clone https://github.com/anthropics/agentic-coding.git

# Or download as ZIP from:
# https://github.com/anthropics/agentic-coding/archive/refs/heads/main.zip
```

#### Step 2: Copy Framework Files

Copy these directories to your target repository:

```bash
# Copy the .agentic directory (templates, memories, documentation)
cp -r agentic-coding/.agentic /path/to/your/repo/

# Copy the prompt files
mkdir -p /path/to/your/repo/.github/prompts
cp agentic-coding/.github/prompts/agentic.*.prompt.md /path/to/your/repo/.github/prompts/
```

#### Step 3: Initialize the Framework

In your target repository, run the initiate command with your AI assistant:

```
/agentic.0.initiate Analyze this repository and set up the agentic framework
```

This will:
- Analyze your repository structure
- Create `AGENTS.md` in the root directory
- Configure `.agentic/memories/CONSTITUTION.md` with project-specific rules

### Method 2: Manual Setup

If you prefer to set up manually, create the following structure:

#### Step 1: Create Directory Structure

```bash
mkdir -p .agentic/{plans,specs,memories,templates/{plans,specs}}
mkdir -p .github/prompts
```

#### Step 2: Download Required Files

Download these files from the repository:

| File | Description | Link |
|------|-------------|------|
| `.agentic/README.md` | Framework documentation | [View](.agentic/README.md) |
| `.agentic/memories/CONSTITUTION.md` | AI rules template | [View](.agentic/memories/CONSTITUTION.md) |
| `.agentic/templates/plans/proposal.md.hbs` | Plan proposal template | [View](.agentic/templates/plans/proposal.md.hbs) |
| `.agentic/templates/plans/tasks.md.hbs` | Plan tasks template | [View](.agentic/templates/plans/tasks.md.hbs) |
| `.agentic/templates/plans/tests.md.hbs` | Plan tests template | [View](.agentic/templates/plans/tests.md.hbs) |
| `.agentic/templates/plans/specs.md.hbs` | Affected specs template | [View](.agentic/templates/plans/specs.md.hbs) |
| `.agentic/templates/specs/spec.md.hbs` | Spec template | [View](.agentic/templates/specs/spec.md.hbs) |
| `.agentic/templates/specs/changelog.md.hbs` | Spec changelog template | [View](.agentic/templates/specs/changelog.md.hbs) |

#### Step 3: Download Prompt Files

Download all prompt files to `.github/prompts/`:

| Phase | File | Description | Link |
|-------|------|-------------|------|
| 0 | `agentic.0.initiate.prompt.md` | Initialize framework | [View](.github/prompts/agentic.0.initiate.prompt.md) |
| 1a | `agentic.1-a.create-plan.prompt.md` | Create new plan | [View](.github/prompts/agentic.1-a.create-plan.prompt.md) |
| 1b | `agentic.1-b.refine-plan.prompt.md` | Refine existing plan | [View](.github/prompts/agentic.1-b.refine-plan.prompt.md) |
| 2a | `agentic.2-a.build-app.prompt.md` | Implement plan | [View](.github/prompts/agentic.2-a.build-app.prompt.md) |
| 2b | `agentic.2-b.iterate-app.prompt.md` | Iterate on implementation | [View](.github/prompts/agentic.2-b.iterate-app.prompt.md) |
| 3 | `agentic.3.archive.prompt.md` | Archive plan, update specs | [View](.github/prompts/agentic.3.archive.prompt.md) |
| 4 | `agentic.4.deploy.prompt.md` | Deploy and commit | [View](.github/prompts/agentic.4.deploy.prompt.md) |

#### Step 4: Create Placeholder Files

```bash
# Create .gitkeep files to preserve empty directories
touch .agentic/plans/.gitkeep
touch .agentic/specs/.gitkeep
```

#### Step 5: Initialize

Run the initiate command:

```
/agentic.0.initiate Analyze this repository and set up the agentic framework
```

## Post-Installation

### Verify Installation

Check that these files/directories exist:

```
your-repo/
├── .agentic/
│   ├── plans/
│   ├── specs/
│   ├── memories/
│   │   └── CONSTITUTION.md
│   ├── templates/
│   │   ├── plans/
│   │   │   ├── proposal.md.hbs
│   │   │   ├── tasks.md.hbs
│   │   │   ├── tests.md.hbs
│   │   │   └── specs.md.hbs
│   │   └── specs/
│   │       ├── spec.md.hbs
│   │       └── changelog.md.hbs
│   └── README.md
├── .github/
│   └── prompts/
│       ├── agentic.0.initiate.prompt.md
│       ├── agentic.1-a.create-plan.prompt.md
│       ├── agentic.1-b.refine-plan.prompt.md
│       ├── agentic.2-a.build-app.prompt.md
│       ├── agentic.2-b.iterate-app.prompt.md
│       ├── agentic.3.archive.prompt.md
│       └── agentic.4.deploy.prompt.md
└── AGENTS.md
```

### Configure CONSTITUTION.md

Edit `.agentic/memories/CONSTITUTION.md` to add your project-specific rules:

- Code style guidelines
- Testing requirements
- Documentation standards
- Git commit conventions
- Security practices

### Start Using the Framework

1. **Create a plan** for your first change:
   ```
   /agentic.1-a.create-plan Add user authentication feature
   ```

2. **Review and refine** (optional):
   ```
   /agentic.1-b.refine-plan Use JWT tokens instead of sessions
   ```

3. **Build the implementation**:
   ```
   /agentic.2-a.build-app
   ```

4. **Archive and update specs**:
   ```
   /agentic.3.archive
   ```

5. **Deploy and commit**:
   ```
   /agentic.4.deploy
   ```

## Troubleshooting

### Prompts not recognized

Ensure prompt files are in `.github/prompts/` with the correct naming convention:
- Files must end with `.prompt.md`
- Prefix must be `agentic.` followed by the phase number

### Templates not found

Verify all `.hbs` files exist in `.agentic/templates/plans/` and `.agentic/templates/specs/`.

### CONSTITUTION.md empty

Run the initiate phase to auto-generate rules based on your repository:
```
/agentic.0.initiate
```

## Resources

- [Framework Documentation](.agentic/README.md) - Complete reference guide
- [Workflow Overview](README.md#workflow) - Visual workflow diagrams
- [Naming Conventions](.agentic/README.md#naming-conventions) - Spec and plan naming rules
