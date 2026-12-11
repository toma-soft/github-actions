# Container Release – Reusable Workflow

## 1. Overview

The Container Release reusable workflow provides
centralized container validation, publication
and cryptographic signing.

It orchestrates existing composite actions without
duplicating their implementation logic.

Workflow location:

`.github/workflows/container-release.yml`

Maintained by TOMA Software.

## 2. Architecture

```mermaid
flowchart TD
    CALLER[Caller Workflow]

    CALLER --> TRUST{Trusted Source?}

    TRUST -->|No| BLOCK[Release Blocked]
    TRUST -->|Yes| BUILD[Docker Build]

    BUILD --> SCAN[Trivy Image Scan]
    SCAN --> SMOKE[Container Smoke Test]
    SMOKE --> SBOM[SBOM Generation]

    SBOM --> PUSH[GHCR Publish]
    PUSH --> DIGEST[Registry Manifest Digest]

    DIGEST --> SIGN[Cosign Keyless Signing]
    SIGN --> VERIFY[Signature Verification]

    VERIFY --> RELEASE[Verified Release]

    style TRUST fill:#92400e,color:#fff
    style BLOCK fill:#991b1b,color:#fff
    style BUILD fill:#1d4ed8,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style SMOKE fill:#1d4ed8,color:#fff
    style SBOM fill:#1d4ed8,color:#fff
    style PUSH fill:#1d4ed8,color:#fff
    style DIGEST fill:#6d28d9,color:#fff
    style SIGN fill:#1d4ed8,color:#fff
    style VERIFY fill:#1d4ed8,color:#fff
    style RELEASE fill:#166534,color:#fff
```

All container operations execute sequentially
within the same release job.

## 3. Workflow Components

| Component | Responsibility |
|-----------|----------------|
| Source Validation | Validate branch, event and registry namespace |
| Docker Build | Build the local container image |
| Trivy Image Scan | Enforce vulnerability policy |
| Container Smoke Test | Validate runtime availability |
| SBOM Generation | Generate CycloneDX inventory |
| GHCR Publish | Publish and verify image identity |
| Cosign Signing | Sign and verify the published image |

The workflow follows the Build Once principle.

The image is not rebuilt between validation
and publication.

## 4. Input and Output Parameters

### Inputs

| Input | Default | Required |
|-------|---------|----------|
| context | . | No |
| dockerfile | Dockerfile | No |
| container-port | 8080 | No |
| health-path | /health | No |
| startup-timeout | 60 | No |
| image-name | None | Yes |
| image-tag | None | Yes |
| certificate-identity | None | Yes |

### Outputs

| Output | Description |
|--------|-------------|
| digest | Published registry manifest digest |
| image-ref | Immutable registry image reference |

Outputs should only be consumed after
successful workflow completion.

Example immutable reference:

`ghcr.io/toma-soft/application@sha256:...`

## 5. Trusted Source Validation

The workflow validates the release source
before starting the privileged release job.

| Control | Required Value |
|---------|----------------|
| Git reference | refs/heads/main |
| Event | push or workflow_dispatch |
| Registry | ghcr.io |
| Registry namespace | Repository owner |

```mermaid
flowchart TD
    EVENT[Workflow Invocation]

    EVENT --> REF{Main Branch?}
    REF -->|No| FAIL[Release Blocked]
    REF -->|Yes| TYPE{Allowed Event?}

    TYPE -->|No| FAIL
    TYPE -->|Yes| OWNER{Allowed Namespace?}

    OWNER -->|No| FAIL
    OWNER -->|Yes| PASS[Release Authorized]

    style REF fill:#92400e,color:#fff
    style TYPE fill:#92400e,color:#fff
    style OWNER fill:#92400e,color:#fff
    style FAIL fill:#991b1b,color:#fff
    style PASS fill:#166534,color:#fff
```

Branch protection and repository access
controls must be configured independently.

Namespace validation does not enforce
exclusive package ownership.

## 6. Permissions and Trust Boundaries

The workflow separates source validation
from privileged container publication.

| Permission | Source Validation | Release |
|------------|-------------------|---------|
| contents: read | Yes | Yes |
| packages: write | No | Yes |
| id-token: write | No | Yes |

The caller must grant sufficient permissions.

```yaml
permissions:
  contents: read
  packages: write
  id-token: write
```

Registry authentication uses GITHUB_TOKEN.

The workflow does not require long-lived
private signing keys.

Build and validation steps currently execute
within the privileged release job.

Therefore, the release source and referenced
actions must be trusted.

## 7. Artifact Identity and Signing

The workflow preserves artifact identity
throughout the container release process.

```mermaid
flowchart TD
    BUILD[Docker Build]

    BUILD --> ID[Local Image ID]

    ID --> SCAN[Vulnerability Scan]
    ID --> SMOKE[Smoke Test]
    ID --> SBOM[SBOM Generation]
    ID --> PUSH[GHCR Publication]

    PUSH --> DIGEST[Registry Manifest Digest]

    DIGEST --> SIGN[Cosign Signing]
    SIGN --> VERIFY[Signature Verification]

    style ID fill:#6d28d9,color:#fff
    style DIGEST fill:#6d28d9,color:#fff
    style PUSH fill:#1d4ed8,color:#fff
    style SIGN fill:#1d4ed8,color:#fff
    style VERIFY fill:#166534,color:#fff
```

Cosign verifies:

- Cryptographic signature validity.
- Expected certificate identity.
- GitHub Actions OIDC issuer.
- Source repository.
- Source Git reference.
- Required transparency evidence.

The reusable workflow identity is distinct
from the application source repository.

The workflow does not generate signed SBOM
or build provenance attestations.

## 8. Workflow Usage

### Cross-Repository Usage

```yaml
jobs:
  release:
    permissions:
      contents: read
      packages: write
      id-token: write

    uses: toma-soft/github-actions/.github/workflows/container-release.yml@main

    with:
      image-name: ghcr.io/toma-soft/application
      image-tag: sha-${{ github.sha }}

      certificate-identity: https://github.com/toma-soft/github-actions/.github/workflows/container-release.yml@refs/heads/main
```

The main reference is intended for integration.

Production consumers should use verified
release references, preferably full commit SHAs.

The expected certificate identity must match
the selected reusable workflow reference.

### Consuming Outputs

```yaml
  deploy:
    needs: release
    runs-on: ubuntu-latest

    steps:
      - name: Display verified artifact
        env:
          IMAGE_REF: ${{ needs.release.outputs.image-ref }}
        run: echo "$IMAGE_REF"
```

Deployment implementation is outside
the responsibility of this workflow.

## 9. Integration Testing

The reusable workflow is tested through:

`.github/workflows/ghcr-publish-test.yml`

The integration test publishes to:

`ghcr.io/toma-soft/ci-test-image`

Unique tags prevent replacement of
unrelated application releases.

| Scenario | Expected Result |
|----------|-----------------|
| Trusted source and valid image | PASS |
| Unauthorized branch | FAIL |
| Unauthorized event | FAIL |
| Blocking vulnerability | FAIL |
| Smoke test failure | FAIL |
| SBOM generation failure | FAIL |
| Publication failure | FAIL |
| Signature verification failure | FAIL |

Negative scenarios must be tested separately.

## 10. Software Supply Chain Integration

```mermaid
flowchart TD
    SOURCE[Application Source Code]

    SOURCE --> CI[Container CI]
    SOURCE --> RELEASE[Container Release]

    CI --> VALIDATION[Container Validation]

    RELEASE --> VALIDATION2[Container Validation]
    VALIDATION2 --> PUSH[GHCR Publication]
    PUSH --> SIGN[Cosign Signing]

    SIGN --> VERIFIED[Verified Image Digest]

    VERIFIED -.-> GITOPS[GitOps Repository]
    GITOPS -.-> ARGO[Argo CD]
    ARGO -.-> K8S[Kubernetes]

    style CI fill:#6d28d9,color:#fff
    style RELEASE fill:#6d28d9,color:#fff
    style VALIDATION fill:#1d4ed8,color:#fff
    style VALIDATION2 fill:#1d4ed8,color:#fff
    style PUSH fill:#1d4ed8,color:#fff
    style SIGN fill:#1d4ed8,color:#fff
    style VERIFIED fill:#166534,color:#fff
```

### Limitations

- Single-platform linux/amd64 images.
- Releases restricted to main.
- No SBOM attestation.
- No build provenance attestation.
- No automatic GitOps updates.
- No automatic registry rollback.
- Shared privileges within the release job.
- External actions are not all SHA-pinned.

### References

- [GitHub Reusable Workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
- [GitHub OIDC](https://docs.github.com/en/actions/concepts/security/openid-connect)
- [Sigstore](https://docs.sigstore.dev/)
- [Cosign](https://github.com/sigstore/cosign)
- [Trivy](https://trivy.dev/docs/latest/)

---

Maintained by **TOMA Software**.
