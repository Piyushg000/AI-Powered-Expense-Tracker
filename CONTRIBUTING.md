# Contributing

Thanks for helping improve this customized version of AI Expense Tracker.

## Project background

This repository is a customized copy of the open-source [Paisable project](https://github.com/Code-A2Z/paisable). Please retain upstream copyright and license notices. See [LICENSE](LICENSE).

## Ways to contribute

- Report reproducible bugs with steps and expected behaviour.
- Suggest improvements with a clear use case.
- Add or improve tests for changed functionality.
- Improve setup, API, and developer documentation.

## Development workflow

1. Clone this repository:
   ```bash
   git clone https://github.com/Piyushg000/AI-Powered-Expense-Tracker.git
   cd AI-Powered-Expense-Tracker
   ```
2. Create a focused branch: `git checkout -b feature/short-description`.
3. Follow the setup steps in [README.md](README.md).
4. Make your changes and add tests where practical.
5. Run relevant checks:
   ```bash
   cd backend && npm test
   cd ../frontend && npm test && npm run build
   ```
6. Commit with a descriptive message and push your branch.
7. Open a pull request against this repository, explaining the problem, solution, and tests performed.

## Contribution principles

- Never commit secrets, real environment files, or private user data.
- Keep API and UI behaviour documented when it changes.
- Preserve existing license and attribution notices.
- Describe your own changes accurately; do not claim upstream work as your own.

Thank you for helping improve the project.
