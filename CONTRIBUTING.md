# Contributing

These guidelines apply to [LxveAce](https://github.com/LxveAce)'s open-source projects.
If the repository has its own `CONTRIBUTING.md`, follow that file first.

## Before you start

- Search existing [issues](../../issues) and pull requests to avoid duplicate work.
- Open an issue before starting a substantial bug fix or feature so we can agree on the approach.
- **Report security issues privately.** Follow the repository's security policy
  (`SECURITY.md`) or use a GitHub private advisory. Do not open a public issue.

## Responsible use

Several of these projects are security tools. Contributions are welcome for
defensive hardening, usability, and lawful/authorized testing use cases. Please
do not submit changes whose primary purpose is to enable attacks against
non-consenting targets, evade detection for malicious ends, or remove safety
guards. Keep destructive/RF features behind explicit, clearly-labeled controls.

## Making a change

1. Fork the repository and create a branch from the default branch
   (`git checkout -b fix/short-description`).
2. Limit each pull request to one logical change. Match the
   surrounding code style.
3. Run the project’s tests and linters before pushing. For the Python
   apps that ship a suite, that's typically:
   ```bash
   python -m pytest -q            # or QT_QPA_PLATFORM=offscreen python -m pytest -q for the Qt apps
   python -m ruff check .         # if the project uses ruff
   ```
   Never claim something works that you haven't run.
4. **Don't weaken security/safety controls** or ship changes that only pass by
   disabling a guard.
5. Use the pull request template to explain what changed, why,
   and how you tested it.

## Commit messages

Use clear, present-tense messages (e.g. `fix(flash): correct S3 bootloader
offset`). Reference the issue it closes (`Closes #123`).

## Reporting bugs & requesting features

Use the issue templates. Include the version, OS, hardware, steps to reproduce and logs.

## License

By contributing, you agree that your contributions are licensed under the same
license as the repository you're contributing to (see each repo's `LICENSE`).
