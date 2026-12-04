# Trivy – Software Composition Analysis

## 1. Overview

The Trivy SCA workflow provides centralized Software
Composition Analysis for application repositories.

Its primary responsibility is to identify known security
vulnerabilities in application dependencies and enforce
a vulnerability-based Security Quality Gate.

The workflow is designed as a reusable CI/CD component
maintained centrally by TOMA Software.

## 2. Workflow Location

`.github/workflows/trivy-sca.yml`

## 3. Workflow Trigger

```yaml
on:
  workflow_call:
```

The workflow does not define independent execution triggers.

The caller workflow determines when the dependency scanning
process is executed.

This allows multiple repositories to consume the same
centralized security scanning implementation.

## 4. Architecture

The reusable Trivy SCA workflow separates dependency scanning,
report generation, artifact management and security policy
enforcement.

```mermaid
flowchart TD
    CALLER[Caller Workflow]

    subgraph WORKFLOW["Reusable Trivy SCA Workflow"]
        CHECKOUT[Checkout Repository]
        INSTALL[Install Trivy]
        SCAN[Dependency Vulnerability Scan]
        JSON[JSON Report]
        SARIF[Generate SARIF Report]
        UPLOAD[Upload Security Reports]
        GATE{Critical Vulnerabilities?}

        CHECKOUT --> INSTALL
        INSTALL --> SCAN
        SCAN --> JSON
        JSON --> SARIF
        SARIF --> UPLOAD
        UPLOAD --> GATE
    end

    CALLER --> CHECKOUT

    GATE -->|No| PASS[Workflow Passed]
    GATE -->|Yes| FAIL[Workflow Failed]

    style SCAN fill:#1d4ed8,color:#fff
    style JSON fill:#6d28d9,color:#fff
    style SARIF fill:#6d28d9,color:#fff
    style GATE fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

Security reports are uploaded before the Security Quality Gate
is evaluated.

## 5. Workflow Components

| Component | Responsibility |
|-----------|----------------|
| GitHub Actions | Workflow orchestration |
| GitHub-hosted runner | Workflow execution environment |
| actions/checkout | Repository checkout |
| aquasecurity/setup-trivy | Trivy installation |
| Trivy filesystem scanner | Dependency vulnerability detection |
| Trivy convert | Report conversion and severity filtering |
| actions/upload-artifact | Security report storage |
| Security Quality Gate | Enforcement of vulnerability policy |

## 6. Repository Checkout and Trivy Installation

### 6.1. Repository Checkout

```yaml
- name: Checkout repository
  uses: actions/checkout@v7
  with:
    persist-credentials: false
```

The workflow checks out the repository associated with
the caller workflow.

Setting `persist-credentials: false` prevents checkout
credentials from being persisted for subsequent steps.

The vulnerability scanning process does not require
authenticated Git operations after repository checkout.

### 6.2. Trivy Installation

```yaml
- name: Install Trivy
  uses: aquasecurity/setup-trivy@e07451d2e059ed86c2870430ea286b3a9e0bf241
  with:
    version: v0.77.0
```

The workflow uses the official Trivy installation action.

The installation action is pinned to a specific Git commit
SHA, while the Trivy binary version is explicitly defined.

This approach provides:

- Controlled scanner upgrades.
- Reduced dependency on mutable action references.
- Improved execution reproducibility.
- Reduced software supply chain risk.

Scanner upgrades should be introduced deliberately
and validated before release.

## 7. Dependency Scanning

```bash
trivy fs \
  --no-progress
  --scanners vuln \
  --format json \
  --output trivy-sca.json \
  .
```

The workflow scans the checked-out repository for supported
dependency manifests and lock files.

Depending on the project and available dependency metadata,
Trivy can identify known vulnerabilities in application
dependencies.

Examples of supported dependency ecosystems include:

| Ecosystem | Example Dependency Files |
|-----------|--------------------------|
| Python | requirements.txt, poetry.lock |
| Java | pom.xml |
| JavaScript | package-lock.json |
| Go | go.mod |
| Ruby | Gemfile.lock |
| Rust | Cargo.lock |
| .NET | packages.lock.json |

Actual detection coverage depends on the package ecosystem,
dependency metadata and scanner capabilities.

### 7.1. Vulnerability Detection

Trivy identifies application packages and evaluates their
versions against available vulnerability intelligence.

```mermaid
flowchart TD
    REPO[Application Repository]

    REPO --> MANIFESTS[Dependency Manifests]
    REPO --> LOCKS[Dependency Lock Files]

    MANIFESTS --> ANALYZER[Package Analyzer]
    LOCKS --> ANALYZER

    ANALYZER --> PACKAGES[Detected Packages and Versions]

    PACKAGES --> MATCHER[Vulnerability Matching Engine]
    DB[(Vulnerability Database)] --> MATCHER

    MATCHER --> FINDINGS[Identified Vulnerabilities]

    style ANALYZER fill:#1d4ed8,color:#fff
    style MATCHER fill:#1d4ed8,color:#fff
    style PACKAGES fill:#6d28d9,color:#fff
    style DB fill:#6d28d9,color:#fff
    style FINDINGS fill:#6d28d9,color:#fff
```

## 8. Single Scan Architecture

The workflow performs only one vulnerability scan.

The generated JSON report acts as the source of truth
for additional report formats and Security Quality Gate
evaluation.

```mermaid
flowchart TD
    subgraph INPUT["Application Repository"]
        PY[Python Dependencies]
        JAVA[Java Dependencies]
        NODE[Node.js Dependencies]
        OTHER[Other Supported Ecosystems]
    end

    PY --> TRIVY
    JAVA --> TRIVY
    NODE --> TRIVY
    OTHER --> TRIVY

    DB[(Vulnerability Database)] --> TRIVY

    TRIVY[Trivy SCA Scan] --> JSON[JSON Report]

    JSON --> CONVERT[Trivy Convert]
    JSON --> ARTIFACTS[(GitHub Artifacts)]

    CONVERT --> SARIF[SARIF Report]
    CONVERT --> TABLE[Filtered Table Report]

    SARIF --> ARTIFACTS
    TABLE --> GATE{Security Quality Gate}

    GATE -->|PASS| SUCCESS[Success]
    GATE -->|FAIL| FAILURE[Failure]

    style TRIVY fill:#1d4ed8,color:#fff
    style CONVERT fill:#1d4ed8,color:#fff
    style JSON fill:#6d28d9,color:#fff
    style SARIF fill:#6d28d9,color:#fff
    style TABLE fill:#6d28d9,color:#fff
    style GATE fill:#92400e,color:#fff
    style SUCCESS fill:#166534,color:#fff
    style FAILURE fill:#991b1b,color:#fff
```

### 8.1. Benefits

- Reduced redundant scanning operations.
- Consistent findings across report formats.
- Reduced workflow execution time.
- Simplified troubleshooting.
- Improved maintainability.
- Separation of vulnerability detection from policy enforcement.

## 9. Report Generation

### 9.1. JSON Report

The original vulnerability scan is stored in:

`trivy-sca.json`

The JSON format provides structured vulnerability information
suitable for automated processing and further analysis.

Depending on the detected vulnerability, the report may
contain:

- Vulnerability identifier.
- Package name.
- Installed package version.
- Fixed package version.
- Vulnerability severity.
- Vulnerability description.
- References.

### 9.2. SARIF Report

```bash
trivy convert \
  --format sarif \
  --output trivy-sca.sarif \
  trivy-sca.json
```

SARIF stands for Static Analysis Results Interchange Format.

It provides a standardized representation of security
analysis results.

The SARIF report can be consumed by compatible security
analysis and reporting platforms.

The current implementation stores the SARIF report as a
workflow artifact without uploading it to GitHub Code Scanning.

### 9.3. Table Report

The table format provides human-readable vulnerability
information directly in the GitHub Actions execution logs.

The table report used by the Security Quality Gate contains
only findings matching the configured blocking severity.

## 10. Artifact Management

| Property | Value |
|----------|-------|
| Artifact name | `trivy-sca-reports` |
| JSON report | `trivy-sca.json` |
| SARIF report | `trivy-sca.sarif` |
| Retention period | 14 days |

Reports are uploaded before the Security Quality Gate
is evaluated.

```mermaid
sequenceDiagram
    participant CI as Caller Workflow
    participant TRIVY as Trivy Scanner
    participant REPORT as Report Converter
    participant STORE as GitHub Artifacts
    participant GATE as Security Quality Gate

    CI->>TRIVY: Scan application dependencies
    TRIVY-->>CI: JSON vulnerability report

    CI->>REPORT: Convert JSON to SARIF
    REPORT-->>CI: SARIF report

    CI->>STORE: Upload JSON and SARIF reports
    STORE-->>CI: Reports stored

    CI->>GATE: Evaluate critical vulnerabilities

    alt No critical vulnerabilities
        GATE-->>CI: Exit code 0
    else Critical vulnerabilities detected
        GATE-->>CI: Exit code 1
    end
```

This ensures that successfully generated and uploaded reports
remain available when vulnerabilities cause the quality gate
to fail.

## 11. Security Quality Gate

```bash
trivy convert \
  --format table \
  --severity CRITICAL \
  --exit-code 1 \
  trivy-sca.json
```

The workflow applies the following vulnerability policy:

| Severity | Blocking |
|----------|----------|
| CRITICAL | Yes |
| HIGH | No |
| MEDIUM | No |
| LOW | No |
| UNKNOWN | No |

Non-blocking findings remain available in the original
security reports.

The workflow does not explicitly exclude vulnerabilities
without available fixes.

### 11.1. Decision Flow

```mermaid
flowchart TD
    REPORT[JSON Vulnerability Report]

    REPORT --> FILTER[Filter CRITICAL Vulnerabilities]

    FILTER --> DECISION{Critical Findings Detected?}

    DECISION -->|No| PASS[Exit Code 0]
    DECISION -->|Yes| FAIL[Exit Code 1]

    PASS --> SUCCESS[Workflow Passed]
    FAIL --> FAILURE[Workflow Failed]

    style REPORT fill:#6d28d9,color:#fff
    style FILTER fill:#1d4ed8,color:#fff
    style DECISION fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style SUCCESS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
    style FAILURE fill:#991b1b,color:#fff
```

### 11.2. Failure Propagation

The workflow does not use `continue-on-error`.

| Execution Result | Workflow Status |
|------------------|-----------------|
| No blocking vulnerabilities | SUCCESS |
| Critical vulnerabilities detected | FAILURE |
| Scanner execution error | FAILURE |
| Report conversion error | FAILURE |
| Artifact upload error | FAILURE |

To prevent merging insecure changes, the corresponding
status check must additionally be configured as required
in the consuming repository.

## 12. Permissions and Execution Security

### 12.1. GitHub Token Permissions

```yaml
permissions:
  contents: read
```

The workflow does not require:

- Repository write permissions.
- Package publication permissions.
- Security event write permissions.
- OIDC token permissions.
- Additional repository secrets.

Checkout credentials are not persisted for subsequent steps.

### 12.2. Execution Timeout

```yaml
timeout-minutes: 10
```

The workflow defines a maximum job execution time
of 10 minutes.

This limits the resources consumed by unexpectedly long
or stalled scanning operations.

### 12.3. Security Controls

| Security Control | Implementation |
|------------------|----------------|
| Least Privilege | Read-only repository permissions |
| Credential Protection | persist-credentials: false |
| Action Integrity | Commit-pinned Trivy installation action |
| Scanner Versioning | Explicit Trivy version |
| Execution Timeout | 10 minutes |
| Failure Propagation | No continue-on-error |
| Artifact Retention | 14 days |

## 13. Workflow Usage

### 13.1. Local Repository Usage

```yaml
jobs:
  sca:
    uses: ./.github/workflows/trivy-sca.yml
```

The caller and reusable workflow are resolved from
the same commit.

### 13.2. Cross-Repository Usage

```yaml
name: Dependency Security

on:
  pull_request:
    branches: [main]

  push:
    branches: [main]

permissions:
  contents: read

jobs:
  sca:
    uses: toma-soft/github-actions/.github/workflows/trivy-sca.yml@v1.0.0
```

The release tag is illustrative.

Production consumers should use a verified release reference,
preferably a full commit SHA.

### 13.3. Centralized Workflow Consumption

```mermaid
flowchart TD
    CENTRAL["toma-soft/github-actions"]

    CENTRAL --> SCA[Reusable Trivy SCA Workflow]

    SCA --> AGENT[AI DevSecOps Agent]
    SCA --> SERVICE[Future AI Service]
    SCA --> PLATFORM[LLM Inference Platform]

    style CENTRAL fill:#6d28d9,color:#fff
    style SCA fill:#1d4ed8,color:#fff
```

This architecture allows multiple repositories to consume
the same centrally maintained vulnerability scanning logic.

## 14. Limitations

- Detection depends on supported dependency metadata.
- Unpinned dependencies may not be fully resolved.
- Transitive dependencies may require lock files or scanning
  of the installed application environment.
- Vulnerability detection depends on available vulnerability
  intelligence.
- Previously unknown vulnerabilities may not be detected.
- Caller-controlled configuration and ignore files may affect
  scan results.
- Container operating system packages require a separate
  container image scan.
- Scanner version pinning does not freeze vulnerability
  database contents.
- Not all external GitHub Actions are currently pinned
  to full commit SHAs.
- A successful scan does not prove that the application
  is free from vulnerabilities.

SCA must be combined with additional security controls,
including SAST, Secret Detection, Container Security
and Runtime Security.

## 15. Design Principles

| Principle | Description |
|-----------|-------------|
| Single Responsibility | Dependency vulnerability scanning only |
| Shift Left Security | Detect vulnerable dependencies before deployment |
| DRY | Centralized SCA implementation |
| Reusability | Cross-repository workflow consumption |
| Least Privilege | Read-only repository access |
| Fail Closed | Blocking findings and execution errors fail the workflow |
| Maintainability | Short and specialized workflow |
| Efficiency | One scan with multiple report formats |
| Separation of Concerns | Independent scanning and policy enforcement |
| Reproducibility | Explicit scanner version |

## 16. References

- [Trivy Documentation](https://trivy.dev/)
- [Trivy Vulnerability Scanning](https://trivy.dev/docs/latest/guide/scanner/vulnerability/)
- [Trivy Filesystem Scanning](https://trivy.dev/docs/latest/guide/target/filesystem/)
- [Trivy Reporting](https://trivy.dev/docs/latest/guide/configuration/reporting/)
- [Trivy Installation Action](https://github.com/aquasecurity/setup-trivy)
- [GitHub Reusable Workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)

---

Maintained by **TOMA Software**.
