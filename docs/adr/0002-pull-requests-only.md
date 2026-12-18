# 0002 - All changes to main go through pull requests

## Context

Previously, commits could be pushed directly to `main`, leaving no built-in place for someone else to check the numbers, review wording, or verify that documentation matched the change.

## Decision

Every change to `main` comes through a branch and a pull request, reviewed before merging.

## Consequences

- Every change carries a clear explanation (`What`, `Why`, `How I checked`) and a reviewer before reaching `main`, and documentation stays in sync within the same pull request.
- Even small edits take a few extra steps (branch, pull request, merge) instead of a single direct push.
