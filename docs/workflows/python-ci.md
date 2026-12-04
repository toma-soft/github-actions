# Python – Continuous Integration

## 1. Overview

The Python CI workflow provides centralized application
validation for Python-based software projects.

Its primary responsibility is to verify dependency
consistency, source code quality, formatting, automated
tests and code coverage.

The workflow complements the existing security workflows
by introducing application-level quality controls.

It is maintained as a reusable CI/CD component by
TOMA Software.

## 2. Workflow Location

`.github/workflows/python-ci.yml`

## 3. Workflow Trigger

```yaml
on:
  workflow_call:
```

The workflow does not define independent execution triggers.

Execution triggers are defined by the caller workflow.

This allows multiple Python application repositories
to consume the same centralized CI implementation.

## 4. Architecture

```mermaid
flowchart TD
    CALLER[Caller Workflow]

    subgraph WORKFLOW["Reusable Python CI Workflow"]
        CHECKOUT[Checkout Repository]
        PYTHON[Setup Python]
        DEPS[Install Dependencies]
        CHECK[Validate Dependencies]
        LINT[Ruff Linting]
        FORMAT[Ruff Formatting Check]
        TEST[Execute Pytest]
        COVERAGE[Measure Code Coverage]
        GATE{Tests and Coverage Passed?}

        CHECKOUT --> PYTHON
        PYTHON --> DEPS
        DEPS --> CHECK
        CHECK --> LINT
        LINT --> FORMAT
        FORMAT --> TEST
        TEST --> COVERAGE
        COVERAGE --> GATE
    end

    CALLER --> CHECKOUT

    GATE -->|Yes| PASS[Workflow Passed]
    GATE -->|No| FAIL[Workflow Failed]

    TEST --> REPORTS[JUnit and Coverage Reports]
    REPORTS --> ARTIFACTS[(GitHub Artifacts)]

    style PYTHON fill:#1d4ed8,color:#fff
    style DEPS fill:#1d4ed8,color:#fff
    style LINT fill:#1d4ed8,color:#fff
    style FORMAT fill:#1d4ed8,color:#fff
    style TEST fill:#1d4ed8,color:#fff
    style COVERAGE fill:#1d4ed8,color:#fff
    style REPORTS fill:#6d28d9,color:#fff
    style GATE fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

The workflow separates environment preparation,
dependency management, source code validation,
automated testing and report generation.

Each validation step must complete successfully
before the next validation step is executed.

Available test reports are uploaded even when
the test execution step fails.

## 5. Workflow Components

| Component | Responsibility |
|-----------|----------------|
| GitHub Actions | Workflow orchestration |
| GitHub-hosted runner | Workflow execution environment |
| actions/checkout | Repository checkout |
| actions/setup-python | Python runtime installation |
| Pip | Python dependency installation |
| pip check | Installed dependency consistency |
| Ruff | Source code linting and formatting |
| Pytest | Automated test execution |
| Pytest-cov | Code coverage measurement |
| actions/upload-artifact | Test report storage |

## 6. Input Parameters

The workflow exposes configurable input parameters
to support different Python application repositories.

| Input | Type | Default | Required |
|-------|------|---------|----------|
| python-version | string | 3.12 | No |
| working-directory | string | . | No |
| coverage-source | string | None | Yes |
| coverage-threshold | number | 0 | No |

### 6.1. Python Version

```yaml
python-version:
  type: string
  default: "3.12"
```

Defines the Python runtime version used during
dependency installation and test execution.

The selected Python version should remain compatible
with the application runtime environment.

An explicit patch version may be used when stricter
runtime reproducibility is required.

### 6.2. Working Directory

```yaml
working-directory:
  type: string
  default: "."
```

Defines the application directory within the
checked-out repository.

This allows the workflow to support both standalone
application repositories and monorepo architectures.

### 6.3. Coverage Source

```yaml
coverage-source:
  type: string
  required: true
```

Defines the application module, package or directory
included in code coverage measurement.

The coverage source should target production application
code rather than test files.

### 6.4. Coverage Threshold

```yaml
coverage-threshold:
  type: number
  default: 0
```

Defines the minimum acceptable code coverage percentage.

The expected value is between 0 and 100.

A value of zero disables the minimum coverage threshold
without disabling coverage measurement.

Different applications may define different coverage
requirements according to their development maturity
and quality policies.

## 7. Repository Checkout

```yaml
- name: Checkout repository
  uses: actions/checkout@v7
  with:
    persist-credentials: false
```

The workflow checks out the repository associated
with the caller workflow.

Checkout credentials are not persisted for
subsequent workflow steps.

## 8. Python Runtime

```yaml
- name: Setup Python
  uses: actions/setup-python@v6
  with:
    python-version: ${{ inputs.python-version }}
```

The workflow installs the Python runtime specified
by the caller.

Using a configurable Python runtime helps reduce
differences between application development,
testing and deployment environments.

The default Python version is 3.12.

## 9. Dependency Management

The workflow expects two dependency files
within the selected working directory.

```text
requirements.txt
requirements-dev.txt
```

### 9.1. Runtime Dependencies

The `requirements.txt` file defines packages required
by the application during normal execution.

Example:

```text
fastapi
uvicorn
pydantic
httpx
kubernetes
```

The example is illustrative.

Application dependencies should use explicitly
controlled versions.

### 9.2. Development Dependencies

The `requirements-dev.txt` file defines packages
required during development and CI execution.

Example:

```text
ruff==0.15.0
pytest==9.2.0
pytest-cov==7.1.0
```

Development dependencies should not be installed
in production container images unless explicitly
required by the application.

### 9.3. Dependency Separation

```mermaid
flowchart TD
    REPO[Python Application Repository]

    REPO --> RUNTIME[requirements.txt]
    REPO --> DEV[requirements-dev.txt]

    RUNTIME --> CI[CI Environment]
    DEV --> CI

    RUNTIME --> PROD[Production Container]

    CI --> RUFF[Ruff]
    CI --> PYTEST[Pytest]
    CI --> COVERAGE[Code Coverage]

    PROD --> APP[Application Runtime]

    style RUNTIME fill:#6d28d9,color:#fff
    style DEV fill:#6d28d9,color:#fff
    style CI fill:#1d4ed8,color:#fff
    style PROD fill:#166534,color:#fff
```

The separation of runtime and development dependencies
reduces unnecessary production image contents and
helps limit the production dependency attack surface.

### 9.4. Dependency Installation

```bash
python -m pip install \
  -r requirements.txt \
  -r requirements-dev.txt
```

Both dependency files are installed within the
CI execution environment.

Missing dependency files or installation errors
cause workflow failure.

### 9.5. Dependency Consistency

```bash
python -m pip check
```

The command verifies whether installed Python
packages have compatible declared dependencies.

Dependency consistency errors cause workflow failure.

This check does not perform vulnerability analysis.

Dependency vulnerability scanning is provided
by the dedicated Trivy SCA workflow.

## 10. Ruff – Source Code Linting

Ruff provides static validation of Python
source code against configured linting rules.

```bash
ruff check .
```

Depending on the active configuration, Ruff
may identify:

- Unused imports.
- Undefined names.
- Invalid programming patterns.
- Unnecessary code.
- Style violations.
- Selected error-prone programming constructs.

The workflow does not automatically modify
application source code.

Linting violations cause workflow failure.

### 10.1. Ruff Configuration

Ruff supports project-specific configuration
through files such as:

- pyproject.toml
- ruff.toml
- .ruff.toml

The current workflow uses the configuration
available within the consuming repository.

When no project configuration exists,
Ruff applies its default configuration.

## 11. Ruff – Code Formatting

The workflow verifies Python source code formatting.

```bash
ruff format --check .
```

The command checks whether source files conform
to the configured formatting rules.

It does not rewrite source code.

Incorrectly formatted files cause workflow failure.

### 11.1. Linting and Formatting Architecture

```mermaid
flowchart TD
    SOURCE[Python Source Code]

    SOURCE --> LINT[Ruff Linting]

    RULES[(Linting Rules)] --> LINT

    LINT --> DECISION1{Linting Passed?}

    DECISION1 -->|No| FAIL[Workflow Failed]
    DECISION1 -->|Yes| FORMAT[Ruff Format Check]

    FORMAT --> DECISION2{Formatting Passed?}

    DECISION2 -->|No| FAIL
    DECISION2 -->|Yes| TEST[Automated Testing]

    style LINT fill:#1d4ed8,color:#fff
    style FORMAT fill:#1d4ed8,color:#fff
    style DECISION1 fill:#92400e,color:#fff
    style DECISION2 fill:#92400e,color:#fff
    style FAIL fill:#991b1b,color:#fff
    style TEST fill:#166534,color:#fff
```

Linting and formatting validation provide
complementary source code quality controls.

They do not replace dedicated application
security testing.

## 12. Automated Testing

The workflow uses Pytest to execute automated
application tests.

```bash
python -m pytest
```

Pytest discovers and executes tests according
to its test discovery configuration.

Supported testing scenarios may include:

- Unit tests.
- Integration tests.
- API tests.
- Validation tests.
- Regression tests.
- Security-related application tests.

The actual test coverage and test quality
depend on the consuming application repository.

### 12.1. Test Execution

```mermaid
flowchart TD
    SOURCE[Application Source Code]

    SOURCE --> TESTS[Automated Tests]

    TESTS --> PYTEST[Pytest Execution]

    PYTEST --> RESULT{Tests Passed?}

    RESULT -->|Yes| PASS[Successful Execution]
    RESULT -->|No| FAIL[Failed Execution]

    PYTEST --> JUNIT[JUnit XML Report]

    style PYTEST fill:#1d4ed8,color:#fff
    style RESULT fill:#92400e,color:#fff
    style JUNIT fill:#6d28d9,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

Failed tests cause workflow failure.

The workflow does not use `continue-on-error`.

A repository containing no discoverable tests
also fails the test execution step.

## 13. Code Coverage

Code coverage provides information about
application source code executed during testing.

The workflow uses the Pytest-cov plugin.

```bash
python -m pytest \
  --junitxml="${RUNNER_TEMP}/junit.xml" \
  --cov="${COVERAGE_SOURCE}" \
  --cov-report=term-missing \
  --cov-report="xml:${RUNNER_TEMP}/coverage.xml" \
  --cov-fail-under="${COVERAGE_THRESHOLD}"
```

### 13.1. Coverage Configuration

| Parameter | Responsibility |
|-----------|----------------|
| --cov | Select application coverage source |
| --cov-report=term-missing | Display coverage and missing lines |
| --cov-report=xml | Generate machine-readable coverage report |
| --cov-fail-under | Enforce minimum coverage threshold |

The coverage source and threshold are provided
by the caller workflow.

### 13.2. Coverage Quality Gate

```mermaid
flowchart TD
    TESTS[Automated Test Execution]

    TESTS --> COVERAGE[Coverage Measurement]

    COVERAGE --> ACTUAL[Actual Coverage Percentage]

    THRESHOLD[Configured Coverage Threshold] --> GATE

    ACTUAL --> GATE{Coverage Meets Threshold?}

    GATE -->|Yes| PASS[Coverage Gate Passed]
    GATE -->|No| FAIL[Coverage Gate Failed]

    COVERAGE --> XML[Coverage XML Report]

    style COVERAGE fill:#1d4ed8,color:#fff
    style ACTUAL fill:#6d28d9,color:#fff
    style THRESHOLD fill:#6d28d9,color:#fff
    style XML fill:#6d28d9,color:#fff
    style GATE fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

Example:

| Coverage Threshold | Actual Coverage | Result |
|--------------------|-----------------|--------|
| 80% | 85% | PASS |
| 80% | 80% | PASS |
| 80% | 75% | FAIL |
| 0% | 25% | PASS |

These examples assume that all other validation
steps and automated tests complete successfully.

A high coverage percentage does not guarantee
that tests are effective or that application
behavior is correct.

## 14. Report Generation

### 14.1. JUnit XML

The workflow generates a structured test report.

```text
junit.xml
```

The report may contain:

- Executed test cases.
- Successful tests.
- Failed tests.
- Skipped tests.
- Execution times.
- Failure descriptions.

The JUnit XML format can be consumed by compatible
testing and reporting platforms.

### 14.2. Coverage XML

The workflow generates a structured coverage report.

```text
coverage.xml
```

The report contains coverage measurement results
for the selected application source.

The report may be consumed by compatible code
quality platforms, including SonarQube.

SonarQube integration is not part of the current
workflow implementation.

### 14.3. Report Lifecycle

```mermaid
sequenceDiagram
    participant CI as Caller Workflow
    participant PY as Python Runtime
    participant TEST as Pytest
    participant COV as Coverage Engine
    participant STORE as GitHub Artifacts

    CI->>PY: Prepare runtime and dependencies

    CI->>TEST: Execute automated tests

    TEST->>COV: Measure executed application code

    COV-->>TEST: Coverage results

    TEST-->>CI: JUnit XML and test status
    COV-->>CI: Coverage XML

    CI->>STORE: Upload available reports

    STORE-->>CI: Reports stored
```

The diagram illustrates the normal execution
path of the workflow.

Some technical execution failures may prevent
report generation.

## 15. Artifact Management

| Property | Value |
|----------|-------|
| Artifact name | python-ci-reports |
| Test report | junit.xml |
| Coverage report | coverage.xml |
| Retention period | 14 days |

Reports are generated in the runner temporary
directory rather than the application repository.

The report upload step executes after successful
or failed test execution.

It does not execute when the test step was skipped
because of an earlier validation failure.

The upload step fails if no report files are found.

## 16. Quality Gates

The workflow implements several independent
application quality controls.

| Quality Control | Blocking Condition |
|-----------------|--------------------|
| Dependency Installation | Installation failure |
| Dependency Consistency | Incompatible installed dependencies |
| Linting | Ruff rule violation |
| Formatting | Incorrect source code formatting |
| Automated Testing | Failed or missing tests |
| Code Coverage | Coverage below configured threshold |
| Artifact Management | Report upload failure or no report files |

The workflow does not automatically correct
source code or test failures.

Detected issues must be resolved by the
application development process.

Required status checks must additionally be
configured in the consuming repository to
prevent merging invalid changes.

## 17. Permissions and Execution Security

### 17.1. GitHub Token Permissions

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

### 17.2. Execution Timeout

```yaml
timeout-minutes: 15
```

The workflow defines a maximum job execution
time of 15 minutes.

This limits resources consumed by unexpectedly
long dependency installation or test execution.

### 17.3. Input Handling

Caller-controlled coverage parameters are passed
to shell commands through environment variables.

```yaml
env:
  COVERAGE_SOURCE: ${{ inputs.coverage-source }}
  COVERAGE_THRESHOLD: ${{ inputs.coverage-threshold }}
```

The environment variables are quoted during
shell execution.

This avoids directly interpolating caller-provided
expressions into shell scripts.

### 17.4. Untrusted Code Execution

Unlike conventional static security scanning,
automated testing executes application code.

Python dependency installation may also execute
package build-related code.

```mermaid
flowchart TD
    PR[Application Repository]

    subgraph RUNNER["Isolated GitHub-hosted Runner"]
        INSTALL[Dependency Installation]
        TEST[Application Test Execution]
        REPORTS[Test Reports]

        INSTALL --> TEST
        TEST --> REPORTS
    end

    PR --> INSTALL

    REGISTRY[(Python Package Registry)] --> INSTALL

    REPORTS --> ARTIFACTS[(GitHub Artifacts)]

    style INSTALL fill:#92400e,color:#fff
    style TEST fill:#92400e,color:#fff
    style REPORTS fill:#6d28d9,color:#fff
    style REGISTRY fill:#6d28d9,color:#fff
```

Untrusted application validation must not
receive privileged deployment credentials
or unnecessary write permissions.

The current implementation uses GitHub-hosted
runners with restricted GitHub token permissions.

The workflow does not provide complete network
isolation or a dedicated application sandbox.

## 18. Workflow Usage

### 18.1. Local Repository Usage

```yaml
jobs:
  python:
    uses: ./.github/workflows/python-ci.yml
    with:
      python-version: "3.12"
      working-directory: tests/fixtures/python-ci
      coverage-source: app
      coverage-threshold: 100
```

The caller and reusable workflow are resolved
from the same commit.

### 18.2. Cross-Repository Usage

```yaml
name: Python Application CI

on:
  pull_request:
    branches: [main]

  push:
    branches: [main]

permissions:
  contents: read

jobs:
  python:
    uses: toma-soft/github-actions/.github/workflows/python-ci.yml@v1.0.0
    with:
      python-version: "3.12"
      coverage-source: my_application
      coverage-threshold: 80
```

The release reference and application module
are illustrative examples.

Production consumers should use a verified
release reference, preferably a full commit SHA.

### 18.3. Centralized Workflow Consumption

```mermaid
flowchart TD
    CENTRAL["toma-soft/github-actions"]

    CENTRAL --> PYTHON[Reusable Python CI]

    PYTHON --> AGENT[AI DevSecOps Agent]
    PYTHON --> EMBEDDING[Embedding Service]
    PYTHON --> RETRIEVAL[Retrieval Service]
    PYTHON --> OTHER[Future Python Applications]

    style CENTRAL fill:#6d28d9,color:#fff
    style PYTHON fill:#1d4ed8,color:#fff
```

Multiple Python repositories can consume
the same centrally maintained application
validation workflow.

## 19. Reusable Workflow Testing

The shared GitHub Actions repository is not
itself a Python application.

A dedicated test fixture is therefore used
to validate the reusable Python CI workflow.

### 19.1. Test Fixture Location

```text
tests/fixtures/python-ci/
├── app.py
├── test_app.py
├── requirements.txt
└── requirements-dev.txt
```

The fixture contains a minimal Python application
and deterministic automated tests.

### 19.2. Test Fixture Architecture

```mermaid
flowchart TD
    CI[Central CI Workflow]

    CI --> PYTHON[Reusable Python CI]

    FIXTURE[Python Test Fixture] --> PYTHON

    PYTHON --> INSTALL[Dependency Installation]
    INSTALL --> LINT[Linting and Formatting]
    LINT --> TEST[Automated Tests]

    TEST --> COVERAGE{Coverage 100 percent?}

    COVERAGE -->|Yes| PASS[Integration Check Passed]
    COVERAGE -->|No| FAIL[Integration Check Failed]

    style FIXTURE fill:#6d28d9,color:#fff
    style PYTHON fill:#1d4ed8,color:#fff
    style COVERAGE fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

The fixture confirms that the reusable workflow
can execute against a small Python project.

### 19.3. Validation Scenarios

| Scenario | Expected Result |
|----------|-----------------|
| Valid Python application | PASS |
| Linting violation | FAIL |
| Incorrect formatting | FAIL |
| Failed assertion | FAIL |
| Missing tests | FAIL |
| Insufficient code coverage | FAIL |
| Dependency installation failure | FAIL |

Negative validation scenarios must be tested
separately before considering all quality
controls fully verified.

## 20. Python CI within the DevSecOps Architecture

The Python CI workflow complements the existing
source code security workflows.

```mermaid
flowchart TD
    SOURCE[Application Repository]

    subgraph SECURITY["Source Code Security"]
        GITLEAKS[Gitleaks]
        SAST[Semgrep]
        SCA[Trivy SCA]
        CONFIG[Trivy Misconfiguration]
        ORT[ORT Governance]
    end

    subgraph QUALITY["Application Quality"]
        PYTHON[Python CI]
        LINT[Ruff]
        TEST[Pytest]
        COVERAGE[Code Coverage]

        PYTHON --> LINT
        PYTHON --> TEST
        PYTHON --> COVERAGE
    end

    SOURCE --> GITLEAKS
    SOURCE --> SAST
    SOURCE --> SCA
    SOURCE --> CONFIG
    SOURCE --> ORT
    SOURCE --> PYTHON

    GITLEAKS --> GATE
    SAST --> GATE
    SCA --> GATE
    CONFIG --> GATE
    ORT --> GATE
    LINT --> GATE
    TEST --> GATE
    COVERAGE --> GATE

    GATE{All Required Checks Passed?}

    GATE -->|Yes| BUILD[Container Build]
    GATE -->|No| FAIL[Pipeline Blocked]

    style PYTHON fill:#1d4ed8,color:#fff
    style GATE fill:#92400e,color:#fff
    style BUILD fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

The diagram illustrates the broader planned
CI/CD architecture.

Container build and release operations are
outside the scope of this workflow.

## 21. Limitations

- The workflow currently supports requirements-based
  Python dependency management.
- Poetry and uv are not explicitly supported.
- Dependency pinning does not guarantee complete
  build reproducibility.
- Transitive dependencies may remain unpinned.
- Dependency installation can execute untrusted
  package build logic.
- Coverage quality depends on the selected source.
- High coverage does not guarantee effective tests.
- Ruff configuration is controlled by the
  consuming repository.
- Test code is executed without a dedicated
  application sandbox.
- Not all external GitHub Actions are pinned
  to full commit SHAs.
- Artifact reports may contain application
  implementation details.
- A successful workflow does not guarantee
  application security or correctness.

Application CI must be combined with dedicated
security testing, container validation and
runtime security controls.

## 22. Design Principles

| Principle | Description |
|-----------|-------------|
| Single Responsibility | Python application validation |
| DRY | Centralized Python CI implementation |
| Reusability | Cross-repository workflow consumption |
| Least Privilege | Read-only repository permissions |
| Fail Closed | Validation failures fail the workflow |
| Maintainability | Short and specialized workflow |
| Separation of Concerns | Runtime and development dependencies |
| Configurability | Application-specific input parameters |
| Testability | Dedicated workflow test fixture |
| Documentation as Code | Version-controlled documentation |
| Shift Left Quality | Validate applications before deployment |

## 23. References

- [Python Documentation](https://docs.python.org/3/)
- [Python Package Installer](https://pip.pypa.io/)
- [Ruff Documentation](https://docs.astral.sh/ruff/)
- [Pytest Documentation](https://docs.pytest.org/)
- [Pytest-cov Documentation](https://pytest-cov.readthedocs.io/)
- [GitHub Setup Python Action](https://github.com/actions/setup-python)
- [GitHub Reusable Workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)

---

Maintained by **TOMA Software**.
