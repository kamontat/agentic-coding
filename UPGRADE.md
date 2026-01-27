# Upgrade Guide

This guide explains how to upgrade the Agentic Coding Framework to a newer version.

## Check Current Version

Your current framework version is stored in `.agentic/version.txt`:

```bash
cat .agentic/version.txt
```

## Find Available Versions

### View All Releases

Visit the releases page:
- https://github.com/anthropics/agentic-coding/releases

Or use the GitHub CLI:

```bash
gh release list --repo anthropics/agentic-coding
```

### View Latest Version

```bash
gh release view --repo anthropics/agentic-coding --json tagName -q '.tagName'
```

## Upgrade Process

### Step 1: Backup Current Configuration

Before upgrading, backup your customized files:

```bash
# Backup your CONSTITUTION.md (contains your project rules)
cp .agentic/memories/CONSTITUTION.md .agentic/memories/CONSTITUTION.md.backup

# Backup any custom memory files
cp .agentic/memories/*.md /tmp/agentic-backup/

# Backup AGENTS.md if customized
cp AGENTS.md AGENTS.md.backup
```

### Step 2: Download Target Version

#### Option A: Download Specific Release

```bash
# Replace v1.2.0 with your target version
gh release download v1.2.0 --repo anthropics/agentic-coding --archive=tar.gz

# Extract
tar -xzf agentic-coding-1.2.0.tar.gz
```

#### Option B: Clone and Checkout Version

```bash
# Clone to temporary directory
git clone https://github.com/anthropics/agentic-coding.git /tmp/agentic-coding

# Checkout specific version
cd /tmp/agentic-coding
git checkout v1.2.0
```

### Step 3: Update Framework Files

Copy the updated framework files to your repository:

```bash
# Set source directory (adjust based on Step 2)
SOURCE="/tmp/agentic-coding"

# Update templates (safe to overwrite)
cp -r $SOURCE/.agentic/templates/ .agentic/templates/

# Update framework documentation
cp $SOURCE/.agentic/README.md .agentic/README.md

# Update prompt files
cp $SOURCE/.github/prompts/agentic.*.prompt.md .github/prompts/

# Update version file
cp $SOURCE/.agentic/version.txt .agentic/version.txt
```

### Step 4: Merge Configuration Changes

Check if CONSTITUTION.md template has new sections:

```bash
# Compare your backup with the new template
diff .agentic/memories/CONSTITUTION.md.backup $SOURCE/.agentic/memories/CONSTITUTION.md
```

Manually merge any new sections while preserving your custom rules.

### Step 5: Review Breaking Changes

Check the changelog for breaking changes:

```bash
# View release notes
gh release view v1.2.0 --repo anthropics/agentic-coding

# Or view CHANGELOG.md
cat $SOURCE/CHANGELOG.md
```

### Step 6: Verify Upgrade

Confirm the upgrade was successful:

```bash
# Check version
cat .agentic/version.txt

# Verify directory structure
ls -la .agentic/
ls -la .agentic/templates/plans/
ls -la .agentic/templates/specs/
ls -la .github/prompts/
```

### Step 7: Test the Framework

Run a quick test to ensure everything works:

```
/agentic.0.initiate Test framework upgrade
```

### Step 8: Cleanup

Remove backup files after confirming the upgrade:

```bash
rm -f .agentic/memories/CONSTITUTION.md.backup
rm -f AGENTS.md.backup
rm -rf /tmp/agentic-coding
rm -rf /tmp/agentic-backup
```

## Files Reference

### Always Update (Safe to Overwrite)

These files contain no user customization:

| File/Directory | Description |
|----------------|-------------|
| `.agentic/templates/` | All template files |
| `.agentic/README.md` | Framework documentation |
| `.agentic/version.txt` | Version tracking |
| `.github/prompts/agentic.*.prompt.md` | Phase prompt files |

### Merge Carefully (Contains User Data)

These files may contain your customizations:

| File | Description |
|------|-------------|
| `.agentic/memories/CONSTITUTION.md` | Project-specific rules |
| `.agentic/memories/*.md` | Custom memory files |
| `AGENTS.md` | Repository agent configuration |

### Never Overwrite (User Data Only)

These directories contain your project data:

| Directory | Description |
|-----------|-------------|
| `.agentic/plans/` | Active plans |
| `.agentic/specs/` | Canonical specifications |

## Upgrade Script

For convenience, here's a complete upgrade script:

```bash
#!/bin/bash
set -e

# Configuration
TARGET_VERSION="${1:-latest}"
REPO="anthropics/agentic-coding"

echo "Upgrading Agentic Coding Framework to $TARGET_VERSION..."

# Step 1: Backup
echo "Creating backups..."
mkdir -p /tmp/agentic-backup
cp .agentic/memories/CONSTITUTION.md /tmp/agentic-backup/ 2>/dev/null || true
cp AGENTS.md /tmp/agentic-backup/ 2>/dev/null || true

# Step 2: Download
echo "Downloading $TARGET_VERSION..."
if [ "$TARGET_VERSION" = "latest" ]; then
  gh release download --repo $REPO --archive=tar.gz -D /tmp
else
  gh release download $TARGET_VERSION --repo $REPO --archive=tar.gz -D /tmp
fi

# Extract (find the downloaded file)
ARCHIVE=$(ls /tmp/agentic-coding-*.tar.gz | head -1)
tar -xzf "$ARCHIVE" -C /tmp
SOURCE=$(ls -d /tmp/agentic-coding-*/ | head -1)

# Step 3: Update files
echo "Updating framework files..."
cp -r "$SOURCE/.agentic/templates/" .agentic/templates/
cp "$SOURCE/.agentic/README.md" .agentic/README.md
cp "$SOURCE/.agentic/version.txt" .agentic/version.txt
cp "$SOURCE/.github/prompts/agentic."*.prompt.md .github/prompts/

# Step 4: Show version
echo "Upgrade complete!"
echo "New version: $(cat .agentic/version.txt)"
echo ""
echo "Remember to:"
echo "  1. Review changes in CONSTITUTION.md template"
echo "  2. Check release notes for breaking changes"
echo "  3. Test with: /agentic.0.initiate"

# Cleanup
rm -rf "$SOURCE" "$ARCHIVE"
```

Save as `upgrade-agentic.sh` and run:

```bash
# Upgrade to latest
./upgrade-agentic.sh

# Upgrade to specific version
./upgrade-agentic.sh v1.2.0
```

## Rollback

If you need to rollback to a previous version:

### Step 1: Restore Backups

```bash
# Restore CONSTITUTION.md
cp /tmp/agentic-backup/CONSTITUTION.md .agentic/memories/

# Restore AGENTS.md
cp /tmp/agentic-backup/AGENTS.md ./
```

### Step 2: Download Previous Version

Follow the upgrade process using your previous version number.

### Step 3: Verify Rollback

```bash
cat .agentic/version.txt
```

## Version Compatibility

| Framework Version | Min. Required |
|-------------------|---------------|
| 1.x | Git, AI assistant with prompt support |

## Troubleshooting

### Templates not working after upgrade

Ensure all template files were copied:

```bash
ls .agentic/templates/plans/
# Should show: proposal.md.hbs, tasks.md.hbs, tests.md.hbs, specs.md.hbs

ls .agentic/templates/specs/
# Should show: spec.md.hbs, changelog.md.hbs
```

### Prompts not recognized after upgrade

Verify prompt files exist and have correct names:

```bash
ls .github/prompts/agentic.*.prompt.md
```

### Version file missing

Create it manually:

```bash
echo "1.0.0" > .agentic/version.txt
```

## Resources

- [Release Notes](https://github.com/anthropics/agentic-coding/releases)
- [Changelog](CHANGELOG.md)
- [Installation Guide](INSTALL.md)
- [Framework Documentation](.agentic/README.md)
