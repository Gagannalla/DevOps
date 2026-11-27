# 02 — Pipeline Failure and Troubleshooting

## 1. Why learn failure troubleshooting?

A pipeline is useful only if the team can understand its results. A red run may indicate an application bug, a failed test, a missing dependency, a configuration problem or an infrastructure issue. Start with the failing step's logs rather than changing YAML randomly.

## 2. Visual troubleshooting path

```mermaid
flowchart TD
    A[Workflow run fails] --> B[Open GitHub Actions]
    B --> C[Select failed run]
    C --> D[Open failed job]
    D --> E[Expand failed step]
    E --> F[Read error and test summary]
    F --> G{Application/test issue?}
    G -->|Yes| H[Fix code or test]
    G -->|No| I[Investigate dependency, YAML or runner]
    H --> J[Commit correction]
    I --> J
    J --> K[Review new workflow run]
    K --> L{Green?}
    L -->|Yes| M[Validation restored]
    L -->|No| C
```

## 3. Failure deliberately introduced in the lab

The expected greeting was changed so that it no longer matched the value returned by `greet()`. The workflow correctly failed at the test step.

The important lesson: the pipeline itself was doing its job. It detected a mismatch between expected and actual application behavior.

## 4. How to read a pytest failure

A pytest failure typically tells you:
- the test name;
- the assertion that failed;
- the expected value;
- the actual value;
- the source file and line number.

For example, an assertion mismatch means the expression on the two sides of `==` did not evaluate to equal values.

## 5. Practical troubleshooting checklist

1. Open **Actions** in the GitHub repository.
2. Select the failed workflow run.
3. Select the failed job.
4. Expand the step marked failed.
5. Find the first meaningful error, not just the final exit-code message.
6. Compare expected and actual values.
7. Correct the application/test/configuration.
8. Commit and inspect the new run.

## 6. Azure DevOps equivalent

In Azure Pipelines, open the failed run and inspect the failed stage, job and task logs. The troubleshooting method is the same even though the UI labels and YAML structure differ.

## 7. Key takeaway

A failed pipeline is diagnostic information. Identify the earliest meaningful failure and fix its root cause. Do not assume every red run means the YAML is broken.

## 8. Revision questions

1. Where do you find the detailed error?
2. What does an assertion mismatch tell you?
3. Should you change pipeline YAML before checking the failed test?
4. Why should you rerun after fixing the issue?

**Answers:** 1) The failed step's logs. 2) Actual and expected values differ. 3) No. 4) To verify the fix and restore a passing validation run.
