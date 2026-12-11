# Container CI – Reusable Workflow

## 1. Overview

The Container CI reusable workflow provides centralized
container image validation for application repositories.

It orchestrates existing composite actions responsible
for image building, vulnerability scanning, runtime
validation and SBOM generation.

Workflow location:

`.github/workflows/container-ci.yml`

Maintained by TOMA Software.

## 2. Architecture

```mermaid
flowchart TD
    CALLER[Caller Workflow]

    CALLER --> CI[Container CI]

    subgraph JOB["Container Validation Job"]
        BUILD[Docker Build]
        SCAN[Trivy Image Scan]
        SMOKE[Container Smoke Test]
        SBOM[SBOM Generation]

        BUILD --> SCAN
        SCAN --> SMOKE
        SMOKE --> SBOM
    end

    CI --> BUILD

    SBOM --> GATE{Validation Passed?}

    GATE -->|Yes| PASS[CI Passed]
    GATE -->|No| FAIL[CI Failed]

    style CI fill:#6d28d9,color:#fff
    style BUILD fill:#1d4ed8,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style SMOKE fill:#1d4ed8,color:#fff
    style SBOM fill:#1d4ed8,color:#fff
    style GATE fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

All composite actions execute within the same job
and operate on the same local container image.

The workflow does not publish or sign container images.

## 3. Workflow Components

| Component | Responsibility |
|-----------|----------------|
| Docker Build | Build and load a local image |
| Trivy Image Scan | Detect container vulnerabilities |
| Container Smoke Test | Validate application availability |
| SBOM Generation | Generate CycloneDX component inventory |

The workflow provides orchestration rather than
duplicating component-specific implementation logic.

Each composite action remains independently
maintainable and reusable.

## 4. Input Parameters

| Input | Default | Description |
|-------|---------|-------------|
| context | . | Docker build context |
| dockerfile | Dockerfile | Dockerfile location |
| container-port | 8080 | Internal HTTP port |
| health-path | /health | Application health endpoint |
| startup-timeout | 60 | Startup retry window |

All inputs are optional.

The workflow currently expects an HTTP application
compatible with the Container Smoke Test action.

## 5. Artifact Identity

The workflow follows the Build Once principle.

The Docker Build action produces a local image
identifier consumed by subsequent actions.

```mermaid
flowchart TD
    BUILD[Docker Build]

    BUILD --> ID[Local Image ID]

    ID --> SCAN[Trivy Image Scan]
    ID --> SMOKE[Container Smoke Test]
    ID --> SBOM[SBOM Generation]

    SCAN --> REPORTS[Security Reports]
    SBOM --> INVENTORY[CycloneDX SBOM]

    style BUILD fill:#1d4ed8,color:#fff
    style ID fill:#6d28d9,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style SMOKE fill:#1d4ed8,color:#fff
    style SBOM fill:#1d4ed8,color:#fff
    style REPORTS fill:#6d28d9,color:#fff
    style INVENTORY fill:#6d28d9,color:#fff
```

The image is not rebuilt between validation stages.

The local image tag is:

`container-ci:local`

The image identifier is used for artifact validation
instead of relying on the mutable local tag.

## 6. Action Reference Resolution

The workflow uses repository-relative action references.

```yaml
uses: $/.github/actions/docker-build
```

The `$` reference resolves against the repository and
ref defining the workflow.

This allows reusable workflows to reference their
own composite actions when invoked from another
application repository.

| Reference | Resolution |
|-----------|------------|
| ./ | Checked-out workspace |
| $/ | Repository defining the workflow |
| owner/repo/path@ref | Explicit repository reference |

The checkout step retrieves application source code
from the caller repository.

Composite action implementations remain centrally
maintained in the shared GitHub Actions repository.

## 7. Security Considerations

The workflow uses minimal GitHub token permissions.

```yaml
permissions:
  contents: read
```

| Security Control | Implementation |
|------------------|----------------|
| Repository access | Read-only token permission |
| Checkout credentials | Not persisted |
| Image identity | Local Docker image ID |
| Vulnerability gate | Trivy Image Scan |
| Runtime hardening | Container Smoke Test |
| Component inventory | CycloneDX SBOM |
| Registry publication | Not performed |
| OIDC token permission | Not requested |
| Failure propagation | No continue-on-error |

The workflow does not require additional secrets.

Validation failures stop subsequent workflow steps.

The workflow must not be interpreted as a complete
security certification of the container image.

## 8. Workflow Artifacts

The workflow produces artifacts through its
underlying composite actions.

| Artifact | Description | Retention |
|----------|-------------|-----------|
| trivy-image-reports | Vulnerability reports | 14 days |
| container-sbom | CycloneDX JSON document | 14 days |

The locally built container image remains on the
runner during job execution.

It is not published to a container registry or
exported for use by independent jobs.

Reports may contain sensitive dependency information
and must follow repository disclosure policies.

## 9. Workflow Usage and Testing

### Local Repository Usage

```yaml
jobs:
  container:
    uses: ./.github/workflows/container-ci.yml
    with:
      context: tests/fixtures/container-smoke-test
      dockerfile: tests/fixtures/container-smoke-test/Dockerfile
      container-port: "8080"
      health-path: "/health"
      startup-timeout: "60"
```

### Cross-Repository Usage

```yaml
jobs:
  container:
    uses: toma-soft/github-actions/.github/workflows/container-ci.yml@main
```

The main reference is intended for integration testing.

Production consumers should use verified release
references, preferably full commit SHAs.

### Integration Testing

The central CI workflow invokes Container CI using
the existing HTTP application fixture.

```text
tests/fixtures/container-smoke-test/
├── Dockerfile
└── app.py
```

| Scenario | Expected Result |
|----------|-----------------|
| Valid application image | PASS |
| Docker build failure | FAIL |
| Blocking vulnerability | FAIL |
| Application startup failure | FAIL |
| Invalid health endpoint | FAIL |
| SBOM generation failure | FAIL |
| SBOM validation failure | FAIL |

Negative validation scenarios must be tested separately.

## 10. Software Supply Chain Integration

```mermaid
flowchart TD
    SOURCE[Application Source Code]

    SOURCE --> CI[Container CI Workflow]

    CI --> BUILD[Docker Build]
    BUILD --> SCAN[Trivy Image Scan]
    SCAN --> SMOKE[Container Smoke Test]
    SMOKE --> SBOM[SBOM Generation]

    SBOM --> GATE{Validation Passed?}

    GATE -->|Yes| PASS[CI Passed]
    GATE -->|No| FAIL[CI Failed]

    PASS -.-> RELEASE[Independent Release Workflow]

    RELEASE -.-> GHCR[GHCR Publication]
    GHCR -.-> COSIGN[Cosign Signing]

    style CI fill:#6d28d9,color:#fff
    style BUILD fill:#1d4ed8,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style SMOKE fill:#1d4ed8,color:#fff
    style SBOM fill:#1d4ed8,color:#fff
    style GATE fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

An independent release workflow must build and validate
its own artifact before publication.

A successful CI execution does not automatically
transfer its local image to the release workflow.

### Limitations

- Single-platform linux/amd64 image validation.
- HTTP-based application smoke testing.
- No registry publication.
- No cryptographic signing.
- No SBOM attestation.
- No image export between independent jobs.
- Fixed artifact names assume one workflow invocation.
- External action references are not all SHA-pinned.

### References

- [GitHub Reusable Workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
- [GitHub Workflow Syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [GitHub Composite Actions](https://docs.github.com/en/actions/tutorials/create-actions/create-a-composite-action)
- [Docker Documentation](https://docs.docker.com/)
- [Trivy Documentation](https://trivy.dev/docs/latest/)

---

Maintained by **TOMA Software**.
