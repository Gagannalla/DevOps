# 01 — CI Pipeline Fundamentals

## 1. What problem does CI solve?

When a developer changes application code, the change can accidentally break an existing feature. Continuous Integration (CI) automates early validation so that problems are detected soon after code is pushed or a pull request is opened.

A simple CI pipeline checks out the source code, prepares the required runtime, installs dependencies and runs automated tests.

## 2. Visual flow

```mermaid
flowchart TD
    A[Developer changes code] --> B[Push commit to main]
    B --> C[GitHub push event]
    C --> D[GitHub Actions workflow starts]
    D --> E[Checkout repository]
    E --> F[Set up Python]
    F --> G[Install pytest]
    G --> H[Run automated tests]
    H --> I{All tests pass?}
    I -->|Yes| J[CI run succeeds]
    I -->|No| K[CI run fails; inspect logs]
```

## 3. Application used in the lab

`app.py`:

```python
def greet():
    return "Hello, DevOps World!"

def add_numbers(a, b):
    return a + b

if __name__ == "__main__":
    print(greet())
    print("Addition result:", add_numbers(10, 20))
```

`test_app.py`:

```python
from app import greet, add_numbers

def test_greet():
    assert greet() == "Hello, DevOps World!"

def test_add_numbers():
    assert add_numbers(10, 20) == 30

def test_add_zero():
    assert add_numbers(5, 0) == 5
```

## 4. Complete GitHub Actions workflow

File: `.github/workflows/ci.yml`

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
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'

      - name: Install pytest
        run: pip install pytest

      - name: Run Python tests
        run: python -m pytest -v
```

## 5. Understand each part

| YAML element | Meaning |
|---|---|
| `name` | Friendly workflow name |
| `on` | Event that triggers the workflow |
| `push` | Start on a push event |
| `branches: main` | Only pushes to `main` match this trigger |
| `jobs` | Defines the work to run |
| `test` | Author-chosen job identifier |
| `runs-on` | Runner machine type |
| `steps` | Ordered actions/commands in the job |
| `uses` | Calls a reusable GitHub Action |
| `run` | Executes a shell command |

## 6. Azure DevOps comparison

| GitHub Actions | Azure Pipelines concept |
|---|---|
| Workflow | Pipeline |
| `on: push` | `trigger:` |
| Job | Job |
| Step | Step |
| Runner | Agent |
| `runs-on` | `pool:` |

The mapping is conceptual. The YAML syntax and platform schema are different.

## 7. What was verified?

The workflow ran successfully and reported three passing tests. That confirmed the repository could be checked out, Python configured, pytest installed and tests executed automatically.

## 8. Common mistakes

- Wrong workflow file path: GitHub Actions workflow files belong under `.github/workflows/`.
- YAML indentation errors: nested keys must be indented consistently.
- Missing dependency: install the test framework before running tests.
- Trigger branch mismatch: ensure the branch name in the trigger matches the branch receiving the commit.

## 9. Revision questions

1. What event starts this workflow?
2. What is the difference between a job and a step?
3. What does `runs-on` select?
4. What is the purpose of `actions/checkout`?
5. Does a successful CI test automatically deploy the application?

**Answers:** 1) A push to `main`. 2) A job groups steps; a step is one action/command. 3) The runner. 4) It checks out repository files. 5) No; deployment must be configured separately.
