# 🌀 Sync Folders – Local Backup with `rsync`

A **simple and reliable** script for synchronizing files between two local folders — perfect for backups between disks, data reorganization, and offline redundancy.

---

## ⚙️ Installation

### 1. Install Modern rsync

Ensure you have `rsync` installed. On macOS, the system version is outdated, so install the modern version via Homebrew:

```bash
brew install rsync
```

On Linux, rsync is typically pre-installed. Verify with:

```bash
rsync --version
```

### 2. Set Up the Script

Place the `script.sh` file in an accessible directory and make it executable:

```bash
chmod +x script.sh
```

---

## 🚀 Basic Usage

### 1. Dry-Run Mode (Simulate Without Changes)

**Always test first!** Before copying anything, run a simulation to see what would be changed:

```bash
DRY_RUN=1 ./script.sh /path/to/source /path/to/destination
```

The script shows what **would be copied or deleted** without actually modifying any files. This is the safest way to verify your sync operation.

---

### 2. Standard Sync (Copy Files)

Execute the actual synchronization (adds new/modified files without deleting anything in the destination):

```bash
./script.sh /path/to/source /path/to/destination
```

This mode is **non-destructive** — existing files in the destination remain untouched unless they need updating.

---

### 3. Mirror Mode (Exact Copy with Deletions)

**⚠️ Use with extreme caution!** This makes the destination identical to the source by deleting files that no longer exist in the source:

```bash
MIRROR=1 ./script.sh /path/to/source /path/to/destination
```

**Warning:** Mirror mode is destructive. Any files in the destination that aren't in the source will be permanently deleted.

---

## 🔍 Exclusion Files

Create a `.rsync-ignore` file to define exclusion patterns for files and directories you want to skip:

```
# System files
.DS_Store
Thumbs.db
desktop.ini

# Development artifacts
node_modules/
.venv/
__pycache__/
.git/
.svn/

# Temporary files
*.tmp
*.temp
.cache/
```

Then pass it to the script:

```bash
EXCLUDES_FILE=~/.rsync-ignore ./script.sh /path/to/source /path/to/destination
```

This prevents unnecessary files from being copied, saving time and space.

---

## ⏸️ Interrupt and Resume

- **Safe to interrupt:** Press **Ctrl + C** at any time to stop the process.
- **Auto-resume:** Incomplete files are saved in the `.rsync-partial` directory, and the sync automatically resumes from where it left off on the next run.

This feature is especially useful for large transfers that may take hours or need to be paused.

---

## 🧾 Logging and Audit Trails

Every execution creates a timestamped log file in `~/rsync-logs/` with the format:

```
YYYY-MM-DD_HH-MM-SS_sync.log
```

The log contains:
- Progress information
- List of changed files
- Transfer statistics (speed, total size, number of files)
- Any errors or warnings

These logs are invaluable for troubleshooting and maintaining an audit trail of your backups.

---

## 💡 Practical Examples

### Backup to Multiple External Drives

Create redundant backups on separate physical drives for maximum safety:

```bash
./script.sh ~/Documents /Volumes/BackupDisk1/Documents
./script.sh ~/Documents /Volumes/BackupDisk2/Documents
```

### Safe Pre-Sync Verification

Check what would change before executing the actual sync:

```bash
DRY_RUN=1 EXCLUDES_FILE=~/.rsync-ignore ./script.sh ~/Projects /Volumes/Backup/Projects
```

### Incremental Backup Strategy

Regular incremental backups with exclusions:

```bash
# Daily backup script
EXCLUDES_FILE=~/.rsync-ignore ./script.sh ~/important-data /Volumes/Backup/important-data
```

### Local Disk Reorganization

Move data between internal drives while preserving all attributes:

```bash
./script.sh /Volumes/OldDrive/Data /Volumes/NewDrive/Data
```

---

## 🧠 Best Practices and Recommendations

### File Systems
- Use reliable file systems: **APFS** (macOS), **EXT4** (Linux), or **NTFS** (Windows)
- Avoid FAT32 due to file size limits and lack of metadata support

### Optimization for Local Transfers
- **Avoid** `--compress` on local disks (adds CPU overhead with no benefit)
- **Avoid** `--checksum` on local disks (significantly slower, unnecessary for local copies)
- The script is optimized for speed on local disk-to-disk transfers

### Disk Health Monitoring
- **macOS:** `diskutil verifyVolume /Volumes/YourDisk`
- **Linux:** `fsck /dev/sdX` (run from recovery/live environment)
- Check S.M.A.R.T. status regularly: `smartctl -a /dev/sdX`

### Backup Strategy
- **3-2-1 Rule:** Keep 3 copies of data, on 2 different media types, with 1 offsite
- Never rely on a single backup disk — hardware fails
- Test your backups by periodically restoring files
- Store backup drives in different physical locations when possible

### Security Considerations
- Review exclusion patterns to ensure sensitive files aren't accidentally skipped
- Verify destination paths before running mirror mode
- Keep backup drives encrypted if they contain sensitive data

---

## 📦 Project Structure

```
script.sh         → Main synchronization script
README.txt        → This documentation file
.rsync-ignore     → (Optional) Exclusion patterns file
source/           → Test source directory
destination/      → Test destination directory
CLAUDE.md         → Developer documentation for Claude Code
```

---

## 🚦 Quick Reference

| Command | Purpose |
|---------|---------|
| `DRY_RUN=1 ./script.sh src dst` | Simulate without changes |
| `./script.sh src dst` | Standard sync (non-destructive) |
| `MIRROR=1 ./script.sh src dst` | Mirror mode (with deletions) |
| `EXCLUDES_FILE=file ./script.sh src dst` | Sync with exclusions |

---

## 🆘 Troubleshooting

### "rsync: command not found"
Install rsync: `brew install rsync` (macOS) or `apt install rsync` (Debian/Ubuntu)

### "Permission denied" errors
Ensure you have read access to source and write access to destination. May need `sudo` for system directories.

### Sync is very slow
- Check if destination disk is failing (run disk health checks)
- Ensure USB/SATA connection is stable
- Avoid network-mounted drives for best performance

### Files not syncing
- Check if files are excluded by patterns in `.rsync-ignore`
- Verify file permissions on both source and destination
- Check available disk space on destination

---

## 📜 License

MIT License © 2025 — Alexandre Andrade (groovenspoat)

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED.
