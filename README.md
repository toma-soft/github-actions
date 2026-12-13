# TOMA Software – Shared GitHub Actions

![CI](https://github.com/toma-soft/github-actions/actions/workflows/ci.yml/badge.svg)
![Dependency Governance](https://github.com/toma-soft/github-actions/actions/workflows/governance.yml/badge.svg)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

A centralized collection of reusable GitHub Actions workflows and composite actions for secure, consistent and maintainable software delivery.

The repository provides a shared DevSecOps foundation for TOMA Software projects, covering source code security, dependency governance, Python CI, container validation, SBOM generation, registry publication and cryptographic image signing.

**Build once. Validate. Publish. Sign. Verify.**

## 1. Design Principles

| Principle | Implementation |
|---|---|
| DRY | Centralized CI/CD implementation shared across repositories |
| Single Responsibility | Specialized workflows and composite actions |
| Security by Design | Security checks integrated into delivery pipelines |
| Least Privilege | Read-only CI and explicitly authorized release jobs |
| Build Once | Validate and publish the same local image within a release job |
| Artifact Identity | Local image IDs and immutable registry digest references |
| Fail Closed | Blocking validation failures stop subsequent delivery steps |
| Documentation as Code | Version-controlled technical documentation |

## 2. Architecture

Application repositories define lightweight caller workflows. The shared repository provides orchestration and reusable implementation components.

```mermaid
flowchart TD
    subgraph APP[Application Repository]
        CI[CI Workflow]
        GOV[Governance Workflow]
        REL[Release Workflow]
    end

    subgraph SHARED[Shared GitHub Actions]
        SEC[Source Security Workflows]
        PY[Python CI]
        ORT[ORT Dependency Governance]
        CCI[Container CI]
        CREL[Image Release]
        ACT[Shared Composite Actions]
        CCI --> ACT
        CREL --> ACT
    end

    CI --> SEC
    CI --> PY
    CI --> CCI
    GOV --> ORT
    REL --> CREL
    ACT --> REPORTS[(CI Reports and SBOM)]
    CREL --> GHCR[(GitHub Container Registry)]
    GHCR --> SIGNED[Verified Signed Image]

    style CI fill:#1d4ed8,color:#fff
    style GOV fill:#1d4ed8,color:#fff
    style REL fill:#1d4ed8,color:#fff
    style ACT fill:#6d28d9,color:#fff
    style REPORTS fill:#6d28d9,color:#fff
    style GHCR fill:#6d28d9,color:#fff
    style SIGNED fill:#166534,color:#fff
```

Reusable workflows define job orchestration and permissions. Composite actions implement individual steps that can share the same runner, Docker Engine and local image.

## 3. Reusable Workflows

| Workflow | Responsibility | Documentation |
|---|---|---|
| `gitleaks.yml` | Secret detection in Git history | [Gitleaks](docs/workflows/gitleaks.md) |
| `trivy-sca.yml` | Dependency vulnerability scanning | [Trivy SCA](docs/workflows/trivy-sca.md) |
| `trivy-misconfig.yml` | Configuration security scanning | [Trivy Misconfig](docs/workflows/trivy-misconfig.md) |
| `semgrep.yml` | Static application security testing | [Semgrep](docs/workflows/semgrep.md) |
| `ort-governance.yml` | Dependency analysis and governance reporting | [ORT Governance](docs/workflows/ort-governance.md) |
| `python-ci.yml` | Dependency installation, linting, formatting, tests and coverage | [Python CI](docs/workflows/python-ci.md) |
| `container-ci.yml` | Container build, scan, smoke test and SBOM | [Container CI](docs/workflows/container-ci.md) |
| `image-release.yml` | Container validation, publication, signing and verification | [Image Release](docs/workflows/image-release.md) |

Workflow definitions are located in [`.github/workflows/`](.github/workflows/).

## 4. Composite Actions

| Action | Responsibility | Documentation |
|---|---|---|
| `docker-build` | Build and load a local container image | [Docker Build](docs/actions/docker-build.md) |
| `trivy-image-scan` | Scan the local image and enforce vulnerability policy | [Trivy Image Scan](docs/actions/trivy-image-scan.md) |
| `container-smoke-test` | Validate HTTP availability under restricted runtime settings | [Container Smoke Test](docs/actions/container-smoke-test.md) |
| `sbom-generation` | Generate and validate a CycloneDX JSON inventory | [SBOM Generation](docs/actions/sbom-generation.md) |
| `ghcr-publish` | Publish an existing image and verify configuration identity | [GHCR Publish](docs/actions/ghcr-publish.md) |
| `cosign-signing` | Sign and verify an immutable registry image reference | [Cosign Signing](docs/actions/cosign-signing.md) |

Action definitions are located in [`.github/actions/`](.github/actions/).

## 5. Container Software Supply Chain

```mermaid
flowchart TD
    START[Container Workflow] --> BUILD[Docker Build]
    BUILD --> ID[Local Image ID]
    ID --> SCAN[Trivy Image Scan]
    SCAN --> SMOKE[Container Smoke Test]
    SMOKE --> SBOM[CycloneDX SBOM]
    SBOM --> GATE{Required Validation Passed?}
    GATE -->|No| BLOCK[Delivery Blocked]
    GATE -->|Yes| MODE{Execution Path}
    MODE -->|CI| PASS[Validation Passed]
    MODE -->|Release| PUSH[GHCR Publication]
    PUSH --> DIGEST[Registry Manifest Digest]
    DIGEST --> SIGN[Cosign Keyless Signing]
    SIGN --> VERIFY[Signature and Identity Verification]
    VERIFY --> RELEASE[Verified Release]

    style BUILD fill:#1d4ed8,color:#fff
    style ID fill:#6d28d9,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style SMOKE fill:#1d4ed8,color:#fff
    style SBOM fill:#1d4ed8,color:#fff
    style GATE fill:#92400e,color:#fff
    style MODE fill:#92400e,color:#fff
    style BLOCK fill:#991b1b,color:#fff
    style PASS fill:#166534,color:#fff
    style DIGEST fill:#6d28d9,color:#fff
    style RELEASE fill:#166534,color:#fff
```

Container CI and Image Release are independent executions. Each release builds its own image and validates it before publication. The release does not rebuild the image between validation and publication.

The local image ID identifies the image configuration; the registry manifest digest identifies the published manifest. Cosign signs the latter rather than a mutable tag.

## 6. Quick Start

The following examples use `@main` for initial integration. For stable consumers, replace it with a reviewed full commit SHA and update the expected signing certificate identity to match the selected reusable workflow reference.

The examples assume a Python HTTP application with a root Dockerfile and a `/health` endpoint on port 8080.

### Continuous Integration

Create `.github/workflows/ci.yml` in the application repository:

```yaml
name: CI

on:
  pull_request:
    branches: [main]

  push:
    branches: [main]

  workflow_dispatch:

permissions:
  contents: read

jobs:
  secrets:
    uses: toma-soft/github-actions/.github/workflows/gitleaks.yml@main

  sca:
    uses: toma-soft/github-actions/.github/workflows/trivy-sca.yml@main

  misconfig:
    uses: toma-soft/github-actions/.github/workflows/trivy-misconfig.yml@main

  sast:
    uses: toma-soft/github-actions/.github/workflows/semgrep.yml@main

  python:
    uses: toma-soft/github-actions/.github/workflows/python-ci.yml@main
    with:
      python-version: "3.12"
      coverage-source: "."
      coverage-threshold: 0

  container:
    uses: toma-soft/github-actions/.github/workflows/container-ci.yml@main
```

Python CI requires `requirements.txt`, `requirements-dev.txt`, Ruff, Pytest, pytest-cov and discoverable tests.

Set a meaningful coverage threshold as test coverage grows.

Container CI accepts configurable build context, Dockerfile, container port, health path and startup timeout.

### Dependency Governance

Create `.github/workflows/governance.yml`:

```yaml
name: Dependency Governance

on:
  workflow_dispatch:

  schedule:
    - cron: "15 3 * * 1"

  pull_request:
    branches: [main]
    paths:
      - "**/requirements*.txt"
      - "**/pyproject.toml"
      - "**/poetry.lock"
      - "**/uv.lock"
      - "**/.ort.yml"
      - ".github/workflows/governance.yml"

permissions:
  contents: read

jobs:
  governance:
    uses: toma-soft/github-actions/.github/workflows/ort-governance.yml@main
```

ORT runs independently of regular CI.

It produces dependency analysis and governance reports; the current implementation does not enforce a license compliance policy.

### Image Release

Create `.github/workflows/release.yml`:

```yaml
name: Image Release

on:
  push:
    branches: [main]

  workflow_dispatch:

permissions:
  contents: read

jobs:
  release:
    permissions:
      contents: read
      packages: write
      id-token: write

    uses: toma-soft/github-actions/.github/workflows/image-release.yml@main

    with:
      image-name: ghcr.io/toma-soft/ai-devsecops-agent
      image-tag: sha-${{ github.sha }}
      certificate-identity: https://github.com/toma-soft/github-actions/.github/workflows/image-release.yml@refs/heads/main
```

Adapt the image name to the consuming repository and grant the necessary GHCR package access.

Protect `main` with required CI checks.

The release workflow does not independently wait for a separate, concurrently running CI workflow.

## 7. Security Controls and Reports

| Component | Current blocking policy / result |
|---|---|
| Gitleaks | Detected secrets block execution |
| Trivy SCA | CRITICAL vulnerability gate |
| Trivy Misconfig | HIGH and CRITICAL misconfiguration gate |
| Semgrep | ERROR-severity finding gate |
| Python CI | Lint, formatting, tests and configured coverage threshold |
| Container image scan | CRITICAL vulnerability gate |
| Smoke test | Successful HTTP 2xx response required |
| SBOM | Lightweight structure and image identity checks |
| ORT | Dependency analysis and reporting, not a license policy gate |
| Release | Source validation, publication identity and signature verification |

The workflow suite produces Trivy JSON/SARIF reports, Semgrep JSON/SARIF reports, ORT analysis and HTML reports, JUnit and coverage XML reports, and CycloneDX SBOM artifacts.

Uploaded CI reports normally have a 14-day retention period.

Regular CI uses `contents: read`.

Container publication requires `packages: write`, and keyless signing requires `id-token: write`.

Release source validation restricts execution to main-branch push or manual events and the owner's registry namespace.

Cosign uses GitHub OIDC, Fulcio and Rekor. Verification checks the expected workflow identity, issuer, source repository and source ref.

Consumers must independently establish trusted release policies and verify signatures before deployment.

## 8. Repository Validation

The shared repository tests its components through dedicated caller workflows:

| Workflow | Purpose |
|---|---|
| `ci.yml` | Source security, Python fixture and container validation |
| `governance.yml` | Dependency governance on selected changes or schedule |
| `ghcr-publish-test.yml` | Manual integration test for container publication and signing |

The publication test uses:

`ghcr.io/toma-soft/ci-test-image`

Each test execution uses a unique image tag.

This package is a test fixture, not an application release.

### Repository Structure

```text
github-actions/
├── .github/
│   ├── actions/
│   │   ├── docker-build/
│   │   ├── trivy-image-scan/
│   │   ├── container-smoke-test/
│   │   ├── sbom-generation/
│   │   ├── ghcr-publish/
│   │   └── cosign-signing/
│   └── workflows/
│       ├── ci.yml
│       ├── governance.yml
│       ├── gitleaks.yml
│       ├── trivy-sca.yml
│       ├── trivy-misconfig.yml
│       ├── semgrep.yml
│       ├── ort-governance.yml
│       ├── python-ci.yml
│       ├── container-ci.yml
│       ├── image-release.yml
│       └── ghcr-publish-test.yml
├── docs/
│   ├── actions/
│   └── workflows/
├── tests/
│   └── fixtures/
├── README.md
└── LICENSE
```

See the [technical documentation](docs/) for implementation details.

Cross-repository validation is a separate integration milestone; passing the shared repository's fixture checks does not establish that every consuming application works.

## 9. Versioning and Known Limitations

The repository is intended to provide versioned, reusable CI/CD components.

Use reviewed immutable commit references for stable consumers.

Changes should follow Conventional Commits and be validated through pull requests.

The current baseline intentionally leaves the following enhancements outside its scope:

- Full SHA pinning of all external actions and base images.
- Stronger isolation between build and privileged publication/signing jobs.
- Comprehensive negative and adversarial tests.
- Multi-platform container builds and validation (currently linux/amd64).
- Signed SBOM and build provenance attestations.
- Full CycloneDX schema validation and license policy enforcement.
- Long-term release SBOM storage and automated registry cleanup.
- Deployment-time admission control and automated GitOps updates.

A passing pipeline is evidence of the implemented checks, not a guarantee of security, complete dependency discovery or production readiness.

Failed post-publication verification does not automatically remove an already published image.

## 11. Disclaimer

This software is provided on an "AS IS" basis,
without warranties or guarantees of any kind,
subject to the terms of the Apache License 2.0.

Users are responsible for evaluating, testing,
configuring and validating the software before
using it in their environments.

Successful execution of security checks does not
guarantee the absence of vulnerabilities,
misconfigurations or other security risks.

Production use requires independent security
assessment and appropriate operational controls.

No service-level agreement (SLA), commercial
support or maintenance commitment is provided
unless explicitly agreed in writing.

See the LICENSE file for the applicable terms
and limitations of liability.

## 12. License and Maintenance

Distributed under the [Apache License 2.0](LICENSE).

Maintained by **TOMA Software**.

- [GitHub organization](https://github.com/toma-soft)
- [TOMA Software](https://tomasoftware.com)

---

**Secure software delivery through reusable, transparent and maintainable automation.**
