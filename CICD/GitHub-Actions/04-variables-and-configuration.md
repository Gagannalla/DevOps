# 04 — Variables and Configuration

## 1. Why use variables?

Variables keep reusable configuration in one place. For example, if a workflow uses a Python version in several steps, a variable makes it easier to update consistently.

Do not put passwords, API keys or access tokens in ordinary variables or source files.

## 2. Visual scope

```mermaid
flowchart TD
    A[Workflow-level env] --> B[All jobs]
    B --> C[Job-level env]
    C --> D[Steps in that job]
    D --> E[Step-level env]
    E --> F[Only that step]
```

A more specific scope can override a broader scope when the same variable name is defined more than once.

## 3. GitHub Actions example

```yaml
name: My First CI Pipeline

on:
  push:
    branches:
      - main

jobs:
  test:
    name: Python Automated Tests
    runs-on: ubuntu-latest

    env:
      PYTHON_VERSION: '3.12'

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ env.PYTHON_VERSION }}

      - name: Install pytest
        run: pip install pytest

      - name: Run Python tests
        run: python -m pytest -v
```

## 4. GitHub Actions variable scopes

- Workflow-level `env`: available to all jobs.
- Job-level `env`: available to steps in that job.
- Step-level `env`: available only to that step.

GitHub also supports repository, organization and environment configuration variables, which are distinct from YAML `env` declarations.

## 5. Azure Pipelines comparison

Azure Pipelines commonly declares variables like this:

```yaml
variables:
  PYTHON_VERSION: '3.12'
```

Reference:

```yaml
versionSpec: '$(PYTHON_VERSION)'
```

GitHub Actions example reference:

```yaml
python-version: ${{ env.PYTHON_VERSION }}
```

The syntax and evaluation rules differ.

## 6. Variables versus secrets

| Variables | Secrets |
|---|---|
| Non-sensitive configuration | Sensitive values |
| Example: runtime version | Example: API token |
| May be visible in logs if printed | Should be masked/protected by the platform |
| Do not use for credentials | Use secret storage for credentials |

## 7. What was practised?

The workflow used a job-level `PYTHON_VERSION` environment variable and passed it to the Python setup action.

## 8. Revision questions

1. Why define a variable?
2. What is the scope of job-level `env`?
3. Should an API key be stored as a normal variable?
4. Is GitHub `${{ env.NAME }}` syntax identical to Azure `$(NAME)`?

**Answers:** 1) Reuse configuration. 2) All steps in that job. 3) No, use a secret. 4) No.
