# Implementation Tasks: Fix Markdown Front Matter

**Feature**: `002-fix-markdown-front-matter`
**Date**: 2025-12-22
**Related Plan**: [specs/002-fix-markdown-front-matter/plan.md](../002-fix-markdown-front-matter/plan.md)

## Overview
Implementation tasks for creating a utility to scan markdown files and wrap front matter values containing colons or special characters in double quotes to prevent Docusaurus build errors.

## Dependencies
- Python 3.8+ installed
- PyYAML library available

## Parallel Execution Examples
- Multiple files can be processed in parallel when using the directory processing option
- Each markdown file can be scanned independently

## Implementation Strategy
- MVP: Basic functionality to identify and fix front matter values with colons
- Incremental delivery: Start with simple colon detection, then add special character detection
- Test-driven: Validate functionality with various front matter formats

---

## Phase 1: Setup

- [ ] T001 Create scripts directory for utility files
- [ ] T002 Create tests directory for test files
- [ ] T003 Install PyYAML dependency and add to requirements if needed

---

## Phase 2: Foundational

- [ ] T004 Create front matter parsing utility in scripts/utils/front_matter_utils.py
- [ ] T005 Implement function to extract front matter from markdown content
- [ ] T006 Implement function to detect if a value needs quoting
- [ ] T007 Create main script file scripts/fix-front-matter.py
- [ ] T008 Implement command line argument parsing

---

## Phase 3: [US1] Basic Front Matter Value Wrapping

**Goal**: Process markdown files to wrap values containing colons in double quotes

**Independent Test Criteria**:
- Script can process a markdown file with front matter containing colons
- Values with colons are wrapped in double quotes
- File content outside front matter remains unchanged

- [ ] T009 [US1] Implement function to identify values containing colons in front matter
- [ ] T010 [US1] Implement function to safely quote values while preserving YAML structure
- [ ] T011 [US1] Create test file with front matter containing colon values
- [ ] T012 [US1] Test: Process file with colon in front matter value
- [ ] T013 [US1] Validate that processed file maintains proper YAML syntax
- [ ] T014 [US1] Ensure non-front-matter content remains unchanged

---

## Phase 4: [US2] Advanced Special Character Handling

**Goal**: Extend functionality to handle other YAML special characters that require quoting

**Independent Test Criteria**:
- Values with special characters (brackets, commas, etc.) are properly quoted
- Complex YAML structures are preserved during processing

- [ ] T015 [US2] Identify additional YAML special characters requiring quoting
- [ ] T016 [US2] Update detection function to handle special characters beyond colons
- [ ] T017 [US2] Create test files with various special character scenarios
- [ ] T018 [US2] Test: Process files with brackets, commas, and other special characters
- [ ] T019 [US2] Validate complex YAML structures remain valid after processing

---

## Phase 5: [US3] File Processing Features

**Goal**: Add file processing capabilities including directory scanning and backup creation

**Independent Test Criteria**:
- Can process single files or entire directories
- Backup files are created before modifications
- Dry-run mode reports changes without modifying files

- [ ] T020 [US3] Implement directory traversal to find markdown files
- [ ] T021 [US3] Add file backup functionality before modification
- [ ] T022 [US3] Implement dry-run mode that reports changes without modifying
- [ ] T023 [US3] Add verbose logging option for detailed output
- [ ] T024 [US3] Create integration test with sample docs directory
- [ ] T025 [US3] Test: Process all markdown files in book/docs directory

---

## Phase 6: [US4] Edge Case Handling

**Goal**: Handle special cases like empty front matter, complex structures, and invalid YAML

**Independent Test Criteria**:
- Files without front matter are processed without errors
- Complex YAML structures are handled correctly
- Invalid YAML is handled gracefully

- [ ] T026 [US4] Handle files without front matter sections
- [ ] T027 [US4] Handle files with empty front matter sections
- [ ] T028 [US4] Handle multi-line string values in front matter
- [ ] T029 [US4] Handle complex nested YAML structures in front matter
- [ ] T030 [US4] Handle files with invalid YAML gracefully
- [ ] T031 [US4] Test with various edge cases from spec requirements

---

## Phase 7: Polish & Cross-Cutting Concerns

- [ ] T032 Add comprehensive error handling and user-friendly messages
- [ ] T033 Implement performance optimization for processing many files
- [ ] T034 Add unit tests for all utility functions
- [ ] T035 Document usage in README or quickstart guide
- [ ] T036 Run complete test suite to validate all functionality
- [ ] T037 Verify script works on all target platforms (Windows, macOS, Linux)