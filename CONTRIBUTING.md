# Contributing to Lupa

Thank you for helping. Bug reports, fixes, docs and ideas are all welcome.

## Before you start

- **Bugs:** open an issue with the bug template. Include the Lupa version, Java or Python version,
  the command you ran and what you saw.
- **Features:** open an issue first so we can agree on the shape before you write code.
- **Security problems:** do not open a public issue. See [SECURITY.md](SECURITY.md).

## Making a change

1. Fork the repository and create a branch from `main`.
2. Build and test: `mvn -q verify` (JDK 17 or newer). For the Python agent, run its tests too.
3. Keep the change focused: one fix or feature per pull request.
4. Add or update tests for what you changed.
5. Update the docs if behaviour or options change.
6. Open a pull request and describe what changed and why.

## Rules that matter for Lupa

- Lupa runs inside other people's applications. A change must never crash, slow down or change the
  behaviour of the host program. When in doubt, fail safe and log.
- Never print values that masking should hide. Add a test when you touch masking.
- Removing a log point must restore the original code exactly.

## License

By contributing, you agree that your contribution is licensed under the Apache License 2.0.
