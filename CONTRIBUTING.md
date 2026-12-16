# Contributing

These guidelines apply to [LxveAce](https://github.com/LxveAce)'s open-source projects.
If the repository has its own `CONTRIBUTING.md`, follow that file first.

## Before you start

- Search the project's [issues](../../issues) and pull requests for similar work.
- Open an issue before starting a substantial bug fix or feature so we can agree on the approach.
- **Report security issues privately.** Follow the repository's security policy
  (`SECURITY.md`) or use a GitHub private advisory. Do not open a public issue.

## Responsible use

I welcome changes that strengthen defenses, improve usability or support lawful, authorized testing.
Don't submit changes meant to attack people or systems without consent, hide malicious activity or remove safeguards.
Keep destructive and RF features behind explicit, clearly labeled controls.

## Making a change

1. Fork the repository and create a branch from the default branch
   (`git checkout -b fix/short-description`).
2. Keep each pull request to one change and match the surrounding code style.
3. Run the project's tests and linters before pushing. Most Python apps with a test suite use these commands.
   ```bash
   python -m pytest -q            # or QT_QPA_PLATFORM=offscreen python -m pytest -q for the Qt apps
   python -m ruff check .         # if the project uses ruff
   ```
   Say what you ran and what you couldn't check.
4. Keep security and safety checks in place. Don't disable a guard to get a passing test.
5. Use the pull request template to explain what changed, why,
   and how you tested it.

## Commit messages

Describe the change in the present tense, as in `fix(flash): correct S3 bootloader offset`.
If it closes an issue, include a reference such as `Closes #123`.

## Bug reports and feature requests

Use the issue templates and include the version, operating system and hardware. For bugs, add steps to reproduce the problem and logs with sensitive details removed.

## License

By contributing, you agree to license your work under the project's license. See its `LICENSE` file.
