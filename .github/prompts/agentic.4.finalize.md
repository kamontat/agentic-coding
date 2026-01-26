# Finalize Phase

Update documentation and create git commit.

## User Input

None required by default. This phase uses context from the conversation and git state.

**Before proceeding:** Check if user provided any of the following:
- Custom commit message → Use it instead of generating one
- Specific files to include/exclude → Respect these constraints
- Request to skip documentation updates → Skip doc updates
- Request to push to remote → Include push after commit

If user input conflicts with best practices (e.g., committing sensitive data), warn them before proceeding.

## Instructions

1. **Read all memory files** in `.agentic/memories/` directory
2. **Review all changes** made during this session
   - Run `git status` to see modified files
   - Run `git diff` to understand all modifications
3. **Identify documentation updates** needed:
   - README.md - If public API or usage changed
   - docs/ - If detailed documentation needs updates
   - CHANGELOG.md - If project maintains a changelog
   - Other documentation files as appropriate
4. **Update documentation** with clear, concise content
5. **Stage changes** selectively (avoid staging unrelated files)
6. **Create git commit** with a descriptive message

## Documentation Guidelines

### When to Update README.md

- New features that affect how users interact with the project
- Changed installation or setup steps
- New or modified CLI commands or API endpoints
- Changed configuration options
- New dependencies that users need to install

### When to Update docs/

- Detailed API documentation changes
- New guides or tutorials needed
- Architecture documentation affected
- Configuration reference updates

### When NOT to Update Documentation

- Internal refactoring with no external impact
- Bug fixes that don't change expected behavior
- Test-only changes
- Code style or formatting changes

## Commit Message Format

Follow conventional commits if the project uses them, otherwise use clear descriptive messages:

```
<type>: <short summary>

<optional body explaining what and why>

Co-Authored-By: Claude <noreply@anthropic.com>
```

Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`

Example:
```
feat: add user authentication system

Implement login/register with JWT tokens.
- Add User model and auth service
- Create login/register API endpoints
- Add session management middleware

Proposal: add-user-auth

Co-Authored-By: Claude <noreply@anthropic.com>
```

## Pre-Commit Checklist

Before committing, verify:

- [ ] All tests pass
- [ ] No unintended files are staged
- [ ] Commit message accurately describes changes
- [ ] Documentation reflects current behavior
- [ ] No sensitive data (keys, passwords) in commit

## Output

- Updated documentation (if applicable)
- Git commit with all changes
- Summary of what was committed

## Rules

- Only update documentation directly affected by the changes
- Do not add unnecessary documentation
- Write clear, concise commit messages
- Always include "Co-Authored-By" for AI-assisted work
- Do not push to remote unless explicitly requested
- Follow repository's existing commit message conventions
- Stage files selectively - avoid `git add .` if there are unrelated changes
- If unsure about documentation updates, ask user
