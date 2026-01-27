# Agentic Coding Framework

A structured framework for AI-assisted software development that enforces a consistent workflow where changes are planned, implemented, tested, and documented.

## Quick Start

### Installation

See [INSTALL.md](INSTALL.md) for detailed installation instructions.

```bash
# Clone the framework
git clone https://github.com/anthropics/agentic-coding.git

# Copy to your repository
cp -r agentic-coding/.agentic /path/to/your/repo/
cp -r agentic-coding/.github/prompts /path/to/your/repo/.github/
```

### Initialize

Run the initiate command in your repository:

```
/agentic.0.initiate
```

## Usage

### Commands

| Phase | Command | Description |
|-------|---------|-------------|
| 0 | `/agentic.0.initiate` | Initialize the framework |
| 1a | `/agentic.1-a.create-plan <description>` | Create a new plan |
| 1b | `/agentic.1-b.refine-plan <feedback>` | Refine plan (optional) |
| 2a | `/agentic.2-a.build-app [plan]` | Implement the plan |
| 2b | `/agentic.2-b.iterate-app <feedback>` | Iterate on implementation (optional) |
| 3 | `/agentic.3.archive [plan]` | Archive plan and update specs |
| 4 | `/agentic.4.deploy` | Update docs and commit |

### Workflow

```
Initialize → Create Plan → Build → Archive → Deploy
                ↓              ↓
           [Refine]       [Iterate]
```

### Example

```bash
# 1. Create a plan for your change
/agentic.1-a.create-plan Add user authentication with JWT

# 2. Build the implementation
/agentic.2-a.build-app

# 3. Archive the plan and update specs
/agentic.3.archive

# 4. Commit the changes
/agentic.4.deploy
```

## Documentation

| Document | Description |
|----------|-------------|
| [Framework Guide](.agentic/README.md) | Complete reference for concepts, phases, and templates |
| [Installation](INSTALL.md) | How to install the framework |
| [Upgrade](UPGRADE.md) | How to upgrade to a new version |

## Core Concepts

- **Plans** - Temporary working documents for active development (deleted after archive)
- **Specs** - Permanent specifications that serve as the source of truth
- **Constitution** - Rules the AI must always follow in your repository

For detailed documentation on directory structure, templates, and naming conventions, see the [Framework Guide](.agentic/README.md).

## License

MIT
