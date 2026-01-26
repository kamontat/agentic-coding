# Initiate Phase

Initialize the agentic coding environment for a new or existing repository.

## User Input

The user will provide: `<text>` indicating the desire to initialize the framework, and potentially a description of the project if it's new.

**Before proceeding:** Analyze the repository state and user input. If the repository is empty and the user hasn't provided a description, ask for one.

## Instructions

1. **Validate Environment**
   - Check if the `.git` directory exists. If not, **stop and ask the user** to initialize git first (or offer to do it).
   - Check if `AGENTS.md` and `.agentic/memories/CONSTITUTION.md` already exist.
   - If they exist, **stop and ask the user** for confirmation to re-initialize. Warn them that this might overwrite existing documentation.

2. **Analyze the Repository**
   - Read `README.md` and project configuration files (e.g., `package.json`, `Cargo.toml`, `requirements.txt`) to understand the project domain.
   - If the repository is empty or context is insufficient, **ask the user** for a brief description of the project and its goals.

3. **Initiate Constitution**
   - Check if `.agentic/memories/CONSTITUTION.md` exists.
   - If it exists, read it to understand the project's core rules.
   - If it does **not** exist:
     - Ask the user for their preferred coding style, language-specific conventions, and any hard constraints.
     - Create `.agentic/memories/CONSTITUTION.md` summarizing these rules.

4. **Create AGENTS.md**
   - Create (or overwrite) a file named `AGENTS.md` in the root directory.
   - This file serves as the manual for the agentic framework in this specific repository.
   - It must include the content described in the "AGENTS.md Content" section below.

## AGENTS.md Content

The `AGENTS.md` file should contain the following structure and information:

- **Introduction**: Briefly explain that this repository uses an agentic workflow.
- **Framework Usage**:
  - Explain how to use the prompts located in `.github/prompts/`.
  - List the available prompts (e.g., `Initiate`, `Proposal`, `Prototype`, `Refinement`, `Archive`, `Finalize`) and when to use them.
- **File Structure**:
  - Explain the purpose of the `.agentic/` directory:
    - `memories/`: Long-term rules and context (CONSTITUTION).
    - `changes/`: Active change requests (proposals, tasks, specs, tests).
    - `specs/`: System specifications and changelogs.
    - `templates/`: Handlebars templates for generating change artifacts.
- **Workflow**:
  - Describe the standard lifecycle:
    1.  **Initiate**: Initialize context.
    2.  **Proposal**: Define a change (creates files in `.agentic/changes/`).
    3.  **Prototype/Refinement**: Implement code based on the proposal.
    4.  **Finalize**: Merge changes and update specs/changelog.
    5.  **Archive**: Move completed changes to archive.

## Rules

- Do not proceed with code changes in this phase; focus on setup and documentation.
- Ensure `AGENTS.md` is formatted clearly with Markdown.
- If `CONSTITUTION.md` needs to be created, ensure it is comprehensive enough to guide future coding tasks.
