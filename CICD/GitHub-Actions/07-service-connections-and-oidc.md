# 07 — Service Connections, Service Principals and OIDC

## 1. Why does a pipeline need authentication?

A pipeline that deploys to Azure must prove its identity. Azure then checks what that identity is permitted to do. Authentication and authorization are related but different.

## 2. Visual authentication flow

```mermaid
sequenceDiagram
    participant W as GitHub Actions workflow
    participant G as GitHub OIDC provider
    participant E as Microsoft Entra ID
    participant A as Azure resource

    W->>G: Request OIDC identity token
    G-->>W: Signed token with workflow identity claims
    W->>E: Exchange token using federation trust
    E->>E: Validate issuer, subject and audience
    E-->>W: Azure access token (if trust succeeds)
    W->>A: Request operation
    A->>A: Check Azure RBAC permissions
    A-->>W: Allow or deny
```

## 3. Important terms

### Azure DevOps service connection

A configuration in Azure DevOps that defines how a pipeline connects to a service such as Azure, including its authentication method and connection details.

### Service principal

An application identity in Microsoft Entra ID. It can be assigned permissions to Azure resources.

### Client-secret authentication

A service principal can authenticate using a client ID and client secret. Secrets must be protected and rotated. Prefer federation where supported and appropriate.

### OpenID Connect (OIDC)

An identity protocol that lets a workload request a signed identity token from a trusted identity provider.

### Workload identity federation (WIF)

A trust relationship that allows an external workload identity to exchange a token for an Azure token without storing a long-lived client secret.

### Federated Identity Credential (FIC)

A Microsoft Entra ID configuration that defines which external issuer, subject and audience are trusted.

## 4. GitHub Actions permission

The workflow included:

```yaml
permissions:
  contents: read
  id-token: write
```

- `contents: read` allows the workflow to read repository contents.
- `id-token: write` allows the workflow to request an OIDC token.

**Important:** this permission alone does not log in to Azure and does not grant Azure resource permissions.

## 5. Example GitHub federation values

For repository `Gagannalla/my-first-cicd` and branch `main`, a branch-based subject can look like:

```text
repo:Gagannalla/my-first-cicd:ref:refs/heads/main
```

Common GitHub issuer:

```text
https://token.actions.githubusercontent.com
```

Common Azure token-exchange audience:

```text
api://AzureADTokenExchange
```

The issuer, subject and audience must match the actual token and federation configuration.

## 6. Authentication versus authorization

```mermaid
flowchart LR
    A[Pipeline identity] --> B[Authentication]
    B --> C[Microsoft Entra ID validates identity]
    C --> D[Authorization]
    D --> E[Azure RBAC checks assigned role]
    E --> F[Operation allowed or denied]
```

Authentication answers: **Who are you?**

Authorization answers: **What are you allowed to do?**

## 7. What was practised?

The workflow was given `id-token: write`, and the federation concepts were studied. No real Azure service connection or federation trust was configured because an Azure subscription was not available for the practice exercise.

Never use company subscription credentials or resources for personal practice without explicit authorization.

## 8. Azure DevOps comparison

Azure DevOps service connections can use workload identity federation or other supported authentication methods. The service connection is the pipeline's configured connection; OIDC/WIF is an authentication mechanism.

## 9. Revision questions

1. What does `id-token: write` permit?
2. Does it automatically grant Azure access?
3. What is the role of a federated identity credential?
4. What is the difference between authentication and authorization?
5. What does Azure RBAC control?

**Answers:** 1) Request OIDC tokens. 2) No. 3) Defines the trusted external identity claims. 4) Identity proof versus permission check. 5) Which Azure actions an identity can perform.
