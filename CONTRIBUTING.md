# Contributing

Thanks for your interest in contributing! These are the shared contribution
guidelines for [LxveAce](https://github.com/LxveAce)'s open-source projects.
Individual repositories may add their own `CONTRIBUTING.md` with project-specific
details, which takes precedence over this one.

## Before you start

- **Search first.** Check existing [issues](../../issues) and pull requests so we
  don't duplicate effort.
- **Open an issue for anything non-trivial.** For bugs and features, file an
  issue before a large PR so we can agree on the approach — it saves everyone time.
- **Security issues:** please do **not** open a public issue. Report privately via
  the repository's Security Policy (`SECURITY.md`) / GitHub private advisory.

## Responsible use

Several of these projects are security tools. Contributions are welcome for
defensive hardening, usability, and lawful/authorized testing use cases. Please
do not submit changes whose primary purpose is to enable attacks against
non-consenting targets, evade detection for malicious ends, or remove safety
guards. Keep destructive/RF features behind explicit, clearly-labeled controls.

## Making a change

1. **Fork** the repository and create a branch from the default branch
   (`git checkout -b fix/short-description`).
2. **Keep changes focused.** One logical change per pull request; match the
   surrounding code style.
3. **Verify it.** Run the project's tests/linters before pushing. For the Python
   apps that ship a suite, that's typically:
   ```bash
   python -m pytest -q            # or QT_QPA_PLATFORM=offscreen python -m pytest -q for the Qt apps
   python -m ruff check .         # if the project uses ruff
   ```
   Never claim something works that you haven't run.
4. **Don't weaken security/safety controls** or ship changes that only pass by
   disabling a guard.
5. **Write a clear PR** using the pull-request template — say what changed, why,
   and how you tested it.

## Commit messages

Use clear, present-tense messages (e.g. `fix(flash): correct S3 bootloader
offset`). Reference the issue it closes (`Closes #123`).

## Reporting bugs & requesting features

Use the issue templates — they prompt for the details we need to help quickly
(version, OS, hardware, steps to reproduce, logs).

## License

By contributing, you agree that your contributions are licensed under the same
license as the repository you're contributing to (see each repo's `LICENSE`).
