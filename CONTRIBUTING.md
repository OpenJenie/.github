# Contributing to OpenJenie

OpenJenie turns community ideas into real open-source software, so
contributions should be easy to review, well-scoped, and aligned with the
purpose of the repository you are changing.

If a repository has its own `CONTRIBUTING.md`, that repo-specific guide takes
precedence over this org-wide default.

## Before You Start

1. Read the repository `README.md` and any repo-specific docs first.
2. Search existing issues and pull requests before starting new work.
3. For larger changes, open or comment on an issue first so maintainers can
   confirm scope.
4. Start with a small, focused contribution if you are new to the repo.

## Good First Contributions

The best first contributions usually look like this:

- bug fixes with a clear reproduction
- documentation improvements
- tests for behavior that already exists
- accessibility and usability improvements
- cleanup work that reduces friction for contributors
- small feature work that was discussed first

## Development Workflow

1. Create a branch from the repository's default branch.
2. Make one focused change at a time.
3. Add or update tests when behavior changes.
4. Run the relevant local checks for that repository.
5. Update docs when setup, APIs, commands, or workflows change.
6. Open a pull request with a clear summary and verification notes.

## Coding Expectations

- Keep changes small and readable.
- Follow the structure and conventions already used in the target repository.
- Prefer explicit, maintainable code over clever shortcuts.
- Add comments only when they clarify non-obvious behavior.
- Keep public documentation aligned with the current implementation.

## Testing Expectations

At minimum, contributors should run the relevant validation commands documented
in the repository `README.md` or repo-specific contributing guide.

When behavior changes:

- add or update tests
- include the commands you ran in the pull request description
- mention any limits in what you were able to verify locally

## Pull Requests

A good pull request includes:

- what changed
- why it changed
- how it was verified
- any follow-up work or tradeoffs

Small pull requests are much easier to review and merge than broad refactors.

For UI changes, include screenshots or recordings when they help explain the
impact.

## Review Process

Maintainers may ask for revisions before merging. That is a normal part of the
process and helps keep quality high across the organization.

## Need Help?

- Bugs and feature requests: open an issue in the relevant repository.
- General questions: use the repo's discussion space if available or join the
  OpenJenie Discord community at
  <a href="https://discord.gg/openjenie" target="_blank" rel="noopener noreferrer">discord.gg/openjenie</a>.
- Security issues: follow the reporting steps in `SECURITY.md`.
