# Contributing to ChemiVerlet

Thank you for your interest in contributing to **ChemiVerlet**!

## Tech Stack

- Python >=3.11 atomistic molecular dynamics engine (PME, LINCS, BAR/MBAR, WHAM, Markov state models)

## Getting Started

1. Fork the repository and create a topic branch from the default branch:
   ```bash
   git checkout -b feat/your-feature
   ```
2. Set up your local development environment:
   ```bash
   pip install -e .
   ```
3. Run verification before opening a pull request:
   ```bash
   pytest
   ```

## Guidelines

- Verify energy conservation and numerical stability tests before submitting changes to integrators or force-field kernels.
- Keep pull requests focused on a single logical change.
- Follow existing formatting and lint conventions in the repository.
- Add or update tests whenever you fix a bug or introduce new behavior.
