# GHCR Publish – Composite Action

## 1. Overview

The GHCR Publish composite action provides centralized
publication of validated local container images to
GitHub Container Registry.

The action publishes an existing image without rebuilding it
and verifies the published image configuration identity.

Action location:

`.github/actions/ghcr-publish/action.yml`

Maintained by TOMA Software.

## 2. Architecture

```mermaid
flowchart TD
    BUILD[Docker Build] --> SCAN[Trivy Image Scan]
    SCAN --> SMOKE[Container Smoke Test]
    SMOKE --> SBOM[SBOM Generation]

    SBOM --> LOGIN[GHCR Authentication]
    LOGIN --> TAG[Tag Local Image]
    TAG --> PUSH[Publish Image]

    PUSH --> REGISTRY[(GHCR)]
    REGISTRY --> DIGEST[Manifest Digest]

    DIGEST --> VERIFY{Image Identity Matches?}

    VERIFY -->|Yes| PASS[Publication Verified]
    VERIFY -->|No| FAIL[Release Failed]

    style LOGIN fill:#1d4ed8,color:#fff
    style PUSH fill:#1d4ed8,color:#fff
    style REGISTRY fill:#6d28d9,color:#fff
    style DIGEST fill:#6d28d9,color:#fff
    style VERIFY fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

The action operates within the same job as the build
and container validation components.

It does not perform security scanning or runtime testing
itself. The caller must enforce the required checks
before invoking publication.

## 3. Input and Output Parameters

### Inputs

| Input | Required | Description |
|-------|----------|-------------|
| image-id | Yes | Validated local Docker image ID |
| image-name | Yes | GHCR repository name without tag |
| image-tag | Yes | Container image tag |
| registry-token | Yes | Authorized registry token |

### Outputs

| Output | Description |
|--------|-------------|
| digest | Published registry manifest digest |
| image-ref | Immutable registry image reference |

Example output:

```text
ghcr.io/toma-soft/application@sha256:...
```

## 4. Authentication and Permissions

The action uses the official Docker Login Action.

```yaml
uses: docker/login-action@v4
with:
  registry: ghcr.io
  username: ${{ github.actor }}
  password: ${{ inputs.registry-token }}
  logout: true
```

The caller can provide the automatically generated
GitHub Actions token.

```yaml
registry-token: ${{ secrets.GITHUB_TOKEN }}
```

Required job permissions:

```yaml
permissions:
  contents: read
  packages: write
```

The token must have permission to publish
the selected container package.

A separate Personal Access Token is not required
when the GitHub token has sufficient package access.

Composite actions inherit permissions from their
parent job and cannot independently restrict them.

## 5. Container Image Publication

The action validates input formats and verifies
that the requested local image exists.

The existing image is tagged and published.

```bash
TARGET="${IMAGE_NAME}:${IMAGE_TAG}"

docker tag "$IMAGE_ID" "$TARGET"

docker push "$TARGET" | tee "$PUSH_LOG"
```

The action does not execute another Docker build.

```mermaid
flowchart TD
    ID[Validated Local Image ID]

    ID --> TAG[Assign Registry Tag]
    TAG --> PUSH[Docker Push]
    PUSH --> GHCR[(GitHub Container Registry)]

    GHCR --> DIGEST[Registry Manifest Digest]

    style ID fill:#6d28d9,color:#fff
    style TAG fill:#1d4ed8,color:#fff
    style PUSH fill:#1d4ed8,color:#fff
    style DIGEST fill:#6d28d9,color:#fff
```

Image tags may be overwritten.

The caller is responsible for defining the
appropriate versioning and tag management policy.

## 6. Artifact Identity Verification

The local Docker image ID and registry manifest
digest represent different content identifiers.

| Identifier | Responsibility |
|------------|----------------|
| Local image ID | Image configuration identity |
| Manifest digest | Registry manifest identity |
| Image tag | Human-readable image reference |

The action extracts the manifest digest returned
by the Docker Push command.

The published manifest is then retrieved using
its immutable digest reference.

```bash
REMOTE_CONFIG_ID=$(docker buildx imagetools inspect \
  --raw "$IMAGE_REF" | jq -er '.config.digest')

test "$REMOTE_CONFIG_ID" = "$IMAGE_ID"
```

```mermaid
flowchart TD
    LOCAL[Expected Local Image ID]

    REMOTE[Published Registry Manifest]
    REMOTE --> CONFIG[Remote Configuration Digest]

    LOCAL --> CHECK{Identifiers Match?}
    CONFIG --> CHECK

    CHECK -->|Yes| PASS[Verification Passed]
    CHECK -->|No| FAIL[Verification Failed]

    style LOCAL fill:#6d28d9,color:#fff
    style CONFIG fill:#6d28d9,color:#fff
    style CHECK fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

This verifies image configuration identity.

It does not independently verify every remote layer
or establish cryptographic publisher authenticity.

The current implementation expects a single-platform
image manifest.

## 7. Security Considerations

| Security Control | Implementation |
|------------------|----------------|
| Build Once | Publish an existing local image |
| Input validation | Image ID, name and tag syntax |
| Registry authentication | GitHub Actions token |
| Artifact identity | Configuration digest comparison |
| Immutable reference | Registry manifest digest |
| Failure propagation | No continue-on-error |
| Credential cleanup | Docker Login Action logout |

Publication must be restricted to trusted workflows.

Regular PR validation jobs must not receive
package publication permissions.

The action does not perform automatic rollback
or delete an image when post-publication
verification fails.

## 8. Action Usage

### Local Repository Usage

```yaml
- name: Publish container image
  id: publish
  uses: ./.github/actions/ghcr-publish
  with:
    image-id: ${{ steps.build.outputs.image-id }}
    image-name: ghcr.io/toma-soft/application
    image-tag: v1.0.0
    registry-token: ${{ secrets.GITHUB_TOKEN }}
```

### Cross-Repository Usage

```yaml
- name: Publish container image
  id: publish
  uses: toma-soft/github-actions/.github/actions/ghcr-publish@v1.0.0
  with:
    image-id: ${{ steps.build.outputs.image-id }}
    image-name: ghcr.io/toma-soft/application
    image-tag: v1.0.0
    registry-token: ${{ secrets.GITHUB_TOKEN }}
```

The release reference is illustrative.

Production consumers should use verified release
references, preferably full commit SHAs.

### Consuming Outputs

```yaml
- name: Display published image
  env:
    IMAGE_REF: ${{ steps.publish.outputs.image-ref }}
  run: echo "$IMAGE_REF"
```

The immutable reference can be passed to
subsequent signing and deployment steps.

## 9. Integration Testing

Publication is tested using a dedicated
manual workflow:

`.github/workflows/ghcr-publish-test.yml`

The workflow reuses the existing HTTP application
fixture and container validation actions.

The test publishes to:

```text
ghcr.io/toma-soft/ci-test-image
```

Unique test tags prevent accidental replacement
of unrelated application releases.

| Scenario | Expected Result |
|----------|-----------------|
| Valid local image | PASS |
| Invalid input format | FAIL |
| Missing local image | FAIL |
| Registry authentication failure | FAIL |
| Insufficient package permissions | FAIL |
| Publication failure | FAIL |
| Missing manifest digest | FAIL |
| Configuration digest mismatch | FAIL |

Negative validation scenarios must be tested separately.

## 10. Software Supply Chain Integration

```mermaid
flowchart TD
    BUILD[Docker Build] --> SCAN[Trivy Image Scan]
    SCAN --> SMOKE[Container Smoke Test]
    SMOKE --> SBOM[SBOM Generation]
    SBOM --> PUBLISH[GHCR Publish]

    PUBLISH --> DIGEST[Registry Manifest Digest]

    DIGEST -.-> SIGN[Cosign Signing]
    DIGEST -.-> DEPLOY[Kubernetes Deployment]

    style BUILD fill:#1d4ed8,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style SMOKE fill:#1d4ed8,color:#fff
    style SBOM fill:#1d4ed8,color:#fff
    style PUBLISH fill:#1d4ed8,color:#fff
    style DIGEST fill:#6d28d9,color:#fff
    style SIGN fill:#166534,color:#fff
```

### Limitations

- Single-platform image manifests only.
- No cryptographic image signing.
- No SBOM attestation.
- No automatic registry package cleanup.
- No automatic rollback after publication.
- No immutable tag enforcement.
- Digest extraction depends on Docker Push output.
- External actions are not all pinned to full SHAs.

Image signing and deployment are outside
the responsibility of this action.

### References

- [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [Docker Login Action](https://github.com/docker/login-action)
- [Docker Image Push](https://docs.docker.com/reference/cli/docker/image/push/)
- [Docker Imagetools Inspect](https://docs.docker.com/reference/cli/docker/buildx/imagetools/inspect/)
- [OCI Image Specification](https://github.com/opencontainers/image-spec)

---

Maintained by **TOMA Software**.
