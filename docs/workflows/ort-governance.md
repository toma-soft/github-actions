# OSS Review Toolkit – Dependency & License Governance

## 1. Overview

The OSS Review Toolkit (ORT) workflow provides centralized
dependency analysis and software license transparency
for application repositories.

Its primary responsibility is to identify application
dependencies, collect available package metadata and
generate human-readable dependency reports.

The workflow complements Software Composition Analysis
performed by Trivy.

It is maintained as a reusable CI/CD component by
TOMA Software.

## 2. Workflow Location

`.github/workflows/ort-governance.yml`

## 3. Workflow Trigger

```yaml
on:
  workflow_call:
```

The workflow does not define independent execution triggers.

Execution triggers are defined by the caller workflow.

Multiple repositories can therefore consume the same
centralized dependency governance implementation.

## 4. OSS Review Toolkit Architecture

ORT consists of several specialized tools that can be
combined to implement software compliance processes.

| Component | Responsibility |
|-----------|----------------|
| Analyzer | Dependency discovery and package metadata collection |
| Downloader | Retrieval of dependency source code |
| Scanner | Source code and license analysis |
| Advisor | Vulnerability intelligence |
| Evaluator | License and compliance policy evaluation |
| Reporter | Human-readable and machine-readable reporting |

### 4.1. Conceptual ORT Architecture

```mermaid
flowchart TD
    SOURCE[Application Repository]

    SOURCE --> ANALYZER[Analyzer]

    ANALYZER --> DOWNLOADER[Downloader]
    DOWNLOADER --> SCANNER[Scanner]

    ANALYZER --> ADVISOR[Advisor]

    ANALYZER --> EVALUATOR[Evaluator]
    SCANNER --> EVALUATOR
    ADVISOR --> EVALUATOR

    EVALUATOR --> REPORTER[Reporter]

    REPORTER --> REPORTS[Compliance Reports]

    style ANALYZER fill:#1d4ed8,color:#fff
    style DOWNLOADER fill:#1d4ed8,color:#fff
    style SCANNER fill:#1d4ed8,color:#fff
    style ADVISOR fill:#1d4ed8,color:#fff
    style EVALUATOR fill:#92400e,color:#fff
    style REPORTER fill:#1d4ed8,color:#fff
    style REPORTS fill:#6d28d9,color:#fff
```

The diagram represents a conceptual compliance pipeline.

ORT supports different combinations of its tools
depending on the required analysis scope.

### 4.2. Current Implementation Scope

The current workflow implements only the following
ORT components:

- Analyzer
- Reporter

The Downloader, Scanner, Advisor and Evaluator
are outside the scope of the initial implementation.

The workflow provides dependency visibility and
declared license information.

It does not perform complete license compliance
verification or source-level license scanning.

## 5. Reusable Workflow Architecture

```mermaid
flowchart TD
    CALLER[Caller Workflow]

    subgraph WORKFLOW["Reusable ORT Governance Workflow"]
        CHECKOUT[Checkout Repository]
        PREPARE[Prepare Analysis Environment]
        ANALYZE[ORT Dependency Analysis]
        RESULT[Analyzer Result]
        REPORT[Generate WebApp Report]
        UPLOAD[Upload Reports]

        CHECKOUT --> PREPARE
        PREPARE --> ANALYZE
        ANALYZE --> RESULT
        RESULT --> REPORT
        REPORT --> UPLOAD
    end

    CALLER --> CHECKOUT

    UPLOAD --> ARTIFACTS[(GitHub Artifacts)]

    style ANALYZE fill:#1d4ed8,color:#fff
    style RESULT fill:#6d28d9,color:#fff
    style REPORT fill:#1d4ed8,color:#fff
    style ARTIFACTS fill:#6d28d9,color:#fff
```

The workflow separates dependency analysis,
report generation and artifact management.

## 6. Workflow Components

| Component | Responsibility |
|-----------|----------------|
| GitHub Actions | Workflow orchestration |
| GitHub-hosted runner | Workflow execution environment |
| actions/checkout | Repository checkout |
| Docker | Containerized ORT execution |
| ORT Analyzer | Dependency discovery and metadata analysis |
| ORT Reporter | Interactive HTML report generation |
| actions/upload-artifact | Report storage |

## 7. Repository Checkout

```yaml
- name: Checkout repository
  uses: actions/checkout@v7
  with:
    persist-credentials: false
```

The workflow checks out the repository associated
with the caller workflow.

Setting `persist-credentials: false` prevents
checkout credentials from being persisted for
subsequent workflow steps.

The workflow does not require authenticated Git
operations after checkout for the supported
public dependency analysis scenarios.

## 8. ORT Container Image

The workflow uses the official ORT container image.

```yaml
env:
  ORT_IMAGE: ghcr.io/oss-review-toolkit/ort:88.0.0
```

The image provides ORT and its associated runtime
dependencies and package management tools.

Using a prebuilt container image eliminates the
need to install Java, Python and additional
analysis tools separately within the workflow.

### 8.1. Benefits

- Simplified workflow implementation.
- Reduced manual installation steps.
- Consistent ORT execution environment.
- Controlled tool version upgrades.
- Improved workflow maintainability.

### 8.2. Image Versioning

The ORT image uses an explicitly defined version tag.

The image is not currently pinned to a SHA256 digest.

Digest pinning should be introduced after the
selected image has been verified.

## 9. Analysis Environment

The workflow creates a dedicated report directory
outside the checked-out application repository.

```bash
mkdir -p "${RUNNER_TEMP}/ort-results"
sudo chown 1000:1000 "${RUNNER_TEMP}/ort-results"
```

The directory is prepared for the expected
ORT container user.

The UID and GID must remain compatible with
the selected ORT image.

The application source code and generated
analysis results are stored separately.

```mermaid
flowchart TD
    subgraph RUNNER["GitHub-hosted Runner"]
        REPO[Checked-out Repository]
        TEMP[Runner Temporary Directory]

        subgraph CONTAINER["ORT Container"]
            PROJECT["/project"]
            RESULTS["/results"]
            ENGINE[ORT Analyzer]
        end

        REPO -->|Read-only mount| PROJECT
        PROJECT --> ENGINE

        ENGINE --> RESULTS
        RESULTS -->|Writable mount| TEMP
    end

    TEMP --> ARTIFACTS[(GitHub Artifacts)]

    style ENGINE fill:#1d4ed8,color:#fff
    style RESULTS fill:#6d28d9,color:#fff
    style TEMP fill:#6d28d9,color:#fff
    style ARTIFACTS fill:#6d28d9,color:#fff
```

## 10. Dependency Analysis

The ORT Analyzer is responsible for discovering
supported software projects and their dependencies.

```bash
ort analyze \
  -i /project \
  -o /results/analyzer
```

Depending on the available package manager
information, ORT can identify direct and
transitive dependencies.

### 10.1. Supported Ecosystems

| Ecosystem | Example Dependency Metadata |
|-----------|-----------------------------|
| Python | requirements.txt, pyproject.toml |
| Java | pom.xml, Gradle build files |
| JavaScript | package.json, package-lock.json |
| G[118;1:3uo | go.mod |
| Rust | Cargo.toml, Cargo.lock |
| Ruby | Gemfile, Gemfile.lock |

Actual support depends on the ORT version,
package manager and available project metadata.

### 10.2. Dependency Analysis Architecture

```mermaid
flowchart TD
    SOURCE[Application Repository]

    SOURCE --> MANIFESTS[Dependency Manifests]
    SOURCE --> LOCKS[Dependency Lock Files]

    MANIFESTS --> MANAGER[Package Manager Analysis]
    LOCKS --> MANAGER

    REGISTRY[(Package Registries)] --> MANAGER

    MANAGER --> GRAPH[Dependency Graph]
    MANAGER --> METADATA[Package Metadata]

    GRAPH --> RESULT[ORT Analyzer Result]
    METADATA --> RESULT

    style MANAGER fill:#1d4ed8,color:#fff
    style GRAPH fill:#6d28d9,color:#fff
    style METADATA fill:#6d28d9,color:#fff
    style RESULT fill:#6d28d9,color:#fff
```

### 10.3. Direct and Transitive Dependencies

Applications often declare only a small number
of direct dependencies.

Each direct dependency may introduce additional
transitive dependencies.

The resulting dependency graph represents a
larger software supply chain.

```mermaid
flowchart TD
    APP[Application]

    APP --> A[Direct Dependency A]
    APP --> B[Direct Dependency B]

    A --> C[Transitive Dependency C]
    A --> D[Transitive Dependency D]

    B --> D
    B --> E[Transitive Dependency E]

    style APP fill:#1d4ed8,color:#fff
    style A fill:#1d4ed8,color:#fff
    style B fill:#1d4ed8,color:#fff
    style C fill:#6d28d9,color:#fff
    style D fill:#6d28d9,color:#fff
    style E fill:#6d28d9,color:#fff
```

Dependency governance must consider both direct
and transitive dependencies.

## 11. Analyzer Result

The ORT Analyzer generates a structured
analysis result.

```text
/results/analyzer/analyzer-result.yml
```

Depending on the analyzed project and available
metadata, the result may contain:

- Project identifiers.
- Package identifiers.
- Dependency relationships.
- Package versions.
- Declared licenses.
- Source code repository information.
- Package provenance information.
- Analysis issues.

The analyzer result is used as input for the
ORT Reporter.

Declared license metadata must not be interpreted
as independently verified license information.

## 12. Report Generation

The ORT Reporter generates an interactive
HTML report from the analyzer result.

```bash
ort report \
  -i /results/analyzer/analyzer-result.yml \
  -o /results/reporter \
  -f WebApp
```

The WebApp report provides a browser-based
representation of available ORT analysis data.

### 12.1. Reporting Architecture

```mermaid
flowchart TD
    ANALYZER[ORT Analyzer]

    ANALYZER --> YAML[analyzer-result.yml]

    YAML --> REPORTER[ORT Reporter]

    REPORTER --> WEBAPP[Interactive WebApp Report]

    WEBAPP --> ARTIFACTS[(GitHub Artifacts)]
    YAML --> ARTIFACTS

    ARTIFACTS --> REVIEW[Dependency and License Review]

    style ANALYZER fill:#1d4ed8,color:#fff
    style REPORTER fill:#1d4ed8,color:#fff
    style YAML fill:#6d28d9,color:#fff
    style WEBAPP fill:#6d28d9,color:#fff
    style ARTIFACTS fill:#6d28d9,color:#fff
```

The report can be downloaded from the GitHub
Actions workflow execution and opened in a
compatible web browser.

## 13. Artifact Management

| Property | Value |
|----------|-------|
| Artifact name | ort-governance-reports |
| Analyzer output | analyzer/analyzer-result.yml |
| Reporter output | reporter/ |
| Retention period | 14 days |

The expected report directory structure is:

```text
ort-results/
├── analyzer/
│   └── analyzer-result.yml
└── reporter/
    └── scan-report-web-app.html
```

Additional files may be generated depending on
the selected ORT version and execution results.

The upload step uses:

```yaml
if: always()
```

This allows available analysis results to be
uploaded when a preceding step fails.

Missing report artifacts cause an upload error.

## 14. Container Security Hardening

ORT executes inside a dedicated Docker container
with restricted runtime privileges.

### 14.1. Linux Capabilities

```bash
--cap-drop ALL
```

Removes default Linux capabilities from
the container.

### 14.2. Privilege Escalation Prevention

```bash
--security-opt no-new-privileges
```

Prevents container processes from acquiring
additional privileges through executable files.

### 14.3. Read-Only Application Source Code

```bash
-v "${GITHUB_WORKSPACE}:/project:ro"
```

Protects the checked-out application source
code against modifications from the container.

Some package managers may require writable
project directories during dependency analysis.

Such ecosystems may require a separate writable
working copy or an adjusted analysis strategy.

### 14.4. Dedicated Report Directory

```bash
-v "${RUNNER_TEMP}/ort-results:/results"
```

Provides a writable directory for generated
analysis results and reports.

The application source code remains separate
from generated workflow artifacts.

### 14.5. Network Access

Network access remains enabled because the
ORT Analyzer may require access to external
package repositories and dependency metadata.

Network access is not restricted to an
explicit destination allowlist.

### 14.6. Security Hardening Summary

| Security Control | Implementation |
|------------------|----------------|
| Capability Restriction | --cap-drop ALL |
| Privilege Escalation | no-new-privileges |
| Source Code Protection | Read-only mount |
| Report Isolation | Dedicated temporary directory |
| Credential Protection | persist-credentials: false |
| Container Cleanup | Automatic removal |
| Image Versioning | Explicit version tag |

The workflow does not mount the Docker socket
inside the ORT container.

## 15. License Governance

Open-source software dependencies introduce
license obligations that must be understood
before software distribution.

The current workflow provides visibility into
available dependency and license metadata.

Example license categories include:

| Category | Example Licenses |
|----------|------------------|
| Permissive | MIT, BSD-3-Clause, Apache-2.0 |
| Weak Copyleft | LGPL-3.0, MPL-2.0 |
| Strong Copyleft | GPL-3.0 |
| Network Copyleft | AGPL-3.0 |
| Unknown | Missing or unresolved license metadata |

These examples are illustrative.

License obligations depend on the exact license
terms, dependency usage, modification and
distribution model.

The current workflow does not classify licenses
as automatically approved or prohibited.

## 16. Security Quality Gate

### 16.1. Current Implementation

The current workflow does not implement a
license-based Security Quality Gate.

It provides dependency analysis and reporting
without an automated license approval policy.

The workflow does not use `continue-on-error`.

Non-zero exit codes from ORT commands therefore
cause workflow failure.

| Execution Result | Workflow Status |
|------------------|-----------------|
| Commands and artifact upload succeed | SUCCESS |
| Analyzer command returns non-zero | FAILURE |
| Reporter command returns non-zero | FAILURE |
| Artifact upload fails | FAILURE |
| Execution timeout | FAILURE |
| Potentially incompatible license | Not automatically blocked |
| Analysis issues recorded in results | Not independently evaluated |

A successful workflow does not necessarily mean
that the analysis is complete or that all
dependencies are license compliant.

### 16.2. Future License Policy Enforcement

A future implementation may introduce the
ORT Evaluator with centrally maintained
license compliance rules.

```mermaid
flowchart TD
    RESULT[ORT Analysis Result]

    POLICY[(License Compliance Policy)] --> EVALUATOR
    RESULT --> EVALUATOR[ORT Evaluator]

    EVALUATOR --> DECISION{Blocking Policy Violations?}

    DECISION -->|No| PASS[Policy Passed]
    DECISION -->|Yes| FAIL[Policy Failed]

    style RESULT fill:#6d28d9,color:#fff
    style POLICY fill:#6d28d9,color:#fff
    style EVALUATOR fill:#1d4ed8,color:#fff
    style DECISION fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

The architecture illustrated above is a
future extension and is not part of the
current implementation.

## 17. Workflow Execution Lifecycle

```mermaid
sequenceDiagram
    participant CI as Caller Workflow
    participant ORT as ORT Analyzer
    participant REG as Package Registry
    participant REP as ORT Reporter
    participant STORE as GitHub Artifacts

    CI->>ORT: Analyze application dependencies
    ORT->>REG: Retrieve dependency metadata
    REG-->>ORT: Package information

    ORT-->>CI: analyzer-result.yml

    CI->>REP: Generate WebApp report
    REP-->>CI: Interactive HTML report

    CI->>STORE: Upload available results
    STORE-->>CI: Artifacts stored
```

The diagram illustrates the normal execution
path of the reusable workflow.

## 18. Permissions and Execution Security

### 18.1. GitHub Token Permissions

```yaml
permissions:
  contents: read
```

The workflow does not require:

- Repository write permissions.
- Package publication permissions.
- Security event write permissions.
- OIDC token permissions.
- Kubernetes credentials.
- Additional repository secrets.

### 18.2. Execution Timeout

```yaml
timeout-minutes: 30
```

Dependency resolution may require more time
than conventional static analysis.

The workflow defines a maximum job execution
time of 30 minutes.

### 18.3. Untrusted Dependency Analysis

Package manager operations may process
untrusted project configuration and may
execute build-related logic.

The workflow must therefore run within
an isolated execution environment.

Privileged credentials must not be exposed
to untrusted analysis processes.

Container isolation reduces risk but does not
guarantee complete protection against malicious
build or dependency behavior.

## 19. Workflow Usage

### 19.1. Local Repository Usage

```yaml
jobs:
  governance:
    uses: ./.github/workflows/ort-governance.yml
```

The caller and reusable workflow are resolved
from the same commit.

### 19.2. Cross-Repository Usage

```yaml
name: Dependency Governance

on:
  pull_request:
    branches: [main]

  push:
    branches: [main]

permissions:
  contents: read

jobs:
  governance:
    uses: toma-soft/github-actions/.github/workflows/ort-governance.yml@v1.0.0
```

The release tag is illustrative.

Production consumers should use a verified
release reference, preferably a full commit SHA.

### 19.3. Centralized Workflow Consumption

```mermaid
flowchart TD
    CENTRAL["toma-soft/github-actions"]

    CENTRAL --> ORT[Reusable ORT Governance Workflow]

    ORT --> AGENT[AI DevSecOps Agent]
    ORT --> SERVICE[Future AI Service]
    ORT --> PLATFORM[LLM Inference Platform]

    style CENTRAL fill:#6d28d9,color:#fff
    style ORT fill:#1d4ed8,color:#fff
```

## 20. ORT within the DevSecOps Architecture

ORT complements the existing security workflows
by providing additional dependency and license
visibility.

```mermaid
flowchart TD
    SOURCE[Application Repository]

    SOURCE --> SECRETS[Gitleaks]
    SOURCE --> SAST[Semgrep]
    SOURCE --> SCA[Trivy SCA]
    SOURCE --> MISCONFIG[Trivy Misconfiguration]
    SOURCE --> ORT[ORT Dependency Governance]

    SECRETS --> GATE{Blocking Security Checks Passed?}
    SAST --> GATE
    SCA --> GATE
    MISCONFIG --> GATE

    ORT --> REPORTS[Dependency and License Reports]

    REPORTS --> REVIEW[Manual Compliance Review]

    GATE -->|Yes| BUILD[Container Build]
    GATE -->|No| BLOCK[Pipeline Blocked]

    style SECRETS fill:#1d4ed8,color:#fff
    style SAST fill:#1d4ed8,color:#fff
    style SCA fill:#1d4ed8,color:#fff
    style MISCONFIG fill:#1d4ed8,color:#fff
    style ORT fill:#1d4ed8,color:#fff
    style REPORTS fill:#6d28d9,color:#fff
    style GATE fill:#92400e,color:#fff
    style REVIEW fill:#92400e,color:#fff
    style BUILD fill:#166534,color:#fff
    style BLOCK fill:#991b1b,color:#fff
```

The diagram illustrates the separation between
security policy enforcement and license review.

Container building and manual compliance review
are outside the scope of the current workflow.

ORT execution failures can still cause the
aggregate CI workflow to fail.

## 21. Limitations

- License information is based on available package metadata.
- Source-level license scanning is not implemented.
- License policy enforcement is not implemented.
- Analysis issues are not independently evaluated.
- Dynamic dependency versions may reduce reproducibility.
- Some package managers may require writable source directories.
- Dependency analysis may require external network access.
- Private package repositories are not currently supported.
- Repositories without supported manifests may produce
  no meaningful dependency analysis results.
- Container image digest pinning is not yet implemented.
- Not all external GitHub Actions are pinned to commit SHAs.
- Generated reports may expose internal dependency metadata.
- A successful workflow does not guarantee license compliance.

ORT reports should be treated as input for a broader
software compliance process.

## 22. Design Principles

| Principle | Description |
|-----------|-------------|
| Single Responsibility | Dependency analysis and reporting |
| DRY | Centralized governance implementation |
| Reusability | Cross-repository workflow consumption |
| Least Privilege | Read-only repository permissions |
| License Transparency | Visibility into declared license metadata |
| Separation of Concerns | Independent from vulnerability and source code scanning |
| Defense in Depth | Complementary software supply chain controls |
| Maintainability | Short and specialized workflow |
| Documentation as Code | Version-controlled technical documentation |
| Incremental Development | License policy enforcement introduced separately |

## 23. References

- [OSS Review Toolkit](https://oss-review-toolkit.org/)
- [ORT GitHub Repository](https://github.com/oss-review-toolkit/ort)
- [ORT Analyzer](https://oss-review-toolkit.org/ort/docs/tools/analyzer)
- [ORT Reporter](https://oss-review-toolkit.org/ort/docs/tools/reporter)
- [ORT Installation](https://oss-review-toolkit.org/ort/docs/getting-started/installation)
- [SPDX License List](https://spdx.org/licenses/)
- [GitHub Reusable Workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)

---

Maintained by **TOMA Software**.
