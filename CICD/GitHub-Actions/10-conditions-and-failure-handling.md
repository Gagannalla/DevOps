# 10 — Conditions and Failure Handling

## 1. Why conditions matter

A pipeline needs rules for what should happen when a job succeeds, fails or is cancelled. The most important release-safety behavior is to prevent deployment when required validation has failed.

## 2. Normal dependency behavior

```mermaid
flowchart TD
    A[Build] --> B[Test]
    B --> C{Tests pass?}
    C -->|Yes| D[Deploy]
    C -->|No| E[Deployment skipped]
```

In GitHub Actions, a job that declares `needs: test` normally waits for the test job to succeed. If the required job fails, the dependent job is normally skipped unless an overriding condition is specified.

## 3. GitHub Actions condition functions

| Expression | Meaning |
|---|---|
| `success()` | Required preceding work succeeded |
| `failure()` | A preceding step/job failed |
| `always()` | Run regardless of success, failure or cancellation, subject to workflow/job execution rules |
| `cancelled()` | The workflow run was cancelled |

Example:

```yaml
deploy:
  needs: test
  if: success()
  runs-on: ubuntu-latest
  steps:
    - name: Deploy
      run: echo "Deploying application"
```

## 4. Azure Pipelines comparison

Azure Pipelines uses `condition:` expressions. For example:

```yaml
condition: succeeded()
```

Common Azure conditions include `succeeded()`, `failed()`, `always()` and `succeededOrFailed()`.

The expression syntax and evaluation context differ from GitHub Actions.

## 5. Failure scenario practised

The test assertion for addition was deliberately changed to expect `50`, although `add_numbers(10, 20)` returned `30`.

The run showed:
- Build job passed.
- Test job failed: one test failed and two passed.
- Downstream deployment jobs were skipped.

After the test expectation was corrected to `30`, the workflow passed again and the production approval was completed.

## 6. `always()` cleanup concept

A cleanup or reporting step may need to run even after a prior step fails. GitHub Actions supports `if: always()` for this purpose.

Example only:

```yaml
- name: Cleanup after tests
  if: always()
  run: echo "Cleanup step executed!"
```

The optional hands-on cleanup exercise was intentionally skipped.

## 7. Key safety lesson

Do not make deployment continue after a failed test just to get a green-looking pipeline. Conditions should preserve release safety. Use failure-handling conditions only for appropriate diagnostics, reporting or cleanup.

## 8. Revision questions

1. What normally happens to a deployment job that needs a failed test job?
2. What does `failure()` mean?
3. What does `always()` mean?
4. What is the Azure Pipelines equivalent style for conditions?
5. Was the optional cleanup step actually practised?

**Answers:** 1) It is normally skipped. 2) A preceding step/job failed. 3) Run regardless of prior outcome, subject to workflow rules. 4) `condition:` such as `succeeded()`. 5) No, it was discussed and skipped.
