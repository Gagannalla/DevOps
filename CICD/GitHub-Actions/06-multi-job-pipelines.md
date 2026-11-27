# 06 — Multi-Job Pipelines and Dependencies

## 1. Why split work into jobs?

A pipeline can separate build, test and deployment work into jobs. This makes the workflow easier to understand and lets dependencies control execution order.

## 2. Visual flow

```mermaid
flowchart TD
    A[Build job] --> B[Test job]
    B --> C[Deploy job]
    A -. artifact .-> C
```

The artifact is uploaded by the build job and downloaded by the deployment job.

## 3. GitHub Actions `needs`

Example:

```yaml
test:
  needs: build
```

```yaml
deploy:
  needs: test
```

`needs` defines job dependencies. A dependent job normally waits for its required job to succeed. If the required job fails, downstream jobs are normally skipped unless a condition changes that behavior.

## 4. Example three-job outline

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Prepare build
        run: |
          mkdir -p build
          cp app.py build/
      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: python-application
          path: build/

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Install pytest
        run: pip install pytest
      - name: Run tests
        run: python -m pytest -v

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Download artifact
        uses: actions/download-artifact@v4
        with:
          name: python-application
          path: deployment/
      - name: Verify files
        run: ls -l deployment/
```

This is an illustrative compact example of the job structure. The lab workflow also included workflow-level configuration and descriptive job names.

## 5. Jobs are not the same as stages

The practice workflow had three GitHub Actions jobs: `build`, `test` and `deploy`. It did not define explicit GitHub stages.

Azure Pipelines has an explicit `stages:` structure that can contain jobs and steps.

## 6. Azure DevOps comparison

| GitHub Actions | Azure Pipelines |
|---|---|
| `needs: build` | `dependsOn: Build` |
| Job | Job |
| Workflow | Pipeline |
| Job groups connected by `needs` | Explicit `stages:` can group jobs |

## 7. What was verified?

Build, test and deploy jobs succeeded. The artifact was present and the deployment job downloaded it.

## 8. Revision questions

1. What does `needs` do?
2. What normally happens to a dependent job when its prerequisite fails?
3. Did the practice workflow use explicit GitHub stages?
4. What does Azure Pipelines use to define explicit stages?

**Answers:** 1) Defines job dependencies. 2) It is normally skipped. 3) No. 4) `stages:`.
