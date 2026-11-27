# 05 — Build Artifacts

## 1. What is an artifact?

An artifact is a file or collection of files produced by a pipeline and stored so that it can be downloaded, inspected or passed to later jobs.

Examples:
- packaged application files;
- compiled binaries;
- deployment bundles;
- test reports;
- diagnostic logs.

An artifact is not automatically a separate deployment for each environment.

## 2. Visual flow

```mermaid
flowchart TD
    A[Source code] --> B[Build job]
    B --> C[Create build folder]
    C --> D[Upload artifact]
    D --> E[Stored workflow artifact]
    E --> F[Test or deployment job]
    F --> G[Download artifact]
    G --> H[Use same files for deployment]
```

## 3. Prepare build output

```yaml
- name: Prepare build artifact
  run: |
    mkdir -p build
    cp app.py build/
```

This creates a `build` directory and copies the application file into it.

## 4. Upload artifact

```yaml
- name: Upload build artifact
  uses: actions/upload-artifact@v4
  with:
    name: python-application
    path: build/
```

## 5. Download artifact in another job

```yaml
- name: Download build artifact
  uses: actions/download-artifact@v4
  with:
    name: python-application
    path: deployment/
```

The downloaded files are placed in the `deployment/` directory.

## 6. Why upload/download is needed

GitHub Actions jobs can run on different runner machines. A file created on one runner is not automatically present on another runner. Uploading and downloading an artifact transfers the build output.

## 7. Build once, promote the same artifact

```mermaid
flowchart TD
    A[Build once] --> B[Artifact v1]
    B --> C[DEV deployment]
    C --> D[QA deployment]
    D --> E[PROD deployment]
```

This helps ensure that the exact build tested in earlier environments is the one promoted to production.

## 8. Azure DevOps comparison

| GitHub Actions | Azure Pipelines |
|---|---|
| `actions/upload-artifact` | `PublishPipelineArtifact` |
| `actions/download-artifact` | `DownloadPipelineArtifact` |

## 9. What was practised?

The workflow created one `python-application` artifact containing `app.py`. The deployment job downloaded that artifact and listed its contents.

It did **not** create three different artifacts for DEV, QA and PROD. The intended pattern was to promote the same artifact.

## 10. Revision questions

1. What is an artifact?
2. Why does a later job need to download it?
3. Does the lab create three separate artifacts?
4. Why is build-once-promote-many useful?

**Answers:** 1) Stored pipeline output. 2) Jobs may run on separate machines. 3) No, one artifact. 4) It ensures environments receive the same build.
