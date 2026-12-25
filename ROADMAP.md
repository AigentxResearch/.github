# Aigentx Memory roadmap

This is a direction, not a release schedule. The current preview targets Hermes Agent. No other integration or official partnership is implied.

## Available in the Hermes development preview

- Local SQLite memory with scoped search and match explanations.
- Version history and restore for keyed settings.
- Smart, Manual and Private modes. Private only disables this provider.

## Next: make the preview reproducible

- Validate a pinned commit against a clean Hermes installation in CI.
- Publish synthetic English and Hinglish recall cases, including false positives and abstentions.
- Document restore behavior and review ambiguous requests before a stable release.
- Seek community catalog review after installation and upgrade testing.

## Integration experiments

Separate the storage and retrieval code from the Hermes adapter. Pilot a second harness against the same test suite. Require explicit opt-in for sharing memory between harnesses and keep separate profiles isolated. Evaluate an MCP interface only after those boundaries are testable.

## What counts as a successful pilot?

A user can save, find, correct and forget a synthetic fact. A second profile cannot retrieve it. A private session neither reads nor writes it. The integration explains what reaches a model and which data remains on disk.
