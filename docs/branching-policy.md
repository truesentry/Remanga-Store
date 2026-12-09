# Branching policy

This project uses GitHub Flow: keep `main` deployable and create short-lived `feature/` or `fix/` branches from it.

## Why this fits

The repository is a small web project with one active maintainer, one default branch, and no documented parallel release lines. GitHub Flow keeps the branch model simple while preserving a review point before changes reach `main`.

## Team rules

- Start `feature/<short-name>` or `fix/<short-name>` from the latest `main`.
- Keep each branch focused and open a pull request when the change is ready.
- Review the change and run the available checks before merging; remove the branch afterward.
- Use a release tag for a deploy. Create a release branch only if an older version needs ongoing support.
