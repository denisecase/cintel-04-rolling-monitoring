# cintel-04-rolling-monitoring

[![EPIC Workflows](https://img.shields.io/badge/EPIC--Workflows-epic-green)](https://professional-analytics.github.io/epic/)
[![Python 3.14](https://img.shields.io/badge/python-3.14%2B-blue?logo=python)](pyproject.toml)
[![CI](https://github.com/denisecase/cintel-04-rolling-monitoring/actions/workflows/ci-python-zensical.yml/badge.svg)](https://github.com/denisecase/cintel-04-rolling-monitoring/actions/workflows/ci-python-zensical.yml)
[![Documentation](https://img.shields.io/badge/docs-site-blue?logo=github)](https://denisecase.github.io/cintel-04-rolling-monitoring/)

[![uv managed](https://img.shields.io/badge/uv-managed-DE5FE9)](https://docs.astral.sh/uv/)
[![ty type checked](https://img.shields.io/badge/ty-type_checked-2F80ED)](https://docs.astral.sh/ty/)
[![Zensical docs](https://img.shields.io/badge/Zensical-docs-purple)](https://zensical.org/)
[![MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

> Monitor time-series measurements using rolling statistics.

## Project Overview

Author: Denise Case

Date: 2026 October

This project introduces rolling monitoring.

The goal is to study measurements over time
and use rolling statistics to reveal changes in system behavior.

The project is configured in
[pyproject.toml](pyproject.toml).

## Data

The example uses time-series system metrics from `data/`.

Each observation includes:

- `timestamp` - time of observation.
- `requests` - number of requests handled.
- `errors` - number of failed requests.
- `total_latency_ms` - total response time in milliseconds.

## Approach

The pipeline uses Polars to:

1. Read and order observations by timestamp.
2. Calculate rolling averages over a defined window.
3. Save the monitoring results for interpretation.

Explore these project components:

- [pyproject.toml](pyproject.toml) - project configuration and dependencies.
- [src/cintel/rolling_monitor.py](src/cintel/rolling_monitor.py) - rolling monitoring pipeline.
- [data/](data/) - time-series data.
- [artifacts/](artifacts/) - generated monitoring results.
- [tests/](tests/) - automated tests.
- [.github/workflows/](.github/workflows/) - automated checks and documentation deployment.
- [docs/](docs/) - project documentation.

## Get Started

1. Complete [Setup](https://professional-analytics.github.io/setup/).
2. Follow the [EPIC Workflows](https://professional-analytics.github.io/epic/).
3. See the [Project Instructions](./docs/project-instructions.md) for this project.

For a short list of commands, see [CONTRIBUTING.md](./CONTRIBUTING.md).

## Run the Project

From a VS Code terminal in the project root:

```shell
uv run python -m cintel.rolling_monitor
```

## Run the Reactive App

From a VS Code terminal in the project root
(hit CTRL + c to quit):

```shell
uv run marimo run src/cintel/app.py
```

## Results

The pipeline calculates rolling averages and writes
`artifacts/rolling_metrics.csv`.
Review the rolling measurements to understand
how smoothing can reveal trends and reduce short-term variation.

Successful execution produces a terminal message:

```shell
========================
Pipeline executed successfully!
========================
```

A `project.log` file is created in the project root.

This confirms that the Python pipeline executes
and the logging system works.

## Verification

Run the automated tests:

```shell
uv run python -m pytest
```

## Project Documentation

The [hosted documentation site](https://denisecase.github.io/cintel-04-rolling-monitoring/)
is published using Zensical and GitHub Pages.

The documentation site is used to present the project report,
covering such sections as data, methods, results, visualizations,
interpretation, and conclusions.

## CI/CD and GitHub Actions

This project includes continuous integration and continuous deployment (CI/CD)
to check project files and publish the docs.
GitHub Actions include:

- [CI: Python and Documentation Checks](https://github.com/denisecase/cintel-04-rolling-monitoring/actions/workflows/ci-python-zensical.yml)
- [CD: Documentation Deployment](https://github.com/denisecase/cintel-04-rolling-monitoring/actions/workflows/deploy-zensical.yml)

## Developer Reference

For the commands used to set up, check, and save this project,
see [CONTRIBUTING.md](CONTRIBUTING.md).

## Developer Notes

- Use the **UP ARROW** and **DOWN ARROW** in the terminal to scroll through past commands.
- Use `CTRL+f` to find (and replace) text within a file.

## Developer Tools

This project uses professional Python tools to support development,
testing, documentation, and code quality.

- [uv](https://docs.astral.sh/uv/) - Python environments and dependencies.
- [Ruff](https://docs.astral.sh/ruff/) - Python linting and formatting, configured in [.ruff.toml](.ruff.toml).
- [ty](https://docs.astral.sh/ty/) - Python type checking.
- [pytest](https://docs.pytest.org/) - automated Python testing, configured in [.pytest.toml](.pytest.toml).
- [prek](https://prek.j178.dev/) - Git hooks and automated checks, configured in [prek.toml](prek.toml).
- [Zensical](https://zensical.org/) - project documentation, configured in [zensical.toml](zensical.toml).

## Links

- [Hosted Documentation](https://denisecase.github.io/cintel-04-rolling-monitoring/)
- [EPIC Workflows](https://professional-analytics.github.io/epic/)
- [Citation](CITATION.cff)
- [License](LICENSE)
