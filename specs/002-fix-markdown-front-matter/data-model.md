# Data Model: Fix Markdown Front Matter

## Overview
This document defines the data structures and entities involved in fixing Markdown front matter values.

## Entities

### FrontMatterBlock
- **Purpose**: Represents the front matter section of a markdown file
- **Fields**:
  - `raw_content`: string - The raw front matter content between `---` delimiters
  - `parsed_data`: dict - The parsed YAML data from front matter
  - `start_line`: int - Line number where front matter starts
  - `end_line`: int - Line number where front matter ends
  - `has_errors`: bool - Whether the front matter contains values that need fixing

### MarkdownFile
- **Purpose**: Represents a markdown file with potential front matter
- **Fields**:
  - `file_path`: string - Path to the markdown file
  - `content`: string - Full content of the file
  - `front_matter`: FrontMatterBlock or null - The front matter block if present
  - `body_content`: string - Content after the front matter
  - `is_modified`: bool - Whether the file has been modified

### FrontMatterValue
- **Purpose**: Represents a single key-value pair in front matter
- **Fields**:
  - `key`: string - The property name
  - `original_value`: string - The original value
  - `processed_value`: string - The value after processing (may be quoted)
  - `needs_quoting`: bool - Whether the value needs to be quoted
  - `special_characters`: list[string] - List of special characters found in the value

## Relationships
- A `MarkdownFile` contains zero or one `FrontMatterBlock`
- A `FrontMatterBlock` contains multiple `FrontMatterValue` instances

## Validation Rules
- Front matter must be enclosed between `---` delimiters
- Keys must be valid YAML identifiers
- Values containing colons, brackets, or other special YAML characters must be quoted
- Empty front matter blocks are allowed but should be warned about

## State Transitions
- `UNPROCESSED` → `ANALYZED` → `FIXED` → `SAVED`
- Each transition validates the front matter at that stage