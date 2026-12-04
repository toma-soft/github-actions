# Semgrep – Static Application Security Testing

## 1. Overview

The Semgrep workflow provides centralized Static Application
Security Testing (SAST) for application repositories.

Its primary responsibility is to identify potentially insecure
source code patterns, programming errors and security weaknesses
before application deployment.

The workflow uses Semgrep Community Edition and operates
without requiring a Semgrep Cloud account or API token.

It is maintained as a reusable CI/CD component by
TOMA Software.

## 2. Workflow Location

`.github/workflows/semgrep.yml`

## 3. Workflow Trigger

```yaml
on:
  workflow_call:
```

The workflow does not define independent execution triggers.

The caller workflow determines when the static application
security testing process is executed.

This allows multiple repositories to consume the same
centralized SAST implementation.

## 4. Architecture

```mermaid
flowchart TD
    CALLER[Caller Workflow]

    subgraph WORKFLOW["Reusable Semgrep Workflow"]
        CHECKOUT[Checkout Repository]
        CONTAINER[Start Semgrep Container]
        RULES[Retrieve Security Rules]
        SCAN[Static Source Code Analysis]
        REPORTS[Generate JSON and SARIF Reports]
        UPLOAD[Upload Security Reports]
        GATE{ERROR Findings?}

        CHECKOUT --> CONTAINER
        CONTAINER --> RULES
        RULES --> SCAN
        SCAN --> REPORTS
        REPORTS --> UPLOAD
        UPLOAD --> GATE
    end

    CALLER --> CHECKOUT

    GATE -->|No| PASS[Workflow Passed]
    GATE -->|Yes| FAIL[Workflow Failed]

    style SCAN fill:#1d4ed8,color:#fff
    style REPORTS fill:#6d28d9,color:#fff
    style GATE fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

The workflow separates static source code analysis,
report generation, artifact management and security
policy enforcement.

Security reports are uploaded before the Security
Quality Gate is evaluated.

## 5. Workflow Components

| Component | Responsibility |
|-----------|----------------|
| GitHub Actions | Workflow orchestration |
| GitHub-hosted runner | Workflow execution environment |
| actions/checkout | Repository checkout |
| Docker | Containerized scanner execution |
| Semgrep Community Edition | Static source code analysis |
| Semgrep Registry | Security rule distribution |
| jq | JSON report processing |
| actions/upload-artifact | Security report storage |
| Security Quality Gate | Security policy enforcement |

## 6. Repository Checkout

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

The static analysis process does not require authenticated
Git operations after repository checkout.

## 7. Semgrep Container Image

The workflow uses the official Semgrep container image.

```text
semgrep/semgrep:1.188.0
```

The image is additionally pinned using its SHA256 digest.

```text
sha256:fd7955367751400a1c38cda93a251b855bdf76fd11f6e14c3463b3b76f5ba2cc
```

The digest identifies the Linux AMD64 container image.

### 7.1. Benefits

- Controlled scanner upgrades.
- Reduced dependency on mutable image tags.
- Improved execution reproducibility.
- Reduced software supply chain risk.
- Predictable scanner binary version.

Scanner upgrades should be introduced deliberately
and validated before release.

Pinning the scanner image does not pin the remotely
retrieved security rules.

## 8. Static Application Security Testing

SAST analyzes application source code without requiring
the application to be executed.

Semgrep uses language-aware pattern matching and static
analysis techniques to identify potentially insecure
code patterns.

```mermaid
flowchart TD
    SOURCE[Application Source Code]

    SOURCE --> PARSER[Source Code Parser]

    PARSER --> AST[Abstract Syntax Tree]

    AST --> ENGINE[Static Analysis Engine]

    RULES[(Security Rules)] --> ENGINE

    ENGINE --> MATCHES[Rule Matches]

    MATCHES --> FINDINGS[Security Findings]

    FINDINGS --> REPORT[Structured Security Report]

    style PARSER fill:#1d4ed8,color:#fff
    style ENGINE fill:#1d4ed8,color:#fff
    style AST fill:#6d28d9,color:#fff
    style RULES fill:#6d28d9,color:#fff
    style FINDINGS fill:#6d28d9,color:#fff
    style REPORT fill:#6d28d9,color:#fff
```

The diagram represents a simplified logical view
of static source code analysis.

### 8.1. Example Security Findings

| Security Domain | Example Finding |
|-----------------|-----------------|
| Injection | Potential SQL injection |
| Command Execution | Unsafe shell command execution |
| Cryptography | Weak cryptographic algorithms |
| Deserialization | Unsafe deserialization |
| Input Validation | Insufficient input validation |
| Web Security | Potential cross-site scripting |
| Authentication | Insecure authentication patterns |
| Python Security | Unsafe use of Python APIs |

Actual detection depends on the selected rules,
supported languages and analysis capabilities.

## 9. Security Rule Configuration

The workflow uses the following Semgrep Registry rule sets:

```bash
--config p/python
--config p/owasp-top-ten
```

### 9.1. Python Security Rules

`p/python`

Provides rules targeting Python programming patterns,
security weaknesses and potentially unsafe API usage.

### 9.2. OWASP Security Rules

`p/owasp-top-ten`

Provides security rules associated with common web
application security risks.

The ruleset does not guarantee complete coverage
of every OWASP Top 10 category.

### 9.3. Rule Distribution

```mermaid
flowchart TD
    REGISTRY[(Semgrep Registry)]

    REGISTRY --> PYTHON[Python Rules]
    REGISTRY --> OWASP[OWASP Top 10 Rules]

    PYTHON --> ENGINE[Semgrep Analysis Engine]
    OWASP --> ENGINE

    SOURCE[Application Source Code] --> ENGINE

    ENGINE --> FINDINGS[Security Findings]

    style REGISTRY fill:#6d28d9,color:#fff
    style PYTHON fill:#6d28d9,color:#fff
    style OWASP fill:#6d28d9,color:#fff
    style ENGINE fill:#1d4ed8,color:#fff
    style FINDINGS fill:#6d28d9,color:#fff
```

The security rules are retrieved dynamically
during workflow execution.

This allows the scanner to consume updated rules
without requiring a container image upgrade.

However, dynamic rule retrieval introduces a dependency
on an external service and may change scan results
between executions.

A future implementation may use centrally maintained
and version-controlled local rule sets.

## 10. Container Security Hardening

The Semgrep scanner executes inside a dedicated Docker
container with restricted runtime privileges.

### 10.1. Linux Capabilities

```bash
--cap-drop ALL
```

Removes default Linux capabilities from the container.

The static analysis process does not require additional
privileged operating system capabilities.

### 10.2. Privilege Escalation Prevention

```bash
--security-opt no-new-privileges
```

Prevents container processes from acquiring additional
privileges through executable files.

### 10.3. Read-Only Source Code

```bash
-v "${GITHUB_WORKSPACE}:/src:ro"
```

Mounts application source code into the scanner container
in read-only mode.

The scanner can analyze repository contents without
modifying the application source code.

### 10.4. Dedicated Report Directory

```bash
-v "${RUNNER_TEMP}/semgrep-reports:/reports"
```

Provides a dedicated writable directory for generated
security reports.

Reports are stored outside the checked-out repository.

This separates untrusted application source code
from generated workflow artifacts.

### 10.5. Network Access

Network access remains enabled because the workflow
retrieves security rules from the Semgrep Registry.

Unlike the Gitleaks workflow, the current Semgrep
implementation does not use:

```bash
--network none
```

Network isolation may be introduced in the future
when security rules are provided locally.

### 10.6. Telemetry

```bash
--metrics off
```

Disables Semgrep usage metrics.

This setting does not disable network communication
required for retrieving security rules.

### 10.7. Container Cleanup

```bash
--rm
```

Automatically removes the scanner container after execution.

### 10.8. Container Trust Boundaries

```mermaid
flowchart TD
    subgraph RUNNER["GitHub-hosted Runner"]
        REPO[Checked-out Repository]

        subgraph CONTAINER["Semgrep Container"]
            ENGINE[Static Analysis Engine]
            RULES[Security Rules]
        end

        OUTPUT[Dedicated Report Directory]

        REPO -->|Read-only mount| ENGINE
        RULES --> ENGINE
        ENGINE -->|Writable mount| OUTPUT
    end

    REGISTRY[(External Semgrep Registry)] -->|Rule retrieval| RULES

    OUTPUT --> ARTIFACTS[(GitHub Artifacts)]

    style ENGINE fill:#1d4ed8,color:#fff
    style RULES fill:#6d28d9,color:#fff
    style OUTPUT fill:#6d28d9,color:#fff
    style REGISTRY fill:#92400e,color:#fff
```

### 10.9. Security Hardening Summary

| Security Control | Implementation |
|------------------|----------------|
| Image Integrity | SHA256 digest pinning |
| Capability Restriction | --cap-drop ALL |
| Privilege Escalation | no-new-privileges |
| Source Code Protection | Read-only mount |
| Report Isolation | Dedicated runner temporary directory |
| Credential Protection | persist-credentials: false |
| Usage Metrics | Disabled |
| Container Cleanup | Automatic removal |

The scanner container is not explicitly configured
to run as a non-root user.

The repository mount is read-only, but the entire
container filesystem is not read-only.

## 11. Single Scan Architecture

The workflow performs only one static application
security scan.

Both JSON and SARIF reports are generated during
the same execution.

```bash
semgrep scan \
  --config p/python \
  --config p/owasp-top-ten \
  --metrics off \
  --strict \
  --json-output /reports/semgrep.json \
  --sarif-output /reports/semgrep.sarif \
  /src
```

```mermaid
flowchart TD
    SOURCE[Application Source Code]

    SOURCE --> SCAN[Semgrep Scan]

    SCAN --> JSON[JSON Report]
    SCAN --> SARIF[SARIF Report]

    JSON --> ARTIFACTS[(GitHub Artifacts)]
    SARIF --> ARTIFACTS

    JSON --> JQ[JSON Processing with jq]

    ARTIFACTS --> JQ

    JQ --> GATE{Blocking Findings?}

    GATE -->|No| SUCCESS[Success]
    GATE -->|Yes| FAILURE[Failure]

    style SCAN fill:#1d4ed8,color:#fff
    style JSON fill:#6d28d9,color:#fff
    style SARIF fill:#6d28d9,color:#fff
    style JQ fill:#1d4ed8,color:#fff
    style GATE fill:#92400e,color:#fff
    style SUCCESS fill:#166534,color:#fff
    style FAILURE fill:#991b1b,color:#fff
```

### 11.1. Benefits

- Reduced redundant scanning operations.
- Consistent findings across report formats.
- Reduced workflow execution overhead.
- Simplified troubleshooting.
- Improved maintainability.
- Independent security policy enforcement.

## 12. Report Generation

### 12.1. JSON Report

The structured scan results are stored in:

`semgrep.json`

Depending on the detected finding, the JSON report
may contain:

- Security rule identifier.
- Source code file location.
- Line and column numbers.
- Finding severity.
- Security finding description.
- Rule metadata.
- References.

The JSON report is used as the input for the
Security Quality Gate.

### 12.2. SARIF Report

The SARIF report is stored in:

`semgrep.sarif`

SARIF stands for Static Analysis Results Interchange Format.

It provides a standardized representation of static
analysis results.

The current implementation stores the SARIF report
as a workflow artifact without uploading it to
GitHub Code Scanning.

### 12.3. Artifact Management

| Property | Value |
|----------|-------|
| Artifact name | semgrep-reports |
| JSON report | semgrep.json |
| SARIF report | semgrep.sarif |
| Retention period | 14 days |

The artifact upload step uses:

```yaml
if: always()
```

This allows available reports to be uploaded even
when a previous scanning step fails.

Missing report artifacts cause an upload error.

## 13. Security Quality Gate

The workflow separates security finding detection
from security policy enforcement.

The Security Quality Gate evaluates the generated
JSON report using `jq`.

```bash
jq -e '(.results | type == "array") and
  ([.results[] | select(.extra.severity == "ERROR")] | length == 0)' \
  "${RUNNER_TEMP}/semgrep-reports/semgrep.json"
```

### 13.1. Security Policy

| Rule Severity | Blocking |
|---------------|----------|
| ERROR | Yes |
| WARNING | No |
| INFO | No |

All detected findings remain available in the
generated security reports.

Only findings with the ERROR rule severity block
successful workflow completion.

Semgrep rule severity must not be interpreted
as directly equivalent to CVSS severity.

### 13.2. Decision Flow

```mermaid
flowchart TD
    REPORT[JSON Security Report]

    REPORT --> VALIDATE{Valid Results Array?}

    VALIDATE -->|No| INVALID[Quality Gate Failed]
    VALIDATE -->|Yes| FILTER[Select ERROR Findings]

    FILTER --> COUNT[Count Blocking Findings]

    COUNT --> DECISION{Blocking Findings Exist?}

    DECISION -->|No| PASS[Exit Code 0]
    DECISION -->|Yes| FAIL[Exit Code 1]

    PASS --> SUCCESS[Workflow Passed]
    FAIL --> FAILURE[Workflow Failed]

    style REPORT fill:#6d28d9,color:#fff
    style FILTER fill:#1d4ed8,color:#fff
    style VALIDATE fill:#92400e,color:#fff
    style DECISION fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style SUCCESS fill:#166534,color:#fff
    style INVALID fill:#991b1b,color:#fff
    style FAIL fill:#991b1b,color:#fff
    style FAILURE fill:#991b1b,color:#fff
```

### 13.3. Scanner Error Handling

The scanner uses:

```bash
--strict
```

This causes applicable scanner warnings and errors
to produce a non-zero exit code.

The workflow does not use `continue-on-error`.

A technical scanner failure therefore prevents
successful workflow completion.

### 13.4. Failure Propagation

| Execution Result | Workflow Status |
|------------------|-----------------|
| No blocking findings | SUCCESS |
| ERROR findings detected | FAILURE |
| Scanner execution error | FAILURE |
| Invalid JSON report | FAILURE |
| Missing JSON report | FAILURE |
| Artifact upload error | FAILURE |
| Execution timeout | FAILURE |

To prevent merging insecure changes, the corresponding
status check must additionally be configured as required
in the consuming repository.

## 14. Workflow Execution Lifecycle

```mermaid
sequenceDiagram
    participant CI as Caller Workflow
    participant SG as Semgrep Container
    participant REG as Semgrep Registry
    participant STORE as GitHub Artifacts
    participant GATE as Security Quality Gate

    CI->>SG: Start static code analysis

    SG->>REG: Retrieve security rules
    REG-->>SG: Security rule definitions

    SG->>SG: Analyze source code

    SG-->>CI: JSON and SARIF reports

    CI->>STORE: Upload security reports
    STORE-->>CI: Reports stored

    CI->>GATE: Evaluate JSON findings

    alt No ERROR findings
        GATE-->>CI: Exit code 0
    else ERROR findings detected
        GATE-->>CI: Exit code 1
    end
```

The diagram illustrates the normal execution path
of the reusable workflow.

Technical scanner failures may prevent subsequent
Security Quality Gate execution.

## 15. Permissions and Execution Security

### 15.1. GitHub Token Permissions

```yaml
permissions:
  contents: read
```

The workflow does not require:

- Repository write permissions.
- Package registry write permissions.
- Security event write permissions.
- OIDC token permissions.
- Semgrep Cloud credentials.
- Additional repository secrets.

### 15.2. Execution Timeout

```yaml
timeout-minutes: 10
```

The workflow defines a maximum job execution time
of 10 minutes.

This limits the resources consumed by unexpectedly
long or stalled scanning operations.

## 16. Workflow Usage

### 16.1. Local Repository Usage

```yaml
jobs:
  sast:
    uses: ./.github/workflows/semgrep.yml
```

The caller and reusable workflow are resolved
from the same commit.

### 16.2. Cross-Repository Usage

```yaml
name: Application Security

on:
  pull_request:
    branches: [main]

  push:
    branches: [main]

permissions:
  contents: read

jobs:
  sast:
    uses: toma-soft/github-actions/.github/workflows/semgrep.yml@v1.0.0
```

The release tag is illustrative.

Production consumers should use a verified release
reference, preferably a full commit SHA.

### 16.3. Centralized Workflow Consumption

```mermaid
flowchart TD
    CENTRAL["toma-soft/github-actions"]

    CENTRAL --> SAST[Reusable Semgrep Workflow]

    SAST --> AGENT[AI DevSecOps Agent]
    SAST --> SERVICE[Future AI Service]
    SAST --> PLATFORM[LLM Inference Platform]

    style CENTRAL fill:#6d28d9,color:#fff
    style SAST fill:#1d4ed8,color:#fff
```

Multiple repositories can consume the same centrally
maintained static application security testing logic.

## 17. SAST within the DevSecOps Architecture

Static application security testing is one component
of a broader Defense in Depth architecture.

```mermaid
flowchart TD
    SOURCE[Application Repository]

    SOURCE --> SECRETS[Gitleaks Secret Detection]
    SOURCE --> SAST[Semgrep SAST]
    SOURCE --> SCA[Trivy SCA]
    SOURCE --> MISCONFIG[Trivy Misconfiguration]

    SECRETS --> GATE{All Security Checks Passed?}
    SAST --> GATE
    SCA --> GATE
    MISCONFIG --> GATE

    GATE -->|No| BLOCK[Pipeline Blocked]
    GATE -->|Yes| BUILD[Container Build]

    BUILD --> IMAGE[Container Security Scan]

    IMAGE --> RELEASE[Controlled Image Publication]

    style SECRETS fill:#1d4ed8,color:#fff
    style SAST fill:#1d4ed8,color:#fff
    style SCA fill:#1d4ed8,color:#fff
    style MISCONFIG fill:#1d4ed8,color:#fff
    style GATE fill:#92400e,color:#fff
    style BLOCK fill:#991b1b,color:#fff
    style RELEASE fill:#166534,color:#fff
```

Container building, container scanning and image
publication are outside the scope of this workflow.

## 18. Limitations

- Detection depends on selected security rules.
- Static analysis may produce false-positive findings.
- Static analysis may miss actual vulnerabilities.
- Community Edition has limited cross-function and
  cross-file analysis capabilities.
- Security rules are retrieved dynamically.
- Registry availability is required.
- Repository-controlled ignore files and suppression
  annotations may affect scanning coverage.
- Some files may be skipped due to size or analysis
  limitations.
- Repositories without applicable source code may
  pass without meaningful SAST coverage.
- Generated reports may contain source code information.
- Not all external GitHub Actions are pinned to full
  commit SHAs.
- A successful scan does not guarantee application
  security.

SAST must be combined with additional security controls,
including SCA, Secret Detection, Configuration Security,
Container Security and Runtime Security.

## 19. Design Principles

| Principle | Description |
|-----------|-------------|
| Single Responsibility | Static application security testing only |
| Shift Left Security | Detect security weaknesses before deployment |
| DRY | Centralized SAST implementation |
| Reusability | Cross-repository workflow consumption |
| Least Privilege | Read-only repository permissions |
| Defense in Depth | Multiple security controls |
| Fail Closed | Blocking findings and scanner errors fail the workflow |
| Maintainability | Short and specialized workflow |
| Efficiency | Single scan with multiple report formats |
| Separation of Concerns | Independent scanning and policy enforcement |
| Reproducibility | Container image digest pinning |

## 20. References

- [Semgrep Documentation](https://semgrep.dev/docs/)
- [Semgrep CLI Reference](https://semgrep.dev/docs/cli-reference/)
- [Semgrep Registry](https://semgrep.dev/registry)
- [Semgrep GitHub Repository](https://github.com/semgrep/semgrep)
- [Official Semgrep Container Images](https://hub.docker.com/r/semgrep/semgrep)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [GitHub Reusable Workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
- [jq Documentation](https://jqlang.org/manual/)

---

Maintained by **TOMA Software**.
