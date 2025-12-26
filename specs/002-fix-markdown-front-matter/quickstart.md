# Quickstart: Fix Markdown Front Matter

## Overview
Quick guide to set up and run the front matter fixing utility.

## Prerequisites
- Python 3.8 or higher
- pip package manager

## Setup
1. Install dependencies:
   ```bash
   pip install pyyaml
   ```

## Usage

### Basic Usage
```bash
python scripts/fix-front-matter.py --directory ./docs
```

### With Specific File
```bash
python scripts/fix-front-matter.py --file ./docs/intro.md
```

### Dry Run (Preview Changes)
```bash
python scripts/fix-front-matter.py --directory ./docs --dry-run
```

### Verbose Output
```bash
python scripts/fix-front-matter.py --directory ./docs --verbose
```

## Command Options
- `--directory`: Path to directory containing markdown files (default: current directory)
- `--file`: Path to a specific markdown file to process
- `--dry-run`: Preview changes without modifying files
- `--verbose`: Show detailed processing information
- `--extensions`: Comma-separated list of file extensions to process (default: .md,.markdown)
- `--backup`: Create backup files before modifying (default: true)

## Example
```bash
# Process all markdown files in docs directory
python scripts/fix-front-matter.py --directory ./docs

# Process a single file with verbose output
python scripts/fix-front-matter.py --file ./docs/getting-started.md --verbose
```

## Expected Output
- Modified files with properly quoted front matter values
- Console output showing which files were processed
- Backup files created if `--backup` is enabled (default)