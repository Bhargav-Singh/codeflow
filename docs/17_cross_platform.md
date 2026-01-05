# Cross-Platform Development Guidelines (Windows + Linux)

## Rules
- No OS-specific shell scripts required for core workflows.
- Prefer Python implementations for file operations.
- Use `pathlib` for paths, never hardcode separators.
- Avoid reliance on unix utilities (sed/awk/grep) for generator logic.
- Ensure line endings are stable; enforce via `.gitattributes`.

## Recommended tooling
- `pre-commit` for consistent lint/format hooks
- `ruff` for lint + format
- `pytest` for tests

## File handling
- Always write files with `utf-8` encoding.
- Preserve newline style consistently (`\n` recommended).
