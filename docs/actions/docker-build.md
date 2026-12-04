# Docker Build – Composite Action

## 1. Overview

The Docker Build composite action provides a centralized
container image build mechanism for application repositories.

Its primary responsibility is to build a container image
and load it into the local Docker Engine for subsequent
security scanning, runtime validation and SBOM generation.

The action does not publish container images.

It is maintained as a reusable CI/CD component by
TOMA Software.

## 2. Action Location

`.github/actions/docker-build/action.yml`

## 3. Composite Action Architecture

Unlike reusable workflows, composite actions execute
as steps within an existing GitHub Actions job.

They share the execution environment and local
Docker Engine with other steps in the same job.

```mermaid
flowchart TD
    WORKFLOW[Caller Workflow]

    subgraph JOB["GitHub Actions Job"]
        CHECKOUT[Checkout Repository]
        BUILD[Docker Build Action]
        SCAN[Container Security Scan]
        TEST[Container Smoke Test]
        SBOM[SBOM Generation]

        CHECKOUT --> BUILD
        BUILD --> SCAN
        SCAN --> TEST
        TEST --> SBOM

        ENGINE[(Local Docker Engine)]

        BUILD --> ENGINE
        ENGINE --> SCAN
        ENGINE --> TEST
        ENGINE --> SBOM
    end

    WORKFLOW --> CHECKOUT

    style BUILD fill:#1d4ed8,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style TEST fill:#1d4ed8,color:#fff
    style SBOM fill:#1d4ed8,color:#fff
    style ENGINE fill:#6d28d9,color:#fff
```

The shared execution environment allows subsequent
validation steps to operate on the locally built image.

Container scanning, runtime testing and SBOM generation
are outside the scope of the Docker Build action.

## 4. Composite Actions versus Reusable Workflows

| Property | Composite Action | Reusable Workflow |
|----------|------------------|-------------------|
| Invocation | Step level | Job level |
| Runner | Inherited from parent job | Defined by workflow jobs |
| Permissions | Inherited from parent job | Defined within allowed caller permissions |
| Inputs | String-based action inputs | Typed workflow inputs |
| Local Docker Engine | Shared within parent job | Not automatically shared between jobs |
| Primary responsibility | Reusable operation | Workflow orchestration |

Composite actions are particularly useful when multiple
operations must access the same locally built artifact.

## 5. Action Components

| Component | Responsibility |
|-----------|----------------|
| GitHub Actions | Execution orchestration |
| Docker Engine | Local container image storage |
| Docker Buildx | Build orchestration |
| BuildKit | Container image build engine |
| docker/setup-buildx-action | Buildx environment preparation |
| docker/build-push-action | Container image building |
| Docker CLI | Local image verification |

## 6. Input Parameters

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| context | No | . | Docker build context |
| dockerfile | No | Dockerfile | Path to the Dockerfile |
| image | Yes | None | Local image name and tag |

### 6.1. Build Context

The build context defines the files available
to the container image build process.

Example:

```yaml
context: .
```

For monorepo architectures:

```yaml
context: apps/my-service
```

Application repositories should define appropriate
`.dockerignore` files to exclude unnecessary or
sensitive files from the build context.

### 6.2. Dockerfile

The Dockerfile input defines the path to the
container image build instructions.

```yaml
dockerfile: apps/my-service/Dockerfile
```

The input is independent of the build context.

### 6.3. Container Image Reference

The image input defines the name and tag assigned
to the locally built container image.

```yaml
image: my-application:local
```

The image reference does not imply publication
to a container registry.

## 7. Output Parameters

| Output | Description |
|--------|-------------|
| image-id | Identifier of the locally built container image |

The action exposes the image identifier returned
by the Docker Build Push Action.

```yaml
outputs:
  image-id:
    description: ID of the locally built container image
    value: ${{ steps.build.outputs.imageid }}
```

The image ID allows subsequent workflow steps
to identify the built image.

The local image ID must not be confused with
a registry manifest digest.

## 8. Docker Buildx and BuildKit

Docker Buildx provides an extended interface
for container image building using BuildKit.

The action initializes the build environment
using the official Docker Setup Buildx Action.

```yaml
- name: Setup Docker Buildx
  uses: docker/setup-buildx-action@v4
```

### 8.1. Build Architecture

```mermaid
flowchart TD
    DOCKERFILE[Dockerfile]
    CONTEXT[Build Context]

    DOCKERFILE --> BUILDX[Docker Buildx]
    CONTEXT --> BUILDX

    BUILDX --> BUILDKIT[BuildKit]

    BUILDKIT --> LAYERS[Container Image Layers]
    BUILDKIT --> CONFIG[Image Configuration]

    LAYERS --> IMAGE[Container Image]
    CONFIG --> IMAGE

    IMAGE --> ENGINE[(Local Docker Engine)]

    style BUILDX fill:#1d4ed8,color:#fff
    style BUILDKIT fill:#1d4ed8,color:#fff
    style LAYERS fill:#6d28d9,color:#fff
    style CONFIG fill:#6d28d9,color:#fff
    style IMAGE fill:#6d28d9,color:#fff
    style ENGINE fill:#6d28d9,color:#fff
```

## 9. Container Image Build

The action uses the official Docker Build Push Action.

```yaml
- name: Build container image
  id: build
  uses: docker/build-push-action@v7
  with:
    context: ${{ inputs.context }}
    file: ${{ inputs.dockerfile }}
    tags: ${{ inputs.image }}
    platforms: linux/amd64
    load: true
    push: false
```

The build process produces a local container image
without publishing it to an external registry.

### 9.1. Local Image Loading

```yaml
load: true
```

Loads the build result into the local Docker Engine.

This enables subsequent steps to access the image
within the same GitHub Actions job.

### 9.2. Registry Publication

```yaml
push: false
```

Disables container image publication.

Registry authentication and publication are
intentionally excluded from this action.

### 9.3. Target Platform

```yaml
platforms: linux/amd64
```

The initial implementation supports a single
target platform.

Multi-platform image building and validation
will be introduced separately.

## 10. Local Image Verification

After a successful build, the action verifies
that the image is available in the local Docker Engine.

```bash
ACTUAL_ID=$(docker image inspect --format '{{.Id}}' -- "$IMAGE")

test -n "$IMAGE_ID"
test "$ACTUAL_ID" = "$IMAGE_ID"

echo "Container image: $IMAGE"
echo "Container image ID: $ACTUAL_ID"
```

The verification compares the locally loaded image
identifier against the identifier returned by
the build operation.

### 10.1. Verification Flow

```mermaid
flowchart TD
    BUILD[Container Build]

    BUILD --> ID[Build Output Image ID]
    BUILD --> LOCAL[(Local Docker Engine)]

    LOCAL --> INSPECT[Docker Image Inspect]

    ID --> COMPARE{Image IDs Match?}
    INSPECT --> COMPARE

    COMPARE -->|Yes| PASS[Action Passed]
    COMPARE -->|No| FAIL[Action Failed]

    style BUILD fill:#1d4ed8,color:#fff
    style ID fill:#6d28d9,color:#fff
    style LOCAL fill:#6d28d9,color:#fff
    style COMPARE fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

This verification confirms local image availability
and identity at the time of inspection.

It does not perform vulnerability scanning,
runtime testing or cryptographic signature verification.

## 11. Build Once Architecture

The planned container delivery architecture follows
the Build Once principle.

Within an individual release execution, the image
should be built once and subsequently validated
before publication.

```mermaid
flowchart TD
    SOURCE[Application Source Code]

    SOURCE --> BUILD[Build Container Image]

    BUILD --> IMAGE[Local Container Image]

    IMAGE --> SCAN[Security Scan]
    SCAN --> TEST[Runtime Validation]
    TEST --> SBOM[SBOM Generation]

    SBOM --> GATE{All Required Checks Passed?}

    GATE -->|No| FAIL[Publication Blocked]
    GATE -->|Yes| PUBLISH[Publish Validated Image]

    PUBLISH --> SIGN[Sign Registry Manifest Digest]

    SIGN --> RELEASE[Signed Container Image]

    style BUILD fill:#1d4ed8,color:#fff
    style IMAGE fill:#6d28d9,color:#fff
    style GATE fill:#92400e,color:#fff
    style FAIL fill:#991b1b,color:#fff
    style RELEASE fill:#166534,color:#fff
```

The container image should not be rebuilt between
validation and publication.

Downstream actions must preserve the identity of
the validated image.

The registry manifest digest obtained after publication
is used for registry-level artifact identification
and signing.

Only the build operation is implemented by
the current composite action.

## 12. Security Considerations

### 12.1. No Registry Publication

The action does not require container registry
credentials or package write permissions.

Container image publication is implemented
as a separate responsibility.

### 12.2. Parent Workflow Permissions

Composite actions inherit the execution environment
and permissions of the parent job.

A composite action cannot independently reduce
the GitHub token permissions assigned to that job.

Validation jobs should use minimal permissions.

```yaml
permissions:
  contents: read
```

### 12.3. Untrusted Build Instructions

Dockerfiles may contain arbitrary build instructions.

Dependency installation and application build
operations may execute untrusted code.

Container build jobs should not expose privileged
deployment credentials or unrelated secrets.

### 12.4. Build Context Security

The consuming repository should exclude sensitive
and unnecessary files using `.dockerignore`.

Examples include:

- Local virtual environments.
- Environment files containing secrets.
- Private keys.
- Local development credentials.
- Git repository metadata when not required.
- Generated development artifacts.

Build contexts should contain only the files
required by the container image build process.

### 12.5. Input Handling

Caller-controlled image references are passed
to shell commands using environment variables.

```yaml
env:
  IMAGE: ${{ inputs.image }}
  IMAGE_ID: ${{ steps.build.outputs.imageid }}
```

Shell variable expansions are quoted to avoid
direct expression interpolation into shell scripts.

### 12.6. Trust Boundaries

```mermaid
flowchart TD
    SOURCE[Untrusted Application Source]

    subgraph RUNNER["GitHub-hosted Runner"]
        BUILDKIT[BuildKit]
        ENGINE[(Local Docker Engine)]
        VALIDATION[Subsequent Validation Steps]

        BUILDKIT --> ENGINE
        ENGINE --> VALIDATION
    end

    SOURCE --> BUILDKIT

    BASE[(Container Base Image Registry)] --> BUILDKIT
    PACKAGES[(Package Registries)] --> BUILDKIT

    VALIDATION -.-> REGISTRY[(Publication Registry)]

    style BUILDKIT fill:#92400e,color:#fff
    style ENGINE fill:#6d28d9,color:#fff
    style VALIDATION fill:#1d4ed8,color:#fff
```

The current action does not perform the publication
operation represented by the dashed connection.

## 13. Failure Propagation

The action does not use `continue-on-error`.

| Execution Result | Action Status |
|------------------|---------------|
| Build and image verification succeed | SUCCESS |
| Buildx setup failure | FAILURE |
| Docker build failure | FAILURE |
| Local image loading failure | FAILURE |
| Missing image identifier | FAILURE |
| Image identity mismatch | FAILURE |

Execution timeouts and job permissions are controlled
by the parent workflow.

## 14. Action Usage

### 14.1. Local Repository Usage

```yaml
steps:
  - name: Checkout repository
    uses: actions/checkout@v7
    with:
      persist-credentials: false

  - name: Build container image
    id: build
    uses: ./.github/actions/docker-build
    with:
      context: .
      dockerfile: Dockerfile
      image: my-application:local
```

### 14.2. Cross-Repository Usage

```yaml
steps:
  - name: Checkout application repository
    uses: actions/checkout@v7
    with:
      persist-credentials: false

  - name: Build container image
    id: build
    uses: toma-soft/github-actions/.github/actions/docker-build@v1.0.0
    with:
      context: .
      dockerfile: Dockerfile
      image: my-application:local
```

The release reference is illustrative.

Production consumers should use a verified
release reference, preferably a full commit SHA.

### 14.3. Consuming Action Outputs

```yaml
- name: Inspect built container image
  env:
    IMAGE_ID: ${{ steps.build.outputs.image-id }}
  run: docker image inspect -- "$IMAGE_ID"
```

Action outputs allow subsequent steps to access
the identifier of the locally built image.

## 15. Execution Lifecycle

```mermaid
sequenceDiagram
    participant CI as Caller Job
    participant BX as Docker Buildx
    participant BK as BuildKit
    participant DE as Docker Engine

    CI->>BX: Initialize build environment
    CI->>BX: Build container image

    BX->>BK: Process Dockerfile and build context

    BK-->>BX: Container build result

    BX->>DE: Load container image
    BX-->>CI: Build output image ID

    CI->>DE: Inspect local image
    DE-->>CI: Actual image ID

    CI->>CI: Compare image identifiers

    alt Image identifiers match
        CI->>CI: Continue validation
    else Image identifiers differ
        CI->>CI: Fail execution
    end
```

## 16. Composite Action Testing

The shared GitHub Actions repository contains
a minimal container build test fixture.

### 16.1. Fixture Location

```text
tests/fixtures/docker-build/
├── Dockerfile
└── message.txt
```

### 16.2. Fixture Dockerfile

```dockerfile
FROM scratch

COPY message.txt /message.txt

USER 10001:10001
```

The fixture does not require an external base image.

It validates the build process and local image
loading mechanism.

It does not represent a runnable application.

### 16.3. Validation Architecture

```mermaid
flowchart TD
    CI[Central CI Workflow]

    CI --> ACTION[Docker Build Composite Action]

    FIXTURE[Container Build Test Fixture] --> ACTION

    ACTION --> IMAGE[(Local Docker Image)]
    ACTION --> OUTPUT[Image ID Output]

    IMAGE --> VERIFY{Image Available?}
    OUTPUT --> VERIFY

    VERIFY -->|Yes| PASS[Integration Check Passed]
    VERIFY -->|No| FAIL[Integration Check Failed]

    style ACTION fill:#1d4ed8,color:#fff
    style FIXTURE fill:#6d28d9,color:#fff
    style IMAGE fill:#6d28d9,color:#fff
    style VERIFY fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

### 16.4. Validation Scenarios

| Scenario | Expected Result |
|----------|-----------------|
| Valid Dockerfile and build context | PASS |
| Missing Dockerfile | FAIL |
| Invalid build instructions | FAIL |
| Image unavailable after build | FAIL |
| Missing image ID output | FAIL |
| Image ID mismatch | FAIL |

Negative validation scenarios must be tested separately.

## 17. Docker Build within the DevSecOps Architecture

The Docker Build action represents the transition
from source code validation to artifact validation.

```mermaid
flowchart TD
    SOURCE[Application Repository]

    SOURCE --> SECURITY[Source Code Security]
    SOURCE --> QUALITY[Application CI]

    SECURITY --> GATE{Required Checks Passed?}
    QUALITY --> GATE

    GATE -->|No| FAIL[Pipeline Blocked]
    GATE -->|Yes| BUILD[Docker Build Action]

    BUILD --> IMAGE[Local Container Image]

    IMAGE --> VALIDATION[Container Validation]

    VALIDATION --> RELEASE[Controlled Publication]

    style GATE fill:#92400e,color:#fff
    style BUILD fill:#1d4ed8,color:#fff
    style IMAGE fill:#6d28d9,color:#fff
    style FAIL fill:#991b1b,color:#fff
    style RELEASE fill:#166534,color:#fff
```

The diagram represents the planned delivery architecture.

The current action does not implement orchestration
between source code checks and container validation.

## 18. Limitations

- Only linux/amd64 images are currently supported.
- No multi-platform manifest generation.
- No explicit persistent build cache configuration.
- No container vulnerability scanning.
- No runtime validation.
- No SBOM generation.
- No registry authentication.
- No container image publication.
- No cryptographic artifact signing.
- No explicit provenance attestation management.
- No build secret or SSH forwarding interface.
- Build reproducibility depends on application
  dependencies and base image versioning.
- External GitHub Actions are not yet pinned
  to full commit SHAs.
- Local container images are not automatically
  shared across independent jobs.
- The test fixture does not validate application
  runtime behavior.

These limitations reflect the intentionally
restricted responsibility of the action.

## 19. Design Principles

| Principle | Description |
|-----------|-------------|
| Single Responsibility | Container image building only |
| Separation of Concerns | Build and publication are independent |
| DRY | Centralized container build implementation |
| Reusability | Cross-repository composite action |
| Build Once | Validate the built artifact before publication |
| Least Privilege | No registry write permissions required |
| Fail Closed | Build and verification failures stop execution |
| Testability | Dedicated build test fixture |
| Maintainability | Short and specialized action |
| Configurability | Caller-defined build context and image reference |
| Documentation as Code | Version-controlled documentation |

## 20. References

- [Docker Buildx](https://docs.docker.com/build/buildx/)
- [Docker BuildKit](https://docs.docker.com/build/buildkit/)
- [Docker Build Push Action](https://github.com/docker/build-push-action)
- [Docker Setup Buildx Action](https://github.com/docker/setup-buildx-action)
- [GitHub Composite Actions](https://docs.github.com/en/actions/tutorials/create-actions/create-a-composite-action)
- [GitHub Action Metadata Syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/metadata-syntax)
- [OCI Image Specification](https://github.com/opencontainers/image-spec)

---

Maintained by **TOMA Software**.
