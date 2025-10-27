# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a local folder synchronization tool built around `rsync`, designed for reliable local backups between disks. It provides a simple, dependable wrapper for rsync that's ideal for:

- Backing up data between local drives (e.g., external HDDs/SSDs)
- Data reorganization across volumes
- Creating offline redundancy copies
- Maintaining synchronized copies for disaster recovery

The tool prioritizes safety with dry-run testing, detailed logging, and resumable transfers.

## Key Architecture

The main component is the sync script (referenced as `sync-folders.sh` in documentation, implemented in `script.sh`), which wraps rsync with enhanced functionality:

### Core Features

- **Dry-run mode** (`DRY_RUN=1`) - Shows what would be copied/deleted without making any changes. This is the recommended first step before any actual sync operation.

- **Mirror mode** (`MIRROR=1`) - Creates an exact mirror of the source at the destination by deleting files that no longer exist in the source. Use with extreme caution as this is destructive.

- **Exclusions system** - Supports `.rsync-ignore` files with patterns for files/directories to skip (e.g., `.DS_Store`, `node_modules/`, `.git/`, temporary files). Path specified via `EXCLUDES_FILE` environment variable.

- **Partial transfer resumption** - Uses `.rsync-partial` directory in the destination to store incomplete files. If interrupted (Ctrl+C), the next run automatically resumes from where it left off.

- **Automatic logging** - Every execution creates a timestamped log file in `~/rsync-logs/` with format `YYYY-MM-DD_HH-MM-SS_sync.log`. Logs include progress, changed files, and transfer statistics for audit trails.

### Rsync Optimization Strategy

The script is optimized for **local disk-to-disk transfers**, not network operations:

- **Avoid compression** - Adds CPU overhead with no benefit for local transfers
- **Avoid checksums** - Not needed for local copies, significantly slows down operations
- **Use archive mode** - Preserves permissions, timestamps, symlinks, and other metadata
- **Human-readable output** - Shows file sizes in KB/MB/GB for better monitoring

## Directory Structure

```
source/       → Test source directory for rsync operations (currently empty)
destination/  → Test destination directory for rsync operations (currently empty)
script.sh     → Main sync script implementation
README.txt    → Project documentation (originally in Portuguese)
.rsync-ignore → (optional) Pattern file for excluding files/directories from sync
```

## Development Commands

### Prerequisites

Ensure modern rsync is installed (especially on macOS where the system version is outdated):

```bash
brew install rsync
```

### Testing the Script

**Always start with dry-run mode:**

```bash
# Simulate sync showing what would change
DRY_RUN=1 ./script.sh /path/to/source /path/to/destination
```

**Standard sync (additive only, no deletions):**

```bash
# Copy new/modified files, keep existing files in destination
./script.sh /path/to/source /path/to/destination
```

**Mirror mode (destructive):**

```bash
# Make destination identical to source (deletes extra files)
MIRROR=1 ./script.sh /path/to/source /path/to/destination
```

**With exclusions file:**

```bash
# Use custom exclusion patterns
EXCLUDES_FILE=~/.rsync-ignore ./script.sh /path/to/source /path/to/destination
```

**Combined example:**

```bash
# Dry-run test with exclusions before actual sync
DRY_RUN=1 EXCLUDES_FILE=~/.rsync-ignore ./script.sh /path/to/source /path/to/destination
```

### Local Testing Workflow

Use the included `source/` and `destination/` directories for safe testing:

```bash
# Set up test environment
echo "test content" > source/testfile.txt
mkdir source/subdir
echo "nested file" > source/subdir/nested.txt

# Test with dry-run
DRY_RUN=1 ./script.sh source/ destination/

# Execute actual sync
./script.sh source/ destination/

# Verify results
ls -R destination/
```

### Practical Use Cases

**Backup to multiple external drives:**

```bash
# Create redundant backups on two separate drives
./script.sh ~/Documents /Volumes/BackupDisk1/Documents
./script.sh ~/Documents /Volumes/BackupDisk2/Documents
```

**Safe verification before sync:**

```bash
# Check what would change with exclusions
DRY_RUN=1 EXCLUDES_FILE=~/.rsync-ignore ./script.sh ~/Projects /Volumes/Backup/Projects
```

## Implementation Requirements

The script must implement the following behavior:

1. **Argument validation**
   - Accept exactly two positional arguments: source path and destination path
   - Verify source directory exists before proceeding
   - Create destination directory if it doesn't exist

2. **Rsync invocation**
   - Use archive mode (`-a`) to preserve all file attributes
   - Enable verbose output (`-v`) for user feedback
   - Use human-readable sizes (`-h`) for progress display
   - Show progress during transfer (`--progress`)
   - Use partial directory for resumable transfers (`--partial-dir=.rsync-partial`)

3. **Environment variable support**
   - `DRY_RUN=1` → Add `--dry-run` flag to rsync
   - `MIRROR=1` → Add `--delete` flag to rsync (with warning message)
   - `EXCLUDES_FILE=/path/to/file` → Add `--exclude-from=/path/to/file` to rsync

4. **Logging system**
   - Create `~/rsync-logs/` directory if it doesn't exist
   - Generate timestamp-based log filename: `YYYY-MM-DD_HH-MM-SS_sync.log`
   - Capture all rsync output to log file using `tee` (show on screen and save to file)
   - Include transfer statistics in log

5. **User experience**
   - Display clear messages about operation mode (dry-run, mirror, standard)
   - Show the full rsync command being executed
   - Indicate log file location at start and end
   - Warn prominently when MIRROR mode is used

6. **Error handling**
   - Exit with error if source doesn't exist
   - Exit with error if rsync command fails
   - Preserve rsync exit codes for scripting

## Example .rsync-ignore File

Create `~/.rsync-ignore` with common exclusion patterns:

```
# System files
.DS_Store
Thumbs.db
desktop.ini

# Development artifacts
node_modules/
.venv/
__pycache__/
.cache/
*.pyc
.git/
.svn/

# Temporary files
*.tmp
*.temp
.Trashes
.Spotlight-V100
.fseventsd

# Build outputs
dist/
build/
target/
```

## Best Practices

- **File systems**: Optimized for reliable file systems like APFS, EXT4, or NTFS
- **Safety first**: Always run with `DRY_RUN=1` before actual sync to verify changes
- **Dual backups**: Maintain at least two physical copies on separate drives
- **Regular verification**: Use `diskutil verifyVolume` (macOS) or `fsck` (Linux) to check disk health
- **Log retention**: Keep logs for audit trails and troubleshooting
- **Interruption handling**: Safe to interrupt with Ctrl+C - transfers resume automatically
- **Mirror mode caution**: Only use `MIRROR=1` when you explicitly want to delete files in destination