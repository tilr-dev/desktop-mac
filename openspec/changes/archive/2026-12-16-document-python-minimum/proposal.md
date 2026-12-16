## Why

The gitpm fetch script uses the tarfile data extraction filter. Developers using an interpreter without that filter can encounter a TypeError during extraction.

## What Changes

Document Python 3.12 or later as the minimum supported version for the repository’s Python scripts in CLAUDE.md and the development specification. Script behavior stays unchanged.

## Impact

- Affected specs: development
- Affected documentation: CLAUDE.md
