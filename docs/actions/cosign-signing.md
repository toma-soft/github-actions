# Cosign Keyless Signing – Composite Action

## 1. Overview

The Cosign Keyless Signing composite action provides
centralized cryptographic signing and verification
of published container images.

It uses Sigstore and GitHub OpenID Connect (OIDC)
to sign container images without managing long-lived
private signing keys.

Action location:

`.github/actions/cosign-signing/action.yml`

Maintained by TOMA Software.

## 2. Architecture

```mermaid
flowchart TD
    CI[Trusted Release Workflow]

    CI --> OIDC[GitHub OIDC]
    OIDC --> TOKEN[OIDC Identity Token]

    CI --> COSIGN[Cosign]
    TOKEN --> COSIGN

    COSIGN --> KEY[Ephemeral Key Pair]

    KEY --> FULCIO[Fulcio CA]
    TOKEN --> FULCIO

    FULCIO --> CERT[Short-lived Certificate]

    DIGEST[Registry Manifest Digest] --> SIGN[Artifact Signing]

    CERT --> SIGN
    KEY --> SIGN

    SIGN --> REKOR[(Rekor Transparency Log)]
    SIGN --> GHCR[(GitHub Container Registry)]

    GHCR --> VERIFY[Signature Verification]
    REKOR --> VERIFY

    VERIFY --> GATE{Trusted Signature?}

    GATE -->|Yes| PASS[Release Verified]
    GATE -->|No| FAIL[Release Failed]

    style COSIGN fill:#1d4ed8,color:#fff
    style FULCIO fill:#1d4ed8,color:#fff
    style TOKEN fill:#6d28d9,color:#fff
    style KEY fill:#6d28d9,color:#fff
    style CERT fill:#6d28d9,color:#fff
    style REKOR fill:#6d28d9,color:#fff
    style SIGN fill:#1d4ed8,color:#fff
    style VERIFY fill:#1d4ed8,color:#fff
    style GATE fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

The action operates on an existing published
container image identified by its registry
manifest digest.

## 3. Sigstore Components

| Component | Responsibility |
|-----------|----------------|
| Cosign | Artifact signing and verification |
| GitHub OIDC | Workflow identity authentication |
| Fulcio | Short-lived certificate issuance |
| Rekor | Transparency logging |
| GHCR | Container image and signature storage |

### Keyless Signing

Cosign generates an ephemeral key pair.

Fulcio validates the OIDC identity and issues
a short-lived certificate associated with the
public key and authenticated identity.

The private key is not maintained as a
long-lived GitHub repository secret.

### Transparency Logging

Rekor provides transparency evidence associated
with signing operations.

Signature verification uses trusted Sigstore
verification material, certificate identity
and transparency evidence.

A transparency log does not independently
establish that an artifact is secure.

## 4. Input Parameters

| Input | Required | Description |
|-------|----------|-------------|
| image-ref | Yes | Immutable GHCR image reference |
| certificate-identity | Yes | Expected signing workflow identity |

Example image reference:

```text
ghcr.io/toma-soft/application@sha256:...
```

Example certificate identity:

```text
https://github.com/toma-soft/github-actions/.github/workflows/ghcr-publish-test.yml@refs/heads/main
```

The image reference must include a registry
manifest digest.

Mutable image tags are not accepted as
signing targets.

The expected certificate identity must be
defined by a trusted caller.

## 5. Authentication and Permissions

The action uses GitHub Actions workload identity
rather than a manually managed signing key.

Required parent job permissions:

```yaml
permissions:
  contents: read
  packages: write
  id-token: write
```

| Permission | Responsibility |
|------------|----------------|
| contents: read | Repository checkout |
| packages: write | Signature publication |
| id-token: write | GitHub OIDC token retrieval |

The parent job must also authenticate to GHCR.

The existing GHCR Publish action provides
registry authentication for subsequent steps
within the same job.

Composite actions inherit permissions from
their parent job.

Regular pull request validation jobs must not
receive unnecessary publication or signing
permissions.

## 6. Container Image Signing

The action installs Cosign using the official
Sigstore installer.

```yaml
uses: sigstore/cosign-installer@v4.1.4
with:
  cosign-release: v3.1.5
```

The image is signed using its immutable
registry reference.

```bash
cosign sign --yes "$IMAGE_REF"
```

### Signing by Digest

```mermaid
flowchart TD
    LOCAL[Validated Local Image]

    LOCAL --> PUSH[GHCR Publication]

    PUSH --> DIGEST[Registry Manifest Digest]

    DIGEST --> SIGN[Cosign Signing]

    OIDC[GitHub OIDC Identity] --> SIGN

    SIGN --> SIGNATURE[Cryptographic Signature]
    SIGNATURE --> REGISTRY[(GHCR)]

    style LOCAL fill:#6d28d9,color:#fff
    style PUSH fill:#1d4ed8,color:#fff
    style DIGEST fill:#6d28d9,color:#fff
    style SIGN fill:#1d4ed8,color:#fff
    style OIDC fill:#92400e,color:#fff
    style SIGNATURE fill:#166534,color:#fff
```

The image is not rebuilt during signing.

The local Docker image ID must not be confused
with the registry manifest digest.

## 7. Signature Verification

The action verifies the signature immediately
after signing.

```bash
cosign verify \
  --certificate-identity "$CERTIFICATE_IDENTITY" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  "$IMAGE_REF"
```

Verification requires a valid signature and
the expected certificate identity and issuer.

```mermaid
flowchart TD
    IMAGE[Published Image Digest]

    IMAGE --> VERIFY[Cosign Verify]

    POLICY[Expected Certificate Identity] --> VERIFY
    ISSUER[Expected OIDC Issuer] --> VERIFY
    TRUST[Sigstore Trust Material] --> VERIFY

    VERIFY --> GATE{Verification Passed?}

    GATE -->|Yes| PASS[Trusted Signature]
    GATE -->|No| FAIL[Release Failed]

    style IMAGE fill:#6d28d9,color:#fff
    style POLICY fill:#6d28d9,color:#fff
    style VERIFY fill:#1d4ed8,color:#fff
    style GATE fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

The action does not use unrestricted certificate
identity or issuer regular expressions.

Successful signature verification confirms
that a valid signature matches the configured
identity policy.

It does not prove that the image contains no
vulnerabilities or malicious components.

## 8. Security Considerations

| Security Control | Implementation |
|------------------|----------------|
| Signing target | Immutable registry digest |
| Authentication | GitHub OIDC |
| Key management | Ephemeral signing keys |
| Certificate authority | Fulcio |
| Transparency | Rekor |
| Identity verification | Exact certificate identity |
| Issuer verification | GitHub Actions OIDC issuer |
| Failure propagation | No continue-on-error |

### Reusable Workflow Identity

For GitHub Actions, Fulcio derives the signing
certificate identity from the job_workflow_ref
claim.

When reusable workflows are introduced, the
certificate identity may identify the called
workflow rather than the application caller.

Production verification policies should also
restrict the expected source repository and
source reference.

### Trust Boundaries

Signing must execute only in trusted release
workflows.

OIDC and registry write permissions are scoped
to the parent job rather than individual
composite action steps.

Untrusted application code must not execute
in a privileged signing job.

A failed signature verification does not
automatically delete the already published
container image.

### Limitations

- No SBOM attestation.
- No build provenance attestation.
- No automatic signature cleanup.
- No Kubernetes admission policy.
- No automatic rollback after signing failure.
- External actions are not all pinned to full SHAs.
- Source repository claims are not independently
  enforced by the current verification command.

## 9. Action Usage and Testing

### Local Repository Usage

```yaml
- name: Sign and verify container image
  uses: ./.github/actions/cosign-signing
  with:
    image-ref: ${{ steps.publish.outputs.image-ref }}
    certificate-identity: https://github.com/toma-soft/github-actions/.github/workflows/ghcr-publish-test.yml@refs/heads/main
```

### Cross-Repository Usage

```yaml
- name: Sign and verify container image
  uses: toma-soft/github-actions/.github/actions/cosign-signing@v1.0.0
  with:
    image-ref: ${{ steps.publish.outputs.image-ref }}
    certificate-identity: https://github.com/toma-soft/application/.github/workflows/release.yml@refs/heads/main
```

This example assumes direct execution from
the application release workflow.

The release reference is illustrative.

Production consumers should use verified
action references, preferably full commit SHAs.

### Integration Testing

The action extends the existing manual
GHCR publication test workflow.

`.github/workflows/ghcr-publish-test.yml`

The workflow executes from the main branch
and publishes to the dedicated test package.

```text
ghcr.io/toma-soft/ci-test-image
```

| Scenario | Expected Result |
|----------|-----------------|
| Valid signing and verification | PASS |
| Mutable image tag supplied | FAIL |
| Invalid registry reference | FAIL |
| Missing OIDC permission | FAIL |
| Insufficient registry permissions | FAIL |
| Unexpected certificate identity | FAIL |
| Signature verification failure | FAIL |

Negative validation scenarios must be
tested separately.

## 10. Software Supply Chain Integration

```mermaid
flowchart TD
    BUILD[Docker Build]
    BUILD --> SCAN[Trivy Image Scan]
    SCAN --> SMOKE[Container Smoke Test]
    SMOKE --> SBOM[SBOM Generation]
    SBOM --> PUSH[GHCR Publication]

    PUSH --> DIGEST[Registry Manifest Digest]

    DIGEST --> SIGN[Cosign Keyless Signing]
    SIGN --> VERIFY[Signature Verification]

    VERIFY --> GATE{Trusted Artifact?}

    GATE -->|Yes| RELEASE[Verified Release]
    GATE -->|No| FAIL[Release Failed]

    RELEASE -.-> KYVERNO[Future Kyverno Admission Control]

    SBOM -.-> ATTEST[Future SBOM Attestation]
    DIGEST -.-> ATTEST

    style BUILD fill:#1d4ed8,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style SMOKE fill:#1d4ed8,color:#fff
    style SBOM fill:#1d4ed8,color:#fff
    style PUSH fill:#1d4ed8,color:#fff
    style DIGEST fill:#6d28d9,color:#fff
    style SIGN fill:#1d4ed8,color:#fff
    style VERIFY fill:#1d4ed8,color:#fff
    style GATE fill:#92400e,color:#fff
    style RELEASE fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

The signing action completes the cryptographic
artifact verification stage of the container
delivery process.

Future extensions may include:

- Signed CycloneDX SBOM attestations.
- Build provenance attestations.
- Source repository identity enforcement.
- Kyverno admission control.
- Independent deployment-time verification.

### References

- [Sigstore Documentation](https://docs.sigstore.dev/)
- [Cosign](https://github.com/sigstore/cosign)
- [Cosign Installer](https://github.com/sigstore/cosign-installer)
- [Fulcio](https://github.com/sigstore/fulcio)
- [Rekor](https://github.com/sigstore/rekor)
- [Signature Verification](https://docs.sigstore.dev/cosign/verifying/verify/)
- [GitHub OIDC](https://docs.github.com/en/actions/concepts/security/openid-connect)

---

Maintained by **TOMA Software**.
