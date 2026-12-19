# Greeter

A simple Python module providing greeting functionality.

## Features

- `greet(name)` function in `greet.py` returning personalized greeting strings.
- Code linting using `pylint`.
- Automated testing using Python's built-in `unittest` framework.
- Continuous Integration via GitHub Actions.

## Prerequisites

- Python 3.8+ (no third-party dependencies required)

## Usage

You can import and use the `greet` function in your Python code:

```python
from greet import greet

print(greet("Alice"))  # Output: Hello, Alice!
```

Or run it directly from the command line:

```bash
python3 -c "from greet import greet; print(greet('World'))"
```

## Linting

Linting is the automated process of analyzing source code without executing it to detect programmatic bugs, stylistic violations, syntax issues, and deviations from coding standards (such as PEP 8). It helps maintain high code quality, consistency, and readability across the project.

This project uses **Pylint** as its linter.

### Running the Linter Locally

To run the linter locally, first install the dependencies from `requirements.txt`:

```bash
pip install -r requirements.txt
```

Then run `pylint` on the project source and test files:

```bash
pylint greet.py test_greet.py
```

## Running Tests

To run the unit tests locally using Python's built-in `unittest` runner:

```bash
python3 -m unittest test_greet.py
```

Or run test discovery across the repository:

```bash
python3 -m unittest discover
```

## Triggering the Workflow Manually

The **Run Tests** GitHub Actions workflow (`.github/workflows/tests.yml`) supports manual runs via the `workflow_dispatch` event.

1. Open the **Actions** tab in the GitHub repository.
2. Select **Run Tests** from the list of workflows in the left sidebar.
3. Click **Run workflow**, choose the branch you want to run against, and click **Run workflow** to start the run.

Alternatively, using the GitHub CLI:

```bash
gh workflow run tests.yml
```

## Test Results Artifacts

The **Run Tests** workflow (`.github/workflows/tests.yml`) captures verbose `unittest` output (`python -m unittest discover -v`) in `test-results.txt` and uploads it as an artifact named `test-results` using [`actions/upload-artifact`](https://github.com/actions/upload-artifact).

The artifact is uploaded whenever the unit test step completes (both passing and failing runs). It is skipped if the run is cancelled or if the preceding `pylint` step fails before tests execute.

To download the artifact from a completed run:

1. Open the **Actions** tab in the GitHub repository and select a **Run Tests** workflow run.
2. Scroll to the **Artifacts** section at the bottom of the run summary.
3. Click **test-results** to download the archive containing `test-results.txt`.

Alternatively, using the GitHub CLI:

```bash
gh run download <run-id> -n test-results
```

## Email Notifications

The **Run Tests** workflow (`.github/workflows/tests.yml`) sends an email notification via [`dawidd6/action-send-mail`](https://github.com/dawidd6/action-send-mail) whenever the linting (`pylint`) or unit test (`unittest`) step fails.

To enable email notifications, configure the following **GitHub Secrets** in your repository (**Settings → Secrets and variables → Actions**):

| Secret | Required | Description |
| :--- | :--- | :--- |
| `MAIL_USERNAME` | Yes | SMTP account username (e.g., your email address). |
| `MAIL_PASSWORD` | Yes | SMTP password or provider-specific app password. |
| `MAIL_TO` | No | Recipient email address(es), comma-separated (defaults to `MAIL_USERNAME`). |
| `MAIL_FROM` | No | Sender address, e.g., `CI Bot <bot@example.com>` (defaults to `MAIL_USERNAME`). |
| `MAIL_SERVER` | No | SMTP server hostname (defaults to `smtp.gmail.com`). |
| `MAIL_PORT` | No | SMTP server port (defaults to `465`). |

[![Run Tests](https://github.com/ajusha-razak/greeter/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/ajusha-razak/greeter/actions/workflows/tests.yml)