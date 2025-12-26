# Contract: Markdown Front Matter Processing API

## Overview
This contract defines the interface and behavior for the markdown front matter fixing functionality.

## CLI Interface

### Command: `fix-front-matter`
Process markdown files to fix front matter values that contain special characters.

#### Parameters
- `--directory` (optional): Directory path containing markdown files to process
  - Type: string
  - Default: Current working directory
  - Pattern: Valid file system path

- `--file` (optional): Specific markdown file to process
  - Type: string
  - Pattern: Valid file system path to .md/.markdown file

- `--dry-run` (optional): Preview changes without modifying files
  - Type: boolean
  - Default: false

- `--verbose` (optional): Show detailed processing information
  - Type: boolean
  - Default: false

- `--extensions` (optional): Comma-separated file extensions to process
  - Type: string
  - Default: ".md,.markdown"
  - Pattern: comma-separated list of extensions starting with "."

- `--backup` (optional): Create backup files before modifying
  - Type: boolean
  - Default: true

#### Input Requirements
- Input files must be valid UTF-8 encoded markdown files
- Files with front matter must have `---` delimiters at start of lines
- Front matter must be valid YAML or recoverable YAML

#### Output Specifications
- Successfully processed files with properly quoted front matter values
- Console output with processing status
- Backup files created if `--backup` is true (appends `.bak` extension)
- Error messages for invalid files

#### Error Codes
- `0`: Success - all files processed successfully
- `1`: General error - unexpected error occurred
- `2`: Invalid arguments - command line arguments are invalid
- `3`: File not found - specified file or directory doesn't exist
- `4`: Permission denied - unable to read/write files

## Library Interface

### Function: `process_markdown_file(file_path: str, dry_run: bool = False)`
Process a single markdown file to fix front matter values.

#### Parameters
- `file_path`: Path to the markdown file to process
- `dry_run`: If true, only report what would be changed without modifying

#### Returns
- `dict` with keys:
  - `success`: boolean indicating if processing was successful
  - `file_path`: path of the processed file
  - `changes_made`: boolean indicating if changes were made
  - `message`: descriptive message about the processing result

### Function: `process_directory(directory_path: str, extensions: list[str], dry_run: bool = False)`
Process all markdown files in a directory recursively.

#### Parameters
- `directory_path`: Path to the directory to process
- `extensions`: List of file extensions to process
- `dry_run`: If true, only report what would be changed without modifying

#### Returns
- `dict` with keys:
  - `total_files`: number of files processed
  - `modified_files`: number of files that had changes
  - `errors`: list of errors encountered
  - `summary`: summary of the processing operation