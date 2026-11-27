# 09 — Environments and Production Approvals

## 1. Why use environments?

Applications are commonly released through multiple environments. Each environment has a purpose and may have different configuration, access controls and approval requirements.

- DEV: early deployment and developer testing.
- QA: quality assurance and broader validation.
- PROD: production environment used by end users.

## 2. Visual release flow

```mermaid
flowchart TD
    A[Build artifact] --> B[Automated tests]
    B --> C[Deploy to DEV]
    C --> D[Validate in DEV]
    D --> E[Deploy to QA]
    E --> F[QA validation]
    F --> G[Request PROD approval]
    G --> H{Approved?}
    H -->|Yes| I[Deploy to PROD]
    H -->|No| J[Stop release]
```

## 3. GitHub environments

The practice repository created these environments:
- `dev`
- `qa`
- `prod`

The `prod` environment was configured with a required reviewer. During the workflow run, the production deployment waited for approval and was approved.

## 4. Referencing an environment in a job

```yaml
deploy_prod:
  needs: deploy_qa
  runs-on: ubuntu-latest
  environment: prod
  steps:
    - name: Deployment placeholder
      run: echo "Deploying to production"
```

The `environment` property associates the job with the GitHub environment. Protection rules are configured in repository settings.

## 5. Azure DevOps comparison

Azure Pipelines also has Environments and supports approvals and checks. Protection is configured on the Azure DevOps environment/resource. Merely adding an environment name in YAML does not by itself create every required approval rule.

## 6. Continuous Delivery versus Continuous Deployment

| Model | Production release |
|---|---|
| Continuous Delivery | Can be released at any time; a manual approval may be required |
| Continuous Deployment | Automatically released to production after required checks pass |

A manual production approval is a common Continuous Delivery pattern.

## 7. Artifact promotion

The practice workflow used one published artifact and downloaded that artifact in each deployment job. It did not create separate DEV, QA and PROD artifacts.

```mermaid
flowchart LR
    A[Build once] --> B[One versioned artifact]
    B --> C[DEV]
    C --> D[QA]
    D --> E[Approval]
    E --> F[PROD]
```

## 8. Practice boundary

The GitHub environment and approval gate were configured and exercised. The deployment commands were simulated; no real Azure App Service was updated.

## 9. Revision questions

1. Why separate DEV, QA and PROD?
2. What is a required reviewer?
3. Where are GitHub environment protection rules configured?
4. Does an approval gate mean the application was deployed to Azure?
5. Which release model commonly includes a manual production approval?

**Answers:** 1) Separate validation/release contexts. 2) An authorized person who must approve. 3) Repository Settings → Environments. 4) No. 5) Continuous Delivery.
