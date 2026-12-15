# Contributing to Query Graphs

## Project Governance

Query Graphs is community-supported, and the maintainers review pull requests.
Contributions to plan-format support and core functionality are welcome.
Discuss substantial changes with the maintainers before implementation.

## Issues and Pull Requests

1. Search [GitHub Issues](https://github.com/tableau/query-graphs/issues) for existing reports.
   For rendering bugs, include the database and version, plan format, and steps to reproduce the problem.
   Use a sanitized or synthetic plan if you attach an example.
2. Follow [Tableau's contribution process](https://tableau.github.io/contributing.html) for bug fixes and features.
   Open a pull request against `main` and link the issue.
3. Read the [developer documentation](docs/README.md) for the architecture and build workflow.
   For plan-format changes, see [Plan Formats and Loaders](docs/PlanFormatsAndLoaders.md).
4. Run `pnpm run lint-test` and `pnpm test` from the repository root for code changes.
   Include regression coverage where appropriate and describe the checks you ran in the pull request.

Report security vulnerabilities through the channel in [SECURITY.md](SECURITY.md).

## Contributor License Agreement

Before maintainers can accept your pull request, sign the Salesforce Contributor License Agreement (CLA).
Follow the instructions from the CLA bot on your first pull request or [sign the CLA](https://cla.salesforce.com/sign-cla).

## Code of Conduct and License

Follow the [Salesforce Open Source Community Code of Conduct](CODE_OF_CONDUCT.md).
Contributions are made under the repository's [MIT license](LICENSE).
