<!-- markdownlint-disable -->

# Hardening Report: egor-tensin--clang-format/v1.1.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **egor-tensin--clang-format/v1.1.3** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml composite steps use mutable tag references instead of full 40-character commit SHAs: 'uses: actions/checkout@v7' (line 23) and 'uses: actions/setup-python@v7' (line 30).

Locations:

- `action.yml:23`
- `action.yml:30`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

In action.yml, pinned actions/checkout@v7 to 3d3c42e5aac5ba805825da76410c181273ba90b1 and actions/setup-python@v7 to 6d4fd22b20465ccc0f7354476588e8df7c9ca0e0. Both SHAs came from lookup_action_sha, and a '# v7' comment keeps the tag readable. Nothing was tested. The pwsh step already passes inputs through env: and needed no changes.

