# 03 — Understanding Pipeline YAML

## 1. Why YAML matters

YAML is a human-readable format used to describe automation configuration. Indentation defines structure, so incorrect indentation can change meaning or make a workflow invalid.

## 2. Visual structure

```mermaid
flowchart TD
    A[Workflow file] --> B[Name]
    A --> C[Trigger: on]
    A --> D[Jobs]
    D --> E[Job identifier]
    E --> F[Runner: runs-on]
    E --> G[Steps]
    G --> H[Action: uses]
    G --> I[Shell command: run]
```

## 3. Example

```yaml
name: Example CI

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Run tests
        run: python -m pytest -v
```

## 4. Main YAML elements

- `name`: workflow display name.
- `on`: trigger events.
- `jobs`: one or more jobs.
- `test`: a job ID chosen by the workflow author.
- `runs-on`: runner selection.
- `steps`: ordered list of steps.
- `uses`: invokes an action.
- `run`: executes a shell command.

## 5. `uses` versus `run`

| Keyword | Purpose | Example |
|---|---|---|
| `uses` | Reuse an action | `actions/checkout@v4` |
| `run` | Execute a shell command | `python -m pytest -v` |

## 6. GitHub Actions versus Azure Pipelines

| GitHub Actions | Azure Pipelines conceptual counterpart |
|---|---|
| `on:` | `trigger:` / `pr:` |
| `runs-on:` | `pool:` |
| `uses:` | Often a task such as `task:` |
| `run:` | `script:` |
| Workflow | Pipeline |

These are not exact one-to-one translations. Each product has its own schema and features.

## 7. Runner versus agent

- A GitHub-hosted runner is a machine provided by GitHub to execute a job.
- A self-hosted runner is managed by the repository/organization owner.
- An Azure Pipelines agent executes pipeline jobs.
- An Azure agent pool is the pool/configuration from which an agent is selected.

## 8. Common YAML mistakes

- Mixing tabs and spaces.
- Incorrect indentation under `jobs` or `steps`.
- Misspelling a key.
- Putting a command under `uses` instead of `run`.
- Assuming GitHub Actions YAML can be pasted unchanged into Azure Pipelines.

## 9. Revision questions

1. What is the role of `on`?
2. What is the difference between `uses` and `run`?
3. What does `runs-on` define?
4. Are GitHub Actions and Azure Pipelines YAML files directly interchangeable?

**Answers:** 1) Trigger. 2) Reusable action versus shell command. 3) Runner type. 4) No.
