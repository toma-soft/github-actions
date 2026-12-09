# Container SBOM Generation – Composite Action

## 1. Overview

The Container SBOM Generation composite action provides
centralized Software Bill of Materials generation for
locally built container images.

Its primary responsibility is to identify software
components contained within a container image and
represent them using the CycloneDX JSON format.

The action complements container image building,
vulnerability scanning and runtime validation.

It is maintained as a reusable CI/CD component by
TOMA Software.

## 2. Action Location

`.github/actions/sbom-generation/action.yml`

## 3. Composite Action Architecture

The action executes within the same GitHub Actions
job as the Docker Build, Trivy Image Scan and
Container Smoke Test actions.

All components operate on the same local container
image without requiring registry publication.

```mermaid
flowchart TD
    CALLER[Caller Workflow]

    subgraph JOB["GitHub Actions Job"]
        BUILD[Docker Build Action]
        SCAN[Trivy Image Scan Action]
        SMOKE[Container Smoke Test Action]
        SBOM[SBOM Generation Action]

        ENGINE[(Local Docker Engine)]

        BUILD --> ENGINE
        ENGINE --> SCAN
        ENGINE --> SMOKE
        ENGINE --> SBOM

        BUILD --> SCAN
        SCAN --> SMOKE
        SMOKE --> SBOM
    end

    CALLER --> BUILD

    SBOM --> DOCUMENT[CycloneDX JSON]

    DOCUMENT --> VALIDATE{SBOM Validation}

    VALIDATE -->|Passed| ARTIFACTS[(GitHub Artifacts)]
    VALIDATE -->|Failed| FAIL[Pipeline Blocked]

    style BUILD fill:#1d4ed8,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style SMOKE fill:#1d4ed8,color:#fff
    style SBOM fill:#1d4ed8,color:#fff
    style ENGINE fill:#6d28d9,color:#fff
    style DOCUMENT fill:#6d28d9,color:#fff
    style VALIDATE fill:#92400e,color:#fff
    style ARTIFACTS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

The action does not build, publish or sign
container images.

## 4. Software Bill of Materials

A Software Bill of Materials is a structured
inventory of software components associated
with a software artifact.

An SBOM provides visibility into the software
supply chain and supports subsequent security,
compliance and incident response processes.

### 4.1. SBOM Responsibilities

An SBOM may provide information about:

- Operating system packages.
- Application runtime components.
- Direct application dependencies.
- Transitive application dependencies.
- Component versions.
- Component identifiers.
- Declared license information.
- Dependency relationships.
- Component hashes.
- Package URLs.

The actual inventory depends on scanner
capabilities and the metadata available
within the analyzed artifact.

### 4.2. SBOM versus Vulnerability Report

| Property | SBOM | Vulnerability Report |
|----------|------|----------------------|
| Primary purpose | Component inventory | Security findings |
| Software component identification | Yes | Yes |
| Component version information | Yes | Yes |
| Known vulnerability information | Optional | Yes |
| Dependency relationships | Supported | Tool-dependent |
| Vulnerability database required | Not inherently | Typically yes |
| Future vulnerability correlation | Yes | Represents scan-time findings |

An SBOM describes the detected composition
of a software artifact.

A vulnerability report describes security
findings identified using vulnerability
intelligence available during scanning.

These artifacts provide complementary
software supply chain information.

### 4.3. Software Supply Chain Composition

```mermaid
flowchart TD
    IMAGE[Container Image]

    IMAGE --> OS[Operating System]
    IMAGE --> RUNTIME[Application Runtime]
    IMAGE --> APP[Application]

    OS --> SYSTEM[System Packages]

    APP --> DIRECT[Direct Dependencies]
    DIRECT --> TRANSITIVE[Transitive Dependencies]

    SYSTEM --> INVENTORY[Component Inventory]
    RUNTIME --> INVENTORY
    DIRECT --> INVENTORY
    TRANSITIVE --> INVENTORY

    INVENTORY --> SBOM[Software Bill of Materials]

    style IMAGE fill:#6d28d9,color:#fff
    style INVENTORY fill:#1d4ed8,color:#fff
    style SBOM fill:#6d28d9,color:#fff
```

The diagram represents a conceptual software
component inventory.

Not every software component can necessarily
be identified by automated analysis.

## 5. CycloneDX Standard

The action uses the CycloneDX JSON format.

CycloneDX is an open standard designed to
represent software and other supply chain
bill of materials information.

### 5.1. Supported Information

CycloneDX supports structured information
including:

- BOM metadata.
- Software components.
- Component identifiers.
- Package URLs.
- Dependency relationships.
- License information.
- External references.
- Hashes.
- Vulnerability information.

The current action generates an SBOM without
explicitly enabling vulnerability scanning.

### 5.2. CycloneDX Document Structure

The following example illustrates a simplified
CycloneDX document.

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.6",
  "version": 1,
  "metadata": {
    "component": {
      "type": "container",
      "name": "example-application"
    }
  },
  "components": [
    {
      "type": "library",
      "bom-ref": "pkg:pypi/fastapi@0.115.0",
      "name": "fastapi",
      "version": "0.115.0",
      "purl": "pkg:pypi/fastapi@0.115.0"
    }
  ]
}
```

The example is illustrative.

The actual CycloneDX specification version and
component metadata are determined by the
selected Trivy version and analyzed image.

The action does not hardcode a CycloneDX
specification version.

### 5.3. CycloneDX Document Architecture

```mermaid
flowchart TD
    BOM[CycloneDX Document]

    BOM --> META[Metadata]
    BOM --> COMPONENTS[Components]
    BOM --> DEPENDENCIES[Dependency Relationships]

    META --> SUBJECT[Analyzed Container Image]

    COMPONENTS --> NAME[Component Names]
    COMPONENTS --> VERSION[Component Versions]
    COMPONENTS --> PURL[Package URLs]
    COMPONENTS --> LICENSES[License Metadata]

    DEPENDENCIES --> GRAPH[Dependency Graph]

    style BOM fill:#6d28d9,color:#fff
    style META fill:#1d4ed8,color:#fff
    style COMPONENTS fill:#1d4ed8,color:#fff
    style DEPENDENCIES fill:#1d4ed8,color:#fff
    style SUBJECT fill:#6d28d9,color:#fff
    style GRAPH fill:#6d28d9,color:#fff
```

## 6. Action Components

| Component | Responsibility |
|-----------|----------------|
| GitHub Actions | Execution orchestration |
| Docker Engine | Local container image storage |
| Docker CLI | Local image verification |
| aquasecurity/setup-trivy | Trivy installation |
| Trivy CLI | Software component discovery |
| CycloneDX | Standardized SBOM representation |
| jq | Structural and identity validation |
| actions/upload-artifact | SBOM artifact storage |

## 7. Input and Output Parameters

### 7.1. Input Parameters

| Input | Required | Description |
|-------|----------|-------------|
| image-id | Yes | Identifier of the locally built container image |

The action expects the image identifier
produced by the Docker Build action.

```yaml
image-id: ${{ steps.build.outputs.image-id }}
```

The selected image must be available in
the local Docker Engine.

### 7.2. Output Parameters

| Output | Description |
|--------|-------------|
| sbom-path | Path to the generated CycloneDX document |

The action exposes the generated document
location as an output parameter.

```yaml
outputs:
  sbom-path:
    description: Path to the generated CycloneDX SBOM
    value: ${{ steps.generate.outputs.sbom-path }}
```

The output can be consumed by subsequent
steps within the same job.

Example:

```yaml
sbom-path: ${{ steps.sbom.outputs.sbom-path }}
```

The output is a local filesystem path.

It does not automatically transfer the
document between independent jobs.

### 7.3. Input and Output Architecture

```mermaid
flowchart TD
    BUILD[Docker Build Action]

    BUILD --> ID[Local Image ID]

    ID --> SBOM[SBOM Generation Action]

    SBOM --> DOCUMENT[CycloneDX JSON Document]
    SBOM --> OUTPUT[sbom-path Output]

    DOCUMENT --> STORE[(GitHub Artifacts)]

    OUTPUT -.-> ATTEST[Future Attestation Action]

    style BUILD fill:#1d4ed8,color:#fff
    style ID fill:#6d28d9,color:#fff
    style SBOM fill:#1d4ed8,color:#fff
    style DOCUMENT fill:#6d28d9,color:#fff
    style OUTPUT fill:#6d28d9,color:#fff
    style ATTEST fill:#64748b,color:#fff
```

## 8. Trivy Installation

The action uses the same Trivy installer
and binary version as the existing
Trivy security workflows.

```yaml
- name: Install Trivy
  uses: aquasecurity/setup-trivy@e07451d2e059ed86c2870430ea286b3a9e0bf241
  with:
    version: v0.77.0
```

The installer is pinned to a full commit SHA.

The scanner version is explicitly defined.

This maintains consistent scanner versioning
across centralized security components.

## 9. Container Image Identity

The action uses a local Docker image ID
instead of relying on a mutable image tag.

Example:

```text
sha256:abc123...
```

The local image identifier represents the
content hash of the image configuration.

It must not be confused with a registry
manifest digest.

### 9.1. Local Image Verification

Before generating the SBOM, the action
verifies that the requested image exists.

```bash
docker image inspect -- "$IMAGE_ID" > /dev/null
```

A missing or invalid image reference
causes action failure.

### 9.2. Shared Artifact Identity

```mermaid
flowchart TD
    BUILD[Docker Build Action]

    BUILD --> ID[Local Image ID]

    ID --> SCAN[Vulnerability Scan]
    ID --> SMOKE[Container Smoke Test]
    ID --> SBOM[SBOM Generation]

    SCAN --> REPORT[Security Reports]
    SMOKE --> RESULT[Runtime Validation Result]
    SBOM --> INVENTORY[Component Inventory]

    style BUILD fill:#1d4ed8,color:#fff
    style ID fill:#6d28d9,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style SMOKE fill:#1d4ed8,color:#fff
    style SBOM fill:#1d4ed8,color:#fff
    style REPORT fill:#6d28d9,color:#fff
    style RESULT fill:#6d28d9,color:#fff
    style INVENTORY fill:#6d28d9,color:#fff
```

Using a consistent local image identifier
helps preserve artifact identity throughout
the container validation process.

## 10. SBOM Generation

The action generates the SBOM using
the Trivy image command.

```bash
trivy image \
  --image-src docker \
  --no-progress \
  --format cyclonedx \
  --output "$SBOM_PATH" \
  "$IMAGE_ID"
```

### 10.1. Command Configuration

| Parameter | Responsibility |
|-----------|----------------|
| --image-src docker | Restrict image lookup to Docker Engine |
| --no-progress | Suppress progress bar output |
| --format cyclonedx | Generate CycloneDX JSON |
| --output | Define SBOM output location |
| IMAGE_ID | Identify the analyzed local image |

### 10.2. Local Image Source

```bash
--image-src docker
```

Restricts container image lookup to
the local Docker Engine.

The action does not fall back to a
remote registry image.

This prevents accidentally generating
an inventory for a different remotely
available artifact.

### 10.3. Component Discovery

```mermaid
flowchart TD
    IMAGE[Local Container Image]

    IMAGE --> LAYERS[Container Filesystem Layers]
    IMAGE --> CONFIG[Image Configuration]

    LAYERS --> DISCOVERY[Software Component Discovery]
    CONFIG --> DISCOVERY

    DISCOVERY --> OS[Operating System Packages]
    DISCOVERY --> APP[Application Packages]

    OS --> INVENTORY[Detected Component Inventory]
    APP --> INVENTORY

    INVENTORY --> FORMAT[CycloneDX Serialization]

    FORMAT --> SBOM[sbom.cdx.json]

    style IMAGE fill:#6d28d9,color:#fff
    style DISCOVERY fill:#1d4ed8,color:#fff
    style INVENTORY fill:#6d28d9,color:#fff
    style FORMAT fill:#1d4ed8,color:#fff
    style SBOM fill:#6d28d9,color:#fff
```

The diagram represents a simplified logical
view of SBOM generation.

### 10.4. Vulnerability Scanning

The action does not explicitly enable:

```bash
--scanners vuln
```

Trivy CycloneDX generation normally produces
an SBOM without vulnerability scanning unless
vulnerability scanning is explicitly enabled.

Vulnerability policy enforcement remains
the responsibility of the Trivy Image Scan
composite action.

Component discovery may still be performed
independently by both actions.

The current implementation does not reuse
the previous vulnerability scan report.

## 11. SBOM Validation

The action performs lightweight structural
and artifact identity validation.

```bash
test -s "$SBOM_PATH"

jq -e --arg image_id "$IMAGE_ID" '
  .bomFormat == "CycloneDX" and
  (.specVersion | type == "string") and
  (.metadata.component.type == "container") and
  ((.components // []) | type == "array") and
  any(.metadata.component.properties[]?;
    .name == "aquasecurity:trivy:ImageID" and
    .value == $image_id)
' "$SBOM_PATH"
```

### 11.1. Structural Validation

The action verifies:

- The output document exists and is not empty.
- The document contains valid JSON.
- The BOM format is CycloneDX.
- A specification version is present as a string.
- The subject component is a container.
- The components field is an array when present.

An empty component inventory is permitted.

Some valid container images may contain no
detectable software packages.

### 11.2. Artifact Identity Validation

The action evaluates the Trivy-specific
image identity property:

```text
aquasecurity:trivy:ImageID
```

The recorded image identifier must match
the expected local Docker image identifier.

This verifies consistency between the
requested image and generated SBOM metadata.

The check depends on the metadata format
provided by the selected Trivy version.

### 11.3. Validation Architecture

```mermaid
flowchart TD
    DOCUMENT[CycloneDX Document]

    DOCUMENT --> FILE{Document Exists?}

    FILE -->|No| FAIL[Validation Failed]
    FILE -->|Yes| STRUCTURE{Expected JSON Structure?}

    STRUCTURE -->|No| FAIL
    STRUCTURE -->|Yes| IDENTITY{Image ID Matches?}

    EXPECTED[Expected Local Image ID] --> IDENTITY

    IDENTITY -->|No| FAIL
    IDENTITY -->|Yes| PASS[Validation Passed]

    PASS --> UPLOAD[Upload SBOM]

    style DOCUMENT fill:#6d28d9,color:#fff
    style EXPECTED fill:#6d28d9,color:#fff
    style FILE fill:#92400e,color:#fff
    style STRUCTURE fill:#92400e,color:#fff
    style IDENTITY fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

### 11.4. Validation Scope

The current implementation does not perform
complete CycloneDX JSON Schema validation.

It also does not cryptographically verify
the authenticity of the generated SBOM.

These capabilities may be introduced
as separate enhancements.

## 12. Artifact Management

The SBOM is generated outside the
checked-out application repository.

```text
${RUNNER_TEMP}/sbom-reports/
└── sbom.cdx.json
```

| Property | Value |
|----------|-------|
| Artifact name | container-sbom |
| Document name | sbom.cdx.json |
| Format | CycloneDX JSON |
| Retention period | 14 days |

The document is uploaded after successful
generation and validation.

```yaml
- name: Upload SBOM
  uses: actions/upload-artifact@v7
  with:
    name: container-sbom
    retention-days: 14
    path: ${{ steps.generate.outputs.sbom-path }}
    if-no-files-found: error
```

The document can be downloaded from the
GitHub Actions workflow execution.

The current retention period is intended
for CI validation artifacts.

Long-term storage of release SBOMs must
be implemented separately.

## 13. Failure Propagation

The action does not use continue-on-error.

| Execution Result | Action Status |
|------------------|---------------|
| SBOM generation and validation succeed | SUCCESS |
| Local image unavailable | FAILURE |
| Trivy installation failure | FAILURE |
| SBOM generation failure | FAILURE |
| Missing or empty SBOM | FAILURE |
| Invalid JSON document | FAILURE |
| Unexpected BOM format | FAILURE |
| Missing image identity property | FAILURE |
| Image identity mismatch | FAILURE |
| Artifact upload failure | FAILURE |
| Empty component inventory | Not automatically blocked |

A successful action confirms that the
implemented generation and validation
steps have completed successfully.

It does not guarantee complete software
component inventory coverage.

## 14. Execution Lifecycle

```mermaid
sequenceDiagram
    participant CI as Caller Job
    participant DE as Docker Engine
    participant TR as Trivy Scanner
    participant VAL as SBOM Validator
    participant STORE as GitHub Artifacts

    CI->>DE: Verify local image ID

    DE-->>CI: Image available

    CI->>TR: Generate CycloneDX SBOM

    TR->>DE: Retrieve local image data

    DE-->>TR: Image configuration and filesystem

    TR->>TR: Discover software components

    TR-->>CI: sbom.cdx.json

    CI->>VAL: Validate structure and image identity

    alt Valid SBOM
        VAL-->>CI: Validation passed
        CI->>STORE: Upload SBOM
        STORE-->>CI: Artifact stored
    else Invalid SBOM
        VAL-->>CI: Validation failed
        CI->>CI: Stop execution
    end
```

## 15. SBOM within the Software Supply Chain

The action represents an additional stage
of the Build Once container delivery
architecture.

```mermaid
flowchart TD
    SOURCE[Application Source Code]

    SOURCE --> BUILD[Docker Build Action]

    BUILD --> IMAGE[Local Container Image]

    IMAGE --> SCAN[Trivy Image Scan]

    SCAN --> SMOKE[Container Smoke Test]

    SMOKE --> SBOM[SBOM Generation]

    SBOM --> GATE{Required Checks Passed?}

    GATE -->|No| BLOCK[Publication Blocked]
    GATE -->|Yes| PUBLISH[Registry Publication]

    PUBLISH --> DIGEST[Registry Manifest Digest]

    DIGEST --> SIGN[Artifact Signing]

    SBOM --> DOCUMENT[CycloneDX Document]

    DOCUMENT -.-> ATTEST[Future SBOM Attestation]
    DIGEST -.-> ATTEST

    style BUILD fill:#1d4ed8,color:#fff
    style IMAGE fill:#6d28d9,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style SMOKE fill:#1d4ed8,color:#fff
    style SBOM fill:#1d4ed8,color:#fff
    style GATE fill:#92400e,color:#fff
    style BLOCK fill:#991b1b,color:#fff
    style DOCUMENT fill:#6d28d9,color:#fff
    style DIGEST fill:#6d28d9,color:#fff
    style SIGN fill:#166534,color:#fff
```

The container image should not be rebuilt
between validation and publication.

Downstream release components must preserve
the identity of the validated artifact.

Registry publication and signing are outside
the responsibility of this action.

## 16. SBOM and Vulnerability Management

An SBOM can support vulnerability assessment
after the original container image has
been built and published.

New vulnerability information can be
correlated with previously identified
software components.

### 16.1. Vulnerability Correlation

```mermaid
flowchart TD
    RELEASE[Published Container Image]

    RELEASE --> SBOM[Stored Release SBOM]

    DB[(Updated Vulnerability Intelligence)]

    SBOM --> MATCH[Component and CVE Correlation]
    DB --> MATCH

    MATCH --> DECISION{Affected Component Found?}

    DECISION -->|Yes| REVIEW[Security Impact Assessment]
    DECISION -->|No| CONTINUE[Continue Monitoring]

    REVIEW --> REMEDIATE[Remediation Decision]

    style SBOM fill:#6d28d9,color:#fff
    style DB fill:#6d28d9,color:#fff
    style MATCH fill:#1d4ed8,color:#fff
    style DECISION fill:#92400e,color:#fff
    style REVIEW fill:#92400e,color:#fff
    style CONTINUE fill:#166534,color:#fff
```

The diagram describes a potential downstream
vulnerability management process.

Continuous vulnerability monitoring is not
implemented by this action.

### 16.2. Potential Security Use Cases

- Software supply chain visibility.
- Vulnerability impact assessment.
- Dependency inventory management.
- Incident response.
- Software component traceability.
- License review.
- Release artifact documentation.
- Continuous vulnerability monitoring.
- Compliance evidence collection.

These use cases require appropriate
downstream processes and tooling.

## 17. Future SBOM Attestation

Uploading an SBOM as a GitHub Artifact
does not establish a cryptographically
verifiable relationship with a published
container image.

A future release component may use Cosign
to create a signed SBOM attestation
associated with a registry manifest digest.

```mermaid
flowchart TD
    IMAGE[Validated Local Image]

    IMAGE --> PUBLISH[Publish Container Image]
    IMAGE --> SBOM[Generate CycloneDX SBOM]

    PUBLISH --> DIGEST[Registry Manifest Digest]

    DIGEST --> ATTEST[Cosign Attestation]
    SBOM --> ATTEST

    OIDC[Trusted CI Identity] --> ATTEST

    ATTEST --> SIGNED[Signed SBOM Attestation]

    SIGNED --> REGISTRY[(OCI Registry)]

    style IMAGE fill:#6d28d9,color:#fff
    style SBOM fill:#6d28d9,color:#fff
    style DIGEST fill:#6d28d9,color:#fff
    style ATTEST fill:#1d4ed8,color:#fff
    style OIDC fill:#92400e,color:#fff
    style SIGNED fill:#166534,color:#fff
```

The current sbom-path output provides an
interface for future attestation integration.

The release process must verify that the
published image corresponds to the
locally validated image.

The current implementation does not:

- Sign the SBOM.
- Generate an in-toto attestation.
- Request an OIDC token.
- Publish an OCI attestation.
- Verify artifact signatures.

## 18. Security Considerations

### 18.1. Parent Workflow Permissions

Composite actions inherit permissions
from their parent GitHub Actions job.

SBOM generation does not require
registry publication permissions.

Validation jobs should use minimal
GitHub token permissions.

```yaml
permissions:
  contents: read
```

### 18.2. Local Docker Engine Access

The action accesses the Docker Engine
available on the GitHub-hosted runner.

Docker Engine access is a privileged
capability within the execution environment.

The scanner must execute within an
appropriately isolated CI job.

### 18.3. Input Handling

Caller-controlled image identifiers
are passed through environment variables.

```yaml
env:
  IMAGE_ID: ${{ inputs.image-id }}
```

Shell variable expansions are quoted
during execution.

### 18.4. Information Disclosure

An SBOM may expose information about
software components, versions, dependency
relationships and internal software metadata.

SBOM publication must therefore follow
the information disclosure policy of
the consuming application repository.

Workflow artifacts should be treated
as potentially sensitive supply chain data.

### 18.5. Trust Boundaries

```mermaid
flowchart TD
    subgraph RUNNER["GitHub-hosted Runner"]
        IMAGE[(Local Docker Engine)]
        TRIVY[Trivy Component Discovery]
        DOCUMENT[CycloneDX Document]
        VALIDATE[SBOM Validation]

        IMAGE --> TRIVY
        TRIVY --> DOCUMENT
        DOCUMENT --> VALIDATE
    end

    VALIDATE --> STORE[(GitHub Artifacts)]

    TOOLCHAIN[External Scanner Toolchain] --> TRIVY

    style IMAGE fill:#6d28d9,color:#fff
    style TRIVY fill:#1d4ed8,color:#fff
    style DOCUMENT fill:#6d28d9,color:#fff
    style VALIDATE fill:#1d4ed8,color:#fff
    style TOOLCHAIN fill:#92400e,color:#fff
    style STORE fill:#6d28d9,color:#fff
```

The scanner toolchain represents an
external software supply chain dependency.

The action does not implement complete
network isolation.

Repository-local scanner configuration
may influence component discovery.

## 19. Action Usage

### 19.1. Local Repository Usage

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
      image: application:local

  - name: Scan container image
    uses: ./.github/actions/trivy-image-scan
    with:
      image-id: ${{ steps.build.outputs.image-id }}

  - name: Run container smoke test
    uses: ./.github/actions/container-smoke-test
    with:
      image-id: ${{ steps.build.outputs.image-id }}

  - name: Generate container SBOM
    id: sbom
    uses: ./.github/actions/sbom-generation
    with:
      image-id: ${{ steps.build.outputs.image-id }}
```

All composite actions operate within
the same GitHub Actions job.

### 19.2. Cross-Repository Usage

```yaml
- name: Generate container SBOM
  id: sbom
  uses: toma-soft/github-actions/.github/actions/sbom-generation@v1.0.0
  with:
    image-id: ${{ steps.build.outputs.image-id }}
```

The release reference is illustrative.

Production consumers should use a verified
release reference, preferably a full
commit SHA.

### 19.3. Consuming Action Outputs

```yaml
- name: Verify generated SBOM path
  env:
    SBOM_PATH: ${{ steps.sbom.outputs.sbom-path }}
  run: test -s "$SBOM_PATH"
```

The generated document remains available
to subsequent steps in the same job.

## 20. Composite Action Testing

The shared GitHub Actions repository
reuses the existing HTTP application
fixture for SBOM generation testing.

### 20.1. Fixture Location

```text
tests/fixtures/container-smoke-test/
├── Dockerfile
└── app.py
```

The fixture uses a Python slim base
image and a non-root runtime user.

Unlike the original scratch-based fixture,
this image contains operating system
packages and an application runtime.

No additional test fixture is required.

### 20.2. Validation Architecture

```mermaid
flowchart TD
    CI[Central CI Workflow]

    FIXTURE[HTTP Application Fixture] --> BUILD

    CI --> BUILD[Docker Build Action]

    BUILD --> ID[Local Image ID]

    ID --> SCAN[Trivy Image Scan]

    SCAN --> SMOKE[Container Smoke Test]

    SMOKE --> SBOM[SBOM Generation]

    SBOM --> VALIDATE{Valid SBOM?}

    VALIDATE -->|Yes| PASS[Integration Check Passed]
    VALIDATE -->|No| FAIL[Integration Check Failed]

    style FIXTURE fill:#6d28d9,color:#fff
    style ID fill:#6d28d9,color:#fff
    style BUILD fill:#1d4ed8,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style SMOKE fill:#1d4ed8,color:#fff
    style SBOM fill:#1d4ed8,color:#fff
    style VALIDATE fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

### 20.3. Validation Scenarios

| Scenario | Expected Result |
|----------|-----------------|
| Valid local container image | PASS |
| Missing local image | FAIL |
| SBOM generation failure | FAIL |
| Missing SBOM document | FAIL |
| Invalid JSON document | FAIL |
| Incorrect BOM format | FAIL |
| Missing image identity metadata | FAIL |
| Image identity mismatch | FAIL |
| Artifact upload failure | FAIL |
| Empty component inventory | PASS if other checks succeed |

Negative validation scenarios must be
tested separately.

Successful fixture execution confirms
component integration but does not establish
complete SBOM inventory coverage.

## 21. Limitations

- Only locally available Docker images are supported.
- Only CycloneDX JSON output is implemented.
- Complete JSON Schema validation is not implemented.
- Inventory accuracy depends on scanner capabilities.
- Not every software component can be discovered.
- License metadata may be incomplete.
- Dependency relationships may be incomplete.
- Empty component inventories are permitted.
- Repository-local scanner configuration may affect results.
- No explicit vulnerability scanning during SBOM generation.
- No continuous vulnerability monitoring.
- No license compliance policy enforcement.
- No SBOM signature verification.
- No cryptographic SBOM attestation.
- No registry publication.
- No long-term release SBOM storage.
- No multi-platform SBOM aggregation.
- Fixed artifact names assume one invocation
  per workflow execution.
- Not all external GitHub Actions are pinned
  to full commit SHAs.

The generated SBOM represents the inventory
discovered by the selected scanner.

It must not be interpreted as a guarantee
of complete software composition knowledge.

## 22. Design Principles

| Principle | Description |
|-----------|-------------|
| Single Responsibility | Container SBOM generation |
| Separation of Concerns | Independent scanning and inventory generation |
| DRY | Centralized SBOM implementation |
| Reusability | Cross-repository composite action |
| Build Once | Inventory the existing built artifact |
| Artifact Identity | Consistent local image identification |
| Standardization | CycloneDX JSON representation |
| Fail Closed | Generation and validation failures stop execution |
| Least Privilege | No registry write permissions required |
| Traceability | Structured software component inventory |
| Defense in Depth | Complement existing security controls |
| Interoperability | Standard machine-readable SBOM format |
| Testability | Existing runnable application fixture |
| Documentation as Code | Version-controlled documentation |

## 23. References

- [Trivy Documentation](https://trivy.dev/docs/latest/)
- [Trivy SBOM Generation](https://trivy.dev/docs/latest/guide/supply-chain/sbom/)
- [Trivy Image CLI Reference](https://trivy.dev/docs/latest/guide/references/configuration/cli/trivy_image/)
- [CycloneDX Standard](https://cyclonedx.org/)
- [CycloneDX Specification](https://github.com/CycloneDX/specification)
- [Package URL](https://github.com/package-url/purl-spec)
- [Sigstore Cosign](https://docs.sigstore.dev/cosign/overview/)
- [OWASP Dependency-Track](https://dependencytrack.org/)
- [GitHub Composite Actions](https://docs.github.com/en/actions/tutorials/create-actions/create-a-composite-action)

---

Maintained by **TOMA Software**.
