# Trivy – Misconfiguration Scanning

## 1. Overview

The Trivy Misconfiguration workflow provides centralized
security analysis of supported infrastructure and application
configuration files.

Its primary responsibility is to identify insecure
configuration patterns before application deployment.

The workflow complements dependency vulnerability scanning
and container image security scanning.

It is designed as a reusable CI/CD component maintained
centrally by TOMA Software.

## 2. Workflow Location

`.github/workflows/trivy-misconfig.yml`

## 3. Workflow Trigger

```yaml
on:
  workflow_call:
```

The workflow is implemented as a reusable component.

It does not define independent execution triggers.

Execution triggers are defined by the caller workflow.

This allows multiple repositories to consume the same
centralized configuration security implementation.

## 4. Architecture

The reusable Trivy Misconfiguration workflow implements
centralized static configuration security analysis.

```mermaid
flowchart TD
    CALLER[Caller Workflow]

    subgraph WORKFLOW["Reusable Trivy Misconfiguration Workflow"]
        CHECKOUT[Checkout Repository]
        INSTALL[Install Trivy]
        SCAN[Configuration Security Scan]
        JSON[JSON Report]
        SARIF[Generate SARIF Report]
        UPLOAD[Upload Security Reports]
        GATE{HIGH or CRITICAL Findings?}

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

The workflow analyzes supported configuration files without
deploying infrastructure or requiring access to runtime
environments.

## 5. Workflow Components

| Component | Responsibility |
|-----------|----------------|
| GitHub Actions | Workflow orchestration |
| GitHub-hosted runner | Workflow execution environment |
| actions/checkout | Repository checkout |
| aquasecurity/setup-trivy | Trivy installation |
| Trivy misconfiguration scanner | Configuration security analysis |
| Trivy security checks | Security policy evaluation |
| Trivy convert | Report conversion and severity filtering |
| actions/upload-artifact | Security report storage |
| Security Quality Gate | Configuration security policy enforcement |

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

The configuration scanning process does not require
authenticated Git operations after repository checkout.

### 6.2. Trivy Installation

```yaml
- name: Install Trivy
  uses: aquasecurity/setup-trivy@e07451d2e059ed86c2870430ea286b3a9e0bf241
  with:
    version: v0.77.0
```

The workflow uses an explicitly defined scanner version
and a commit-pinned installation action.

This approach provides:

- Controlled scanner upgrades.
- Improved execution reproducibility.
- Reduced dependency on mutable action references.
- Reduced software supply chain risk.

Scanner upgrades should be introduced deliberately
and validated before release.

## 7. Configuration Scanning

```bash
trivy fs \
  --no-progress \
  --scanners misconfig \
  --format json \
  --output trivy-misconfig.json \
  .
```

The workflow analyzes supported configuration files
available in the checked-out repository.

Supported configuration types include:

| Configuration Type | Example Files |
|--------------------|---------------|
| Docker | Dockerfile |
| Kubernetes | Deployment, StatefulSet, Pod manifests |
| Helm | Chart.yaml, values.yaml, templates |
| Terraform | *.tf |
| CloudFormation | JSON and YAML templates |

The actual coverage depends on the configuration files,
scanner capabilities and available security checks.

### 7.1. Configuration Security Analysis

Trivy identifies supported configuration files and evaluates
their contents against applicable security policies.

```mermaid
flowchart TD
    REPO[Application Repository]

    REPO --> DOCKER[Dockerfiles]
    REPO --> K8S[Kubernetes Manifests]
    REPO --> HELM[Helm Charts]
    REPO --> IAC[Infrastructure as Code]

    DOCKER --> PARSER[Configuration Analyzer]
    K8S --> PARSER
    HELM --> PARSER
    IAC --> PARSER

    PARSER --> ENGINE[Security Policy Evaluation]

    CHECKS[(Security Checks Bundle)] --> ENGINE

    ENGINE --> FINDINGS[Detected Misconfigurations]

    style PARSER fill:#1d4ed8,color:#fff
    style ENGINE fill:#1d4ed8,color:#fff
    style CHECKS fill:#6d28d9,color:#fff
    style FINDINGS fill:#6d28d9,color:#fff
```

Security findings are generated when configuration
properties violate applicable security checks.

## 8. Example Security Findings

| Area | Example Misconfiguration |
|------|--------------------------|
| Docker | Container running as root |
| Docker | Missing HEALTHCHECK instruction |
| Kubernetes | Privileged container execution |
| Kubernetes | Unnecessary Linux capabilities |
| Kubernetes | Privilege escalation enabled |
| Kubernetes | Missing resource limits |
| Terraform | Insecure cloud resource configuration |
| Terraform | Insufficient access restrictions |

The scanner reports findings according to their assigned
severity and applicable security policies.

### 8.1. Example – Insecure Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY . .

CMD ["python", "main.py"]
```

Potential security findings include:

- Application running as root.
- Missing container health check.

### 8.2. Example – Hardened Dockerfile

```dockerfile
FROM python:3.12-slim

RUN groupadd --gid 10001 agent \
    && useradd --uid 10001 \
               --gid 10001 \
               --no-create-home \
               --shell /usr/sbin/nologin \
               agent

WORKDIR /app

COPY . .

USER 10001:10001

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=5s \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=3)"]

CMD ["python", "main.py"]
```

The hardened example introduces a dedicated non-root user
and a container health check.

The example assumes that the application exposes a valid
health endpoint on port 8080.

Additional security controls may still be required depending
on the application and its runtime environment.

## 9. Single Scan Architecture

The workflow performs a single configuration security scan
across supported infrastructure and application configuration
files.

The original JSON report acts as the source of truth
for report generation and security policy enforcement.

```mermaid
flowchart TD
    subgraph INPUT["Configuration Files"]
        DOCKER[Dockerfile]
        K8S[Kubernetes Manifests]
        HELM[Helm Charts]
        TF[Terraform]
        CF[CloudFormation]
    end

    DOCKER --> TRIVY
    K8S --> TRIVY
    HELM --> TRIVY
    TF --> TRIVY
    CF --> TRIVY

    CHECKS[(Security Checks Bundle)] --> TRIVY

    TRIVY[Trivy Misconfiguration Scan] --> JSON[JSON Report]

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

### 9.1. Benefits

- Single configuration scanning operation.
- Consistent security findings across report formats.
- Independent security policy enforcement.
- Reduced execution overhead.
- Simplified workflow maintenance.
- Separation of security detection from policy enforcement.

## 10. Report Generation

### 10.1. JSON Report

The original configuration scan result is stored in:

`trivy-misconfig.json`

The JSON format provides structured information about
detected security misconfigurations.

Depending on the detected misconfiguration, the report
may contain:

- Security check identifier.
- Configuration file location.
- Misconfiguration severity.
- Security check description.
- Detected configuration issue.
- Recommended remediation.
- References.

### 10.2. SARIF Report

```bash
trivy convert \
  --format sarif \
  --output trivy-misconfig.sarif \
  trivy-misconfig.json
```

SARIF stands for Static Analysis Results Interchange Format.

The report provides a standardized representation
of detected security findings.

The current implementation stores the report as a workflow
artifact without publishing it to GitHub Code Scanning.

### 10.3. Table Report

The table format provides human-readable configuration
security findings directly in GitHub Actions execution logs.

The table report used by the Security Quality Gate contains
only findings matching the configured blocking severities.

## 11. Artifact Management

| Property | Value |
|----------|-------|
| Artifact name | `trivy-misconfig-reports` |
| JSON report | `trivy-misconfig.json` |
| SARIF report | `trivy-misconfig.sarif` |
| Retention period | 14 days |

Reports are uploaded before Security Quality Gate evaluation.

```mermaid
sequenceDiagram
    participant CI as Caller Workflow
    participant TRIVY as Trivy Scanner
    participant REPORT as Report Converter
    participant STORE as GitHub Artifacts
    participant GATE as Security Quality Gate

    CI->>TRIVY: Scan configuration files
    TRIVY-->>CI: JSON misconfiguration report

    CI->>REPORT: Convert JSON to SARIF
    REPORT-->>CI: SARIF report

    CI->>STORE: Upload JSON and SARIF reports
    STORE-->>CI: Reports stored

    CI->>GATE: Evaluate HIGH and CRITICAL findings

    alt No blocking misconfigurations
        GATE-->>CI: Exit code 0
    else Blocking misconfigurations detected
        GATE-->>CI: Exit code 1
    end
```

Successfully generated and uploaded reports remain available
even when blocking misconfigurations cause the workflow
to fail.

## 12. Security Quality Gate

```bash
trivy convert \
  --format table \
  --severity HIGH,CRITICAL \
  --exit-code 1 \
  trivy-misconfig.json
```

The workflow applies the following configuration policy:

| Severity | Blocking |
|----------|----------|
| CRITICAL | Yes |
| HIGH | Yes |
| MEDIUM | No |
| LOW | No |
| UNKNOWN | No |

High and critical misconfigurations prevent successful
workflow completion.

Lower-severity findings remain available in the reports
for further analysis.

### 12.1. Decision Flow

```mermaid
flowchart TD
    REPORT[JSON Misconfiguration Report]

    REPORT --> FILTER[Filter HIGH and CRITICAL Findings]

    FILTER --> DECISION{Blocking Findings Detected?}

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

### 12.2. Failure Propagation

The workflow does not use `continue-on-error`.

| Execution Result | Workflow Status |
|------------------|-----------------|
| No blocking misconfigurations | SUCCESS |
| HIGH misconfigurations detected | FAILURE |
| CRITICAL misconfigurations detected | FAILURE |
| Scanner execution error | FAILURE |
| Report conversion error | FAILURE |
| Artifact upload error | FAILURE |

To prevent merging insecure configuration changes,
the corresponding status check must additionally be
configured as required in the consuming repository.

## 13. Permissions and Execution Security

### 13.1. GitHub Token Permissions

```yaml
permissions:
  contents: read
```

The workflow does not require:

- Repository write permissions.
- Package registry write permissions.
- Security event write permissions.
- OIDC token permissions.
- Kubernetes cluster credentials.
- Cloud provider credentials.
- Additional repository secrets.

The workflow performs static configuration analysis
without deploying infrastructure.

### 13.2. Execution Timeout

```yaml
timeout-minutes: 10
```

The workflow defines a maximum job execution time
of 10 minutes.

This limits the resources consumed by unexpectedly long
or stalled scanning operations.

### 13.3. Security Controls

| Security Control | Implementation |
|------------------|----------------|
| Least Privilege | Read-only repository permissions |
| Credential Protection | persist-credentials: false |
| Action Integrity | Commit-pinned Trivy installation action |
| Scanner Versioning | Explicit Trivy version |
| Execution Timeout | 10 minutes |
| Failure Propagation | No continue-on-error |
| Artifact Retention | 14 days |
| Runtime Independence | No infrastructure credentials |

## 14. Workflow Usage

### 14.1. Local Repository Usage

```yaml
jobs:
  misconfig:
    uses: ./.github/workflows/trivy-misconfig.yml
```

The caller and reusable workflow are resolved from
the same commit.

### 14.2. Cross-Repository Usage

```yaml
name: Configuration Security

on:
  pull_request:
    branches: [main]

  push:
    branches: [main]

permissions:
  contents: read

jobs:
  misconfig:
    uses: toma-soft/github-actions/.github/workflows/trivy-misconfig.yml@v1.0.0
```

The release tag is illustrative.

Production consumers should preferably pin the reusable
workflow to a verified full commit SHA.

### 14.3. Centralized Workflow Consumption

```mermaid
flowchart TD
    CENTRAL["toma-soft/github-actions"]

    CENTRAL --> MISCONFIG[Reusable Trivy Misconfiguration Workflow]

    MISCONFIG --> AGENT[AI DevSecOps Agent]
    MISCONFIG --> SERVICE[Future AI Service]
    MISCONFIG --> PLATFORM[LLM Inference Platform]

    style CENTRAL fill:#6d28d9,color:#fff
    style MISCONFIG fill:#1d4ed8,color:#fff
```

This architecture allows multiple repositories to consume
the same centrally maintained configuration security logic.

## 15. Limitations

- Static configuration analysis does not validate the actual
  runtime environment.
- Detection depends on supported configuration types.
- Environment-specific Helm values may require additional
  configuration or rendered manifest scanning.
- Custom infrastructure configurations may require
  additional security policies.
- Caller-controlled ignore files may suppress findings.
- Scanner version pinning does not freeze independently
  updated security check bundles.
- Not all external GitHub Actions are currently pinned
  to full commit SHAs.
- A successful scan does not guarantee secure deployment.
- Runtime security controls remain necessary.

Configuration security scanning must be combined with
additional security controls, including:

- Kubernetes admission control.
- Pod Security Standards.
- Runtime Security.
- Role-Based Access Control.
- Network Policies.
- Container Image Security.

### 15.1. Defense in Depth

The following diagram illustrates a broader security
architecture in which configuration scanning is one
of several independent security layers.

```mermaid
flowchart TD
    DEV[Developer]

    DEV --> CONFIG[Configuration Files]

    CONFIG --> TRIVY[Trivy Misconfiguration Scan]

    TRIVY --> GATE{Security Quality Gate}

    GATE -->|Failed| BLOCK[Pipeline Blocked]

    GATE -->|Passed| BUILD[Container Build and Security Scan]

    BUILD --> GITOPS[GitOps Deployment]

    GITOPS --> ADMISSION[Kubernetes Admission Control]

    ADMISSION --> POLICY{Deployment Policy}

    POLICY -->|Rejected| DENIED[Deployment Rejected]

    POLICY -->|Accepted| RUNTIME[Kubernetes Runtime]

    RUNTIME --> MONITOR[Runtime Security and Monitoring]

    style TRIVY fill:#1d4ed8,color:#fff
    style BUILD fill:#1d4ed8,color:#fff
    style ADMISSION fill:#1d4ed8,color:#fff
    style GATE fill:#92400e,color:#fff
    style POLICY fill:#92400e,color:#fff
    style BLOCK fill:#991b1b,color:#fff
    style DENIED fill:#991b1b,color:#fff
    style RUNTIME fill:#166534,color:#fff
    style MONITOR fill:#6d28d9,color:#fff
```

The deployment and runtime controls illustrated above
are outside the scope of this reusable workflow.

## 16. Design Principles

| Principle | Description |
|-----------|-------------|
| Single Responsibility | Configuration security scanning only |
| Shift Left Security | Detect insecure configurations before deployment |
| DRY | Centralized security scanning implementation |
| Reusability | Cross-repository workflow consumption |
| Least Privilege | Read-only repository access |
| Fail Closed | Blocking findings and execution errors fail the workflow |
| Efficiency | Single scan with multiple report formats |
| Separation of Concerns | Independent from dependency and image scanning |
| Defense in Depth | One layer of a broader security architecture |
| Reproducibility | Explicit scanner version |
| Maintainability | Short and specialized workflow |

## 17. References

- [Trivy Documentation](https://trivy.dev/)
- [Trivy Misconfiguration Scanning](https://trivy.dev/docs/latest/guide/scanner/misconfiguration/)
- [Trivy Filesystem Scanning](https://trivy.dev/docs/latest/guide/target/filesystem/)
- [Trivy Reporting](https://trivy.dev/docs/latest/guide/configuration/reporting/)
- [Trivy Installation Action](https://github.com/aquasecurity/setup-trivy)
- [GitHub Reusable Workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
- [Kubernetes Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)

---

Maintained by **TOMA Software**.
