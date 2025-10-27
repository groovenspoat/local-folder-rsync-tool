# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a local folder synchronization tool built around `rsync`, designed for reliable local backups between disks. The project is written in Portuguese and targets macOS users (though it works on any Unix-like system with rsync).

## Key Architecture

The main component is `sync-folders.sh` (referenced in README.txt but may need to be created in `script.sh`), which wraps rsync with:

- **Dry-run mode** (`DRY_RUN=1`) - Simulation without file changes
- **Mirror mode** (`MIRROR=1`) - Deletes files in destination that don't exist in source (use with caution)
- **Exclusions** - Via `.rsync-ignore` file (can be specified with `EXCLUDES_FILE` env var)
- **Partial transfer resumption** - Uses `.rsync-partial` directory for interrupted transfers
- **Automatic logging** - Stores logs in `~/rsync-logs/` with timestamp-based filenames

## Directory Structure

```
source/       → Test source directory for rsync operations
destination/  → Test destination directory for rsync operations
script.sh     → Main sync script (may need implementation)
README.txt    → Portuguese documentation
```

## Development Commands

### Testing the script

```bash
# Dry run (safe simulation)
DRY_RUN=1 ./script.sh /path/to/source /path/to/destination

# Actual sync (no deletions)
./script.sh /path/to/source /path/to/destination

# Mirror mode (with deletions - use carefully)
MIRROR=1 ./script.sh /path/to/source /path/to/destination

# With exclusions file
EXCLUDES_FILE=~/.rsync-ignore ./script.sh /path/to/source /path/to/destination
```

### Local testing

Use the included `source/` and `destination/` directories for safe testing:

```bash
# Create test files
echo "test" > source/testfile.txt

# Test sync
DRY_RUN=1 ./script.sh source/ destination/
```

## Implementation Requirements

The script should:

1. Accept two positional arguments: source and destination paths
2. Use rsync with appropriate flags for local sync (archive, verbose, human-readable)
3. Support environment variables: `DRY_RUN`, `MIRROR`, `EXCLUDES_FILE`
4. Create and use `~/rsync-logs/` directory with timestamped log files
5. Use `.rsync-partial` for resumable transfers
6. Validate that source directory exists before syncing
7. Use modern rsync (recommend Homebrew version on macOS: `brew install rsync`)

## Important Notes

- **Language**: All user-facing text should be in Portuguese
- **Safety**: Always recommend testing with `DRY_RUN=1` before actual sync
- **MIRROR mode**: Should include a warning as it deletes files
- **Target audience**: macOS users primarily, but should work on any Unix-like system
- **File systems**: Optimized for local disks (APFS, EXT4), not network transfers