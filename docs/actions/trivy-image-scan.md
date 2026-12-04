# Trivy Container Image Scan – Composite Action

## 1. Overview

The Trivy Image Scan composite action provides centralized
container image vulnerability scanning for application
repositories.

Its primary responsibility is to identify vulnerabilities
within locally built container images before publication
to a container registry.

The action analyzes operating system packages and
supported application dependencies contained within
the container image.

It complements the existing Trivy SCA and Trivy
Misconfiguration workflows.

It is maintained as a reusable CI/CD component by
TOMA Software.

## 2. Action Location

`.github/actions/trivy-image-scan/action.yml`

## 3. Composite Action Architecture

The action executes within the same GitHub Actions job
as the Docker Build composite action.

This allows both components to access the same local
Docker Engine and container image.

```mermaid
flowchart TD
    CALLER[Caller Workflow]

    subgraph JOB["GitHub Actions Job"]
        BUILD[Docker Build Action]
        ENGINE[(Local Docker Engine)]
        TRIVY[Trivy Image Scan Action]
        REPORTS[Security Reports]
        GATE{Security Quality Gate}

        BUILD --> ENGINE
        ENGINE --> TRIVY
        TRIVY --> REPORTS
        REPORTS --> GATE
    end

    CALLER --> BUILD

    GATE -->|Passed| CONTINUE[Continue Validation]
    GATE -->|Failed| BLOCK[Pipeline Blocked]

    style BUILD fill:#1d4ed8,color:#fff
    style TRIVY fill:#1d4ed8,color:#fff
    style ENGINE fill:#6d28d9,color:#fff
    style REPORTS fill:#6d28d9,color:#fff
    style GATE fill:#92400e,color:#fff
    style CONTINUE fill:#166534,color:#fff
    style BLOCK fill:#991b1b,color:#fff
```

Container image building and publication are outside
the responsibility of this action.

## 4. Security Scanning Scope

The centralized DevSecOps architecture provides
multiple complementary security controls.

| Component | Analysis Target |
|-----------|-----------------|
| Gitleaks | Repository secrets |
| Semgrep | Application source code |
| Trivy SCA | Application dependency manifests |
| Trivy Misconfig | Infrastructure and configuration files |
| Trivy Image Scan | Built container image |

Container image scanning provides visibility into
software components present in the final build artifact.

### 4.1. Container Image Composition

```mermaid
flowchart TD
    IMAGE[Container Image]

    IMAGE --> BASE[Base Image Components]
    IMAGE --> SYSTEM[Operating System Packages]
    IMAGE --> RUNTIME[Application Runtime]
    IMAGE --> LIBS[Application Dependencies]
    IMAGE --> APP[Application Code]

    BASE --> SCAN[Trivy Vulnerability Analysis]
    SYSTEM --> SCAN
    RUNTIME --> SCAN
    LIBS --> SCAN

    SCAN --> FINDINGS[Identified Vulnerabilities]

    style IMAGE fill:#6d28d9,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style FINDINGS fill:#6d28d9,color:#fff
```

The actual analysis scope depends on the package
ecosystems supported by Trivy and the information
available within the container image.

The vulnerability scanner does not replace static
application source code analysis.

## 5. Action Components

| Component | Responsibility |
|-----------|----------------|
| GitHub Actions | Execution orchestration |
| Docker Engine | Local container image storage |
| Docker CLI | Local image verification |
| aquasecurity/setup-trivy | Trivy installation |
| Trivy CLI | Container vulnerability scanning |
| Trivy Vulnerability DB | Vulnerability intelligence |
| actions/upload-artifact | Security report storage |
| Security Quality Gate | Vulnerability policy enforcement |

## 6. Input Parameters

| Input | Required | Description |
|-------|----------|-------------|
| image-id | Yes | Identifier of the locally built container image |

The action expects the image identifier produced
by a preceding container build operation.

Example:

```yaml
image-id: ${{ steps.build.outputs.image-id }}
```

The selected image must be available within the
local Docker Engine of the current job.

## 7. Container Image Identity

The action uses a local Docker image ID instead
of relying on a mutable image tag.

Example image identifier:

```text
sha256:abc123...
```

The local image ID identifies the container image
configuration by its content hash.

It must not be confused with a registry manifest
digest.

### 7.1. Mutable Image Tags

```mermaid
flowchart TD
    TAG["application:latest"]

    TAG -->|Initial reference| A[Image A]
    TAG -.->|After retagging| B[Image B]

    style TAG fill:#92400e,color:#fff
    style A fill:#166534,color:#fff
    style B fill:#991b1b,color:#fff
```

An image tag may reference different images
at different points in time.

### 7.2. Image ID Based Validation

```mermaid
flowchart TD
    BUILD[Docker Build Action]

    BUILD --> ID[Local Image ID]

    ID --> SCAN[Trivy Image Scan]
    ID --> SMOKE[Container Smoke Test]
    ID --> SBOM[SBOM Generation]

    style BUILD fill:#1d4ed8,color:#fff
    style ID fill:#6d28d9,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style SMOKE fill:#1d4ed8,color:#fff
    style SBOM fill:#1d4ed8,color:#fff
```

Using a consistent local image identifier helps
preserve artifact identity across validation steps.

Smoke testing and SBOM generation are separate
components of the planned container delivery
architecture.

## 8. Trivy Installation

The action uses the Aqua Security Trivy installer.

```yaml
- name: Install Trivy
  uses: aquasecurity/setup-trivy@e07451d2e059ed86c2870430ea286b3a9e0bf241
  with:
    version: v0.77.0
```

The installer is pinned to a full commit SHA.

The Trivy binary version is explicitly defined
to maintain consistency across the centralized
security workflows.

### 8.1. Version Management

Explicit scanner versioning provides:

- Controlled scanner upgrades.
- Consistent scanner behavior.
- Improved troubleshooting.
- Reduced dependency on mutable action references.

The vulnerability database is updated independently
of the scanner binary version.

Consequently, scan results may change between
executions even when the image and scanner
version remain unchanged.

## 9. Local Image Verification

Before starting the vulnerability analysis,
the action verifies that the requested image
exists in the local Docker Engine.

```bash
docker image inspect -- "$IMAGE_ID" > /dev/null
```

A missing or invalid image reference causes
the action to fail.

### 9.1. Verification Architecture

```mermaid
flowchart TD
    INPUT[Image ID]

    INPUT --> INSPECT[Docker Image Inspect]

    ENGINE[(Local Docker Engine)] --> INSPECT

    INSPECT --> CHECK{Image Exists?}

    CHECK -->|Yes| SCAN[Start Vulnerability Scan]
    CHECK -->|No| FAIL[Action Failed]

    style INPUT fill:#6d28d9,color:#fff
    style INSPECT fill:#1d4ed8,color:#fff
    style ENGINE fill:#6d28d9,color:#fff
    style CHECK fill:#92400e,color:#fff
    style SCAN fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

## 10. Container Vulnerability Scanning

The action performs a vulnerability scan using
the Trivy image command.

```bash
trivy image \
  --image-src docker \
  --no-progress \
  --scanners vuln \
  --format json \
  --output "${RUNNER_TEMP}/trivy-image-reports/trivy-image.json" \
  "$IMAGE_ID"
```

### 10.1. Scan Configuration

| Parameter | Responsibility |
|-----------|----------------|
| --image-src docker | Restrict image lookup to Docker Engine |
| --no-progress | Suppress progress bar output |
| --scanners vuln | Enable vulnerability scanning |
| --format json | Generate structured JSON results |
| --output | Define report output location |

### 10.2. Local Image Source

```bash
--image-src docker
```

Trivy supports multiple container image sources.

The current implementation restricts image
lookup to the local Docker Engine.

```mermaid
flowchart TD
    TRIVY[Trivy Scanner]

    TRIVY --> DOCKER[(Local Docker Engine)]
    TRIVY -.-> CONTAINERD[Containerd]
    TRIVY -.-> PODMAN[Podman]
    TRIVY -.-> REMOTE[Remote Image Registry]

    style TRIVY fill:#1d4ed8,color:#fff
    style DOCKER fill:#166534,color:#fff
    style CONTAINERD fill:#64748b,color:#fff
    style PODMAN fill:#64748b,color:#fff
    style REMOTE fill:#64748b,color:#fff
```

Dashed connections represent image sources
that are not enabled in the current implementation.

Restricting image lookup prevents fallback
to a remote container image when the expected
local artifact is unavailable.

### 10.3. Vulnerability Scanner

```bash
--scanners vuln
```

Only vulnerability scanning is enabled.

Secret scanning, license scanning and image
configuration analysis are not enabled by
this action.

These controls may be implemented separately.

### 10.4. Vulnerability Intelligence

Trivy uses vulnerability intelligence databases
to identify known security issues in supported
software components.

```mermaid
flowchart TD
    IMAGE[Local Container Image]

    IMAGE --> DISCOVERY[Software Component Discovery]

    DISCOVERY --> PACKAGES[Detected Packages]

    PACKAGES --> MATCH[Version and Vulnerability Matching]

    DB[(Vulnerability Database)] --> MATCH

    MATCH --> FINDINGS[Vulnerability Findings]

    FINDINGS --> REPORT[JSON Security Report]

    styl[118;1:3ue DISCOVERY fill:#1d4ed8,color:#fff
    style PACKAGES fill:#6d28d9,color:#fff
    style MATCH fill:#1d4ed8,color:#fff
    style DB fill:#6d28d9,color:#fff
    style REPORT fill:#6d28d9,color:#fff
```

The diagram represents a simplified logical
view of container vulnerability analysis.

## 11. Single Scan Architecture

The action performs one vulnerability scan
against the container image.

The resulting JSON report is reused for
subsequent report conversion and security
policy enforcement.

```mermaid
flowchart TD
    IMAGE[Local Container Image]

    IMAGE --> SCAN[Trivy Image Scan]

    SCAN --> JSON[JSON Report]

    JSON --> CONVERT[Trivy Convert]
    CONVERT --> SARIF[SARIF Report]

    JSON --> GATE[Security Quality Gate]

    JSON --> ARTIFACTS[(GitHub Artifacts)]
    SARIF --> ARTIFACTS

    style IMAGE fill:#6d28d9,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style JSON fill:#6d28d9,color:#fff
    style CONVERT fill:#1d4ed8,color:#fff
    style SARIF fill:#6d28d9,color:#fff
    style GATE fill:#92400e,color:#fff
    style ARTIFACTS fill:#6d28d9,color:#fff
```

### 11.1. Benefits

- Reduced redundant scanning operations.
- Consistent results across report formats.
- Reduced workflow execution overhead.
- Simplified troubleshooting.
- Independent security policy evaluation.

## 12. Report Generation

### 12.1. JSON Report

The vulnerability scan generates a structured
JSON report.

```text
trivy-image.json
```

Depending on the detected software components,
the report may contain:

- Container image metadata.
- Operating system information.
- Detected packages.
- Vulnerability identifiers.
- Installed package versions.
- Fixed package versions.
- Vulnerability severity.
- Vulnerability descriptions.
- Advisory references.

The JSON report is the primary analysis artifact
used by the Security Quality Gate.

### 12.2. SARIF Report

```bash
trivy convert \
  --format sarif \
  --output "${RUNNER_TEMP}/trivy-image-reports/trivy-image.sarif" \
  "${RUNNER_TEMP}/trivy-image-reports/trivy-image.json"
```

SARIF stands for Static Analysis Results
Interchange Format.

The report provides a standardized representation
of security findings for compatible external
analysis platforms.

The current implementation stores the SARIF
report as a workflow artifact.

GitHub Code Scanning integration is not
implemented by this action.

## 13. Artifact Management

Reports are generated outside the checked-out
application repository.

```text
${RUNNER_TEMP}/trivy-image-reports/
├── trivy-image.json
└── trivy-image.sarif
```

| Property | Value |
|----------|-------|
| Artifact name | trivy-image-reports |
| JSON report | trivy-image.json |
| SARIF report | trivy-image.sarif |
| Retention period | 14 days |

The artifact upload step executes before the
Security Quality Gate.

This allows reports containing blocking
vulnerabilities to remain available for review.

Missing report artifacts cause an upload error.

If scanning or report conversion fails before
the upload step, artifact publication may
be skipped.

## 14. Security Quality Gate

The action evaluates the generated JSON
report using Trivy Convert.

```bash
trivy convert \
  --scanners vuln \
  --format table \
  --severity CRITICAL \
  --exit-code 1 \
  "${RUNNER_TEMP}/trivy-image-reports/trivy-image.json"
```

### 14.1. Vulnerability Severity Policy

| Severity | Blocking |
|----------|----------|
| UNKNOWN | No |
| LOW | No |
| MEDIUM | No |
| HIGH | No |
| CRITICAL | Yes |

All detected vulnerability severities are
included in the initial scan results, subject
to the effective Trivy configuration.

The Security Quality Gate evaluates findings
classified as CRITICAL.

### 14.2. Unfixed Vulnerabilities

The action does not explicitly enable:

```bash
--ignore-unfixed
```

CRITICAL vulnerabilities without an available
fix may therefore block successful execution.

Exceptions must be managed through an explicitly
governed vulnerability acceptance process.

Such an exception management process is outside
the scope of the current action.

### 14.3. Quality Gate Decision Flow

```mermaid
flowchart TD
    REPORT[JSON Vulnerability Report]

    REPORT --> FILTER[Filter CRITICAL Findings]

    FILTER --> CHECK{CRITICAL Vulnerabilities Found?}

    CHECK -->|No| PASS[Exit Code 0]
    CHECK -->|Yes| FAIL[Exit Code 1]

    PASS --> CONTINUE[Continue Container Validation]
    FAIL --> BLOCK[Pipeline Blocked]

    style REPORT fill:#6d28d9,color:#fff
    style FILTER fill:#1d4ed8,color:#fff
    style CHECK fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style CONTINUE fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
    style BLOCK fill:#991b1b,color:#fff
```

### 14.4. Summary Table Rendering

```bash
--scanners vuln
```

When used with Trivy Convert, this parameter
identifies the scanners associated with the
existing JSON report for summary table rendering.

It does not initiate a new vulnerability scan.

### 14.5. Failure Propagation

The action does not use `continue-on-error`.

| Execution Result | Action Status |
|------------------|---------------|
| No blocking findings | SUCCESS |
| CRITICAL vulnerability detected | FAILURE |
| Local image unavailable | FAILURE |
| Trivy installation failure | FAILURE |
| Vulnerability scan failure | FAILURE |
| Report conversion failure | FAILURE |
| Artifact upload failure | FAILURE |

Job execution timeouts are managed by the
parent workflow.

## 15. Build Once Architecture

The action is designed to validate an existing
container image rather than create a new one.

```mermaid
flowchart TD
    SOURCE[Application Source Code]

    SOURCE --> BUILD[Docker Build Action]

    BUILD --> IMAGE[Local Container Image ID]

    IMAGE --> SCAN[Trivy Image Scan Action]

    SCAN --> GATE{Security Quality Gate}

    GATE -->|Passed| SMOKE[Container Smoke Test]
    GATE -->|Failed| BLOCK[Publication Blocked]

    SMOKE --> SBOM[SBOM Generation]

    SBOM --> PUBLISH[Registry Publication]

    PUBLISH --> SIGN[Artifact Signing]

    style BUILD fill:#1d4ed8,color:#fff
    style IMAGE fill:#6d28d9,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style GATE fill:#92400e,color:#fff
    style BLOCK fill:#991b1b,color:#fff
    style SIGN fill:#166534,color:#fff
```

The same locally built image should be used
throughout validation and publication.

Downstream components must preserve the identity
of the validated artifact.

The current action does not perform runtime
testing, publication or artifact signing.

## 16. Security Considerations

### 16.1. Parent Workflow Permissions

Composite actions inherit permissions from
their parent job.

The vulnerability scanner does not require
container registry publication permissions.

Validation jobs should use minimal permissions.

```yaml
permissions:
  contents: read
```

### 16.2. Local Docker Engine Access

The action accesses the Docker Engine available
on the GitHub-hosted runner.

Docker Engine access is a privileged capability
within the execution environment.

The scanner must therefore execute within
an appropriately isolated CI job.

### 16.3. Registry Independence

The action does not require registry credentials
to access the locally built image.

However, network access may still be required
for scanner installation, vulnerability database
updates and supported analysis operations.

### 16.4. Input Handling

Caller-controlled image identifiers are passed
to shell commands using environment variables.

```yaml
env:
  IMAGE_ID: ${{ inputs.image-id }}
```

Shell variable expansions are quoted to avoid
direct expression interpolation into shell scripts.

### 16.5. Trust Boundaries

```mermaid
flowchart TD
    subgraph RUNNER["GitHub-hosted Runner"]
        IMAGE[(Local Docker Engine)]
        SCAN[Trivy Scanner]
        REPORTS[Security Reports]

        IMAGE --> SCAN
        SCAN --> REPORTS
    end

    DB[(External Vulnerability DB)] --> SCAN

    REPORTS --> STORE[(GitHub Artifacts)]

    style IMAGE fill:#6d28d9,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style DB fill:#92400e,color:#fff
    style REPORTS fill:#6d28d9,color:#fff
    style STORE fill:#6d28d9,color:#fff
```

The vulnerability database represents an
external trust dependency.

### 16.6. Scanner Configuration

Trivy may consume repository-local configuration
and vulnerability suppression files.

Such configuration can affect scanning results
and security policy enforcement.

A future implementation should introduce
centrally governed scanner configuration
and vulnerability exception management.

## 17. Action Usage

### 17.1. Local Repository Usage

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
```

Both composite actions execute within
the same job.

### 17.2. Cross-Repository Usage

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
      image: application:local

  - name: Scan container image
    uses: toma-soft/github-actions/.github/actions/trivy-image-scan@v1.0.0
    with:
      image-id: ${{ steps.build.outputs.image-id }}
```

The release reference is illustrative.

Production consumers should use a verified
release reference, preferably a full commit SHA.

## 18. Execution Lifecycle

```mermaid
sequenceDiagram
    participant CI as Caller Job
    participant DE as Docker Engine
    participant TR as Trivy Scanner
    participant DB as Vulnerability Database
    participant STORE as GitHub Artifacts
    participant GATE as Security Quality Gate

    CI->>DE: Verify local image ID
    DE-->>CI: Image available

    CI->>TR: Start vulnerability scan
    TR->>DB: Retrieve vulnerability intelligence
    DB-->>TR: Vulnerability data

    TR->>DE: Analyze local container image
    DE-->>TR: Container image data

    TR-->>CI: JSON vulnerability report

    CI->>TR: Convert JSON to SARIF
    TR-->>CI: SARIF report

    CI->>STORE: Upload security reports
    STORE-->>CI: Reports stored

    CI->>GATE: Evaluate CRITICAL findings

    alt No blocking vulnerabilities
        GATE-->>CI: Exit code 0
    else CRITICAL vulnerabilities detected
        GATE-->>CI: Exit code 1
    end
```

The diagram represents the normal execution
path of the composite action.

## 19. Composite Action Testing

The shared GitHub Actions repository validates
the Trivy Image Scan action using the existing
Docker Build test fixture.

### 19.1. Fixture Location

```text
tests/fixtures/docker-build/
├── Dockerfile
└── message.txt
```

### 19.2. Fixture Dockerfile

```dockerfile
FROM scratch

COPY message.txt /message.txt

USER 10001:10001
```

The fixture contains no conventional operating
system packages or application dependencies.

It is intended to validate:

- Local image discovery.
- Composite action integration.
- Trivy execution.
- JSON report generation.
- SARIF report generation.
- Artifact upload.
- Non-blocking Quality Gate execution.

The fixture does not establish meaningful
vulnerability detection coverage.

### 19.3. Validation Architecture

```mermaid
flowchart TD
    CI[Central CI Workflow]

    FIXTURE[Container Build Test Fixture] --> BUILD

    CI --> BUILD[Docker Build Action]

    BUILD --> ID[Local Image ID]

    ID --> SCAN[Trivy Image Scan Action]

    SCAN --> REPORTS[Security Reports]

    REPORTS --> GATE{Security Quality Gate}

    GATE -->|Passed| PASS[Integration Check Passed]
    GATE -->|Failed| FAIL[Integration Check Failed]

    style FIXTURE fill:#6d28d9,color:#fff
    style BUILD fill:#1d4ed8,color:#fff
    style ID fill:#6d28d9,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style REPORTS fill:#6d28d9,color:#fff
    style GATE fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

### 19.4. Validation Scenarios

| Scenario | Expected Result |
|----------|-----------------|
| Valid local image without blocking findings | PASS |
| Local image unavailable | FAIL |
| Invalid image identifier | FAIL |
| CRITICAL vulnerability detected | FAIL |
| Vulnerability database retrieval failure | FAIL if no usable database is available |
| Invalid report conversion | FAIL |
| Missing report artifacts | FAIL |

Negative validation scenarios must be tested
separately before considering the action
fully verified.

## 20. Container Security within the DevSecOps Architecture

Container vulnerability scanning represents
a distinct security control applied to the
built software artifact.

```mermaid
flowchart TD
    SOURCE[Application Repository]

    SOURCE --> GITLEAKS[Gitleaks]
    SOURCE --> SCA[Trivy SCA]
    SOURCE --> MISCONFIG[Trivy Misconfig]
    SOURCE --> SAST[Semgrep]
    SOURCE --> PYTHON[Python CI]

    GITLEAKS --> GATE
    SCA --> GATE
    MISCONFIG --> GATE
    SAST --> GATE
    PYTHON --> GATE

    GATE{Source Validation Passed?}

    GATE -->|No| BLOCK[Pipeline Blocked]
    GATE -->|Yes| BUILD[Docker Build Action]

    BUILD --> IMAGE[Local Container Image]

    IMAGE --> SCAN[Trivy Image Scan Action]

    SCAN --> IMAGEGATE{Image Security Passed?}

    IMAGEGATE -->|No| BLOCK
    IMAGEGATE -->|Yes| VALIDATION[Further Container Validation]

    style GATE fill:#92400e,color:#fff
    style IMAGEGATE fill:#92400e,color:#fff
    style BUILD fill:#1d4ed8,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style IMAGE fill:#6d28d9,color:#fff
    style BLOCK fill:#991b1b,color:#fff
    style VALIDATION fill:#166534,color:#fff
```

The diagram represents the planned delivery
architecture.

The orchestration between source validation
and container validation is implemented
outside this composite action.

## 21. Limitations

- Only locally available Docker images are supported.
- Vulnerability detection depends on supported
  package ecosystems and available metadata.
- Vulnerability intelligence databases may change
  independently of the scanner version.
- Unknown or undisclosed vulnerabilities may
  remain undetected.
- Vulnerability severity does not establish
  application-specific exploitability.
- No container runtime security testing.
- No container secret scanning.
- No image configuration security scanning.
- No dedicated end-of-life operating system gate.
- No automated vulnerability exception governance.
- Repository-local Trivy configuration may affect
  scan results.
- Artifact upload may be skipped following
  technical scanner or conversion failures.
- Fixed artifact names assume one invocation
  per workflow execution.
- No registry publication or image signing.
- Multi-platform validation is not yet implemented.
- Not all external GitHub Actions are pinned
  to full commit SHAs.
- The current test fixture does not provide
  meaningful vulnerability detection coverage.

A successful vulnerability scan does not
guarantee container image security.

The action must be combined with complementary
software supply chain and runtime security controls.

## 22. Design Principles

| Principle | Description |
|-----------|-------------|
| Single Responsibility | Container vulnerability scanning |
| Separation of Concerns | Independent build, scan and publication operations |
| DRY | Centralized container security implementation |
| Reusability | Cross-repository composite action |
| Build Once | Validate the existing built artifact |
| Artifact Identity | Scan using the local image identifier |
| Fail Closed | Blocking findings and execution failures stop validation |
| Defense in Depth | Complement source-level security controls |
| Efficiency | Single scan with multiple report formats |
| Traceability | Structured security reports |
| Maintainability | Short and specialized action |
| Documentation as Code | Version-controlled documentation |

## 23. References

- [Trivy Documentation](https://trivy.dev/docs/latest/)
- [Trivy Container Image Scanning](https://trivy.dev/docs/latest/guide/target/container_image/)
- [Trivy Image CLI Reference](https://trivy.dev/docs/latest/guide/references/configuration/cli/trivy_image/)
- [Trivy Convert CLI Reference](https://trivy.dev/docs/latest/guide/references/configuration/cli/trivy_convert/)
- [Trivy Reporting](https://trivy.dev/docs/latest/guide/configuration/reporting/)
- [Trivy Setup Action](https://github.com/aquasecurity/setup-trivy)
- [GitHub Composite Actions](https://docs.github.com/en/actions/tutorials/create-actions/create-a-composite-action)
- [OCI Image Specification](https://github.com/opencontainers/image-spec)

---

Maintained by **TOMA Software**.
