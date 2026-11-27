# 08 — Azure App Service Deployment Concepts

## 1. What is Azure App Service?

Azure App Service is a managed hosting platform for web applications and APIs. A pipeline can package an application and deploy it to an App Service after successful validation.

## 2. Web application at a high level

```mermaid
flowchart TD
    U[User browser] --> F[Frontend]
    F --> B[Backend application]
    B --> D[(Database)]
```

- Frontend: the user-facing interface.
- Backend: server-side application logic and APIs.
- Database: stores application data.

These are logical responsibilities. They do not necessarily mean three separate physical servers.

## 3. App Service building blocks

```mermaid
flowchart TD
    P[App Service Plan] --> W[Web App]
    W --> R[Runtime stack]
    R --> A[Application code]
    A --> DB[(External database, if used)]
```

- **App Service Plan:** compute resources, pricing tier and scaling capacity.
- **Web App:** the hosted application resource.
- **Runtime stack:** language/runtime version such as Python.
- **Framework:** application framework such as Flask or Django.
- **Startup command:** how the application process is launched when required by the selected hosting configuration.

Multiple web apps can share an App Service Plan, subject to capacity, configuration and plan constraints.

## 4. Python hosting concepts

For a Python web application, the request path may involve a managed front end/reverse proxy and an application server such as Gunicorn, which runs the Python web application. The exact managed hosting details depend on the App Service operating system and runtime configuration.

For a built-in runtime, Azure manages much of the hosting infrastructure. For a custom container, the team has more responsibility for the image, runtime and server configuration.

## 5. Build runtime versus deployment runtime

The Python version used on the CI runner is separate from the Python runtime configured on App Service. Keep them compatible and test the application against the intended deployment runtime.

## 6. Deployment flow

```mermaid
flowchart TD
    A[Commit code] --> B[CI build and tests]
    B --> C[Publish artifact]
    C --> D[Deployment job downloads artifact]
    D --> E[Authenticate to Azure]
    E --> F[Deploy to App Service]
    F --> G[Verify application]
```

## 7. What the lab simulated

The GitHub Actions deployment job:
1. Downloaded the `python-application` artifact.
2. Listed the files.
3. Printed a simulated deployment message.

It did not authenticate to Azure, create an App Service or deploy an application.

## 8. Azure DevOps implementation outline

A real Azure Pipelines deployment typically needs:
- a target App Service;
- a service connection or other approved identity;
- appropriate Azure permissions;
- a deployment task configured for the package;
- post-deployment verification.

## 9. Revision questions

1. What does an App Service Plan provide?
2. Is the App Service Plan itself the web application?
3. Is the CI runner's Python version the same setting as the App Service runtime?
4. Did the practice workflow deploy to a real Azure resource?

**Answers:** 1) Compute, pricing tier and scaling capacity. 2) No. 3) No, they are separate settings. 4) No, it simulated deployment.
