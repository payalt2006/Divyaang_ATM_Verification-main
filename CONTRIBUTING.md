# Contributing to Divyaang ATM Verification

Thanks for taking the time to improve Divyaang ATM Verification! Contributions of all sizes are welcome - bug reports, documentation fixes, UI polish and new features.

## Getting started

1. Fork the repository and clone your fork locally.
2. Install the prerequisites listed in [docs/SETUP.md](docs/SETUP.md).
3. Create a branch for your change: `git checkout -b feature/short-description`.
4. Make your change and test it locally (see [docs/TESTING.md](docs/TESTING.md)).

## Making changes

- Keep each commit focused on one logical change.
- Update documentation when behaviour or configuration changes.
- Follow the existing file structure and naming conventions.

## Code style

- Keep hardware-specific constants at the top of modules or in `parameters.py`.
- Guard hardware calls so individual verification modules remain testable on their own.
- Prefer small helper functions per verification factor.

## Pull requests

- Describe what changed and why.
- Link any related issue.
- Confirm you tested the change locally.

## Reporting issues

Use the GitHub issue templates and include steps to reproduce, expected behaviour and environment details.
