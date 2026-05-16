# MCP, Tools, and Automation Guide

## Purpose

This file records tool contracts used by AI agents and developers.

## Tool categories

### Read-only analysis tools

Used for:

- Searching code.
- Reading symbols.
- Inspecting build files.
- Inspecting logs.

Rules:

- Prefer read-only tools before editing.
- Search narrowly first, then broaden.
- Do not infer behavior from names only; open implementation.

### Edit tools

Used for:

- Modifying source.
- Adding tests.
- Updating docs.

Rules:

- Keep edits surgical.
- Do not reformat unrelated files.
- Do not perform large refactors unless requested.

### Build/test tools

Used for:

- Configure CMake.
- Build targets.
- Run unit/function/system tests.
- Flash target.
- Capture logs.

Record project-specific commands below.

## Project commands

Fill these when known:

```bash
# Host configure

# Host build

# Unit test

# Function test

# MCU configure

# MCU build

# Flash

# Log/CLI
```

## MCP skill update rule

When a useful command, quirk, or workflow is discovered, add it here with:

```text
Context:
Command:
Expected result:
Failure mode:
Recovery:
```
