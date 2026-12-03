# Gitleaks – Secret Detection

## 1. Overview

The Gitleaks workflow is a reusable security workflow responsible
for detecting hardcoded secrets and sensitive credentials
in Git repositories.

It provides a centralized Secret Detection mechanism that can
be consumed by multiple repositories within the TOMA Software
organization.

The workflow is designed to prevent accidental exposure of:

- API keys
- Access tokens
- Passwords
- Private keys
- Cloud provider credentials
- Database credentials
- Other sensitive information

## 2. Workflow Location

`.github/workflows/gitleaks.yml`

## 3. Workflow Trigger

The workflow uses the `workflow_call` trigger.

```yaml
on:
  workflow_call:
```

It does not define independent push or pull request triggers.

The caller workflow is responsible for determining when
the secret scanning process should be executed.

## 4. Architecture

```mermaid
flowchart TD
    CALLER[Caller Workflow]

    CALLER --> GITLEAKS[Reusable Gitleaks Workflow]

    GITLEAKS --> CHECKOUT[Checkout Repository]

    CHECKOUT --> HISTORY[Full Git History]

    HISTORY --> CONTAINER[Isolated Gitleaks Container]

    CONTAINER --> SCAN[Secret Detection]

    SCAN --> RESULT{Scan Result}

    RESULT -->|No secrets detected| PASS[Security Gate Passed]

    RESULT -->|Secrets detected| FAIL[Security Gate Failed]

    RESULT -->|Execution error| ERROR[Workflow Failed]
```

The workflow executes Gitleaks inside a dedicated Docker
container with restricted runtime privileges.

The repository is mounted into the container in read-only mode.

## 5. Workflow Components

| Component | Responsibility |
|-----------|----------------|
| GitHub Actions | Workflow orchestration |
| GitHub-hosted runner | Workflow execution environment |
| actions/checkout | Repository and Git history retrieval |
| Docker | Containerized scanner execution |
| Gitleaks | Secret detection |
| Security Gate | Pipeline failure propagation |

## 6. Repository Checkout

```yaml
- name: Checkout repository
  uses: actions/checkout@v7
  with:
    fetch-depth: 0
    persist-credentials: false
```

### fetch-depth

Setting `fetch-depth: 0` retrieves the complete Git history
for the available branches and tags.

This allows Gitleaks to detect secrets committed in the past,
including secrets that may have been removed from the current
version of the source code.

### persist-credentials

Setting `persist-credentials: false` prevents checkout
credentials from being persisted for subsequent workflow steps.

The secret scanning process does not require authenticated
Git operations after the repository has been checked out.

## 7. Gitleaks Container Image

The workflow uses a versioned Gitleaks container image.

```text
ghcr.io/gitleaks/gitleaks:v8.30.1
```

The image is additionally pinned using its SHA256 digest.

Digest pinning ensures that the workflow references a specific
container image rather than relying exclusively on a mutable tag.

### Benefits

- Improved build reproducibility
- Controlled scanner upgrades
- Reduced software supply chain risk
- Protection against unexpected image tag changes
- Predictable scanner behavior

Container image updates must be introduced deliberately
and validated before release.

## 8. Container Security Hardening

The Gitleaks container is executed with restricted runtime
permissions.

### 8.1. Network Isolation

```bash
--network none
```

Disables external network connectivity for the running container.

The scanning process requires access to the local repository
but does not require external network communication.

The container image itself must be available locally or
downloaded by Docker before container execution.

### 8.2. Linux Capabilities

```bash
--cap-drop ALL
```

Removes all default Linux capabilities from the container.

The secret scanning process does not require additional
privileged operating system capabilities.

### 8.3. Privilege Escalation Prevention

```bash
--security-opt no-new-privileges
```

Prevents container processes from acquiring additional
privileges through executable files.

### 8.4. Read-Only Repository Mount

```bash
-v "${GITHUB_WORKSPACE}:/repo:ro"
```

Mounts the checked-out repository into the container
in read-only mode.

Gitleaks can inspect repository files and Git history
without modifying the source code.

This restriction applies to the repository mount,
not to the entire container filesystem.

### 8.5. Automatic Container Cleanup

```bash
--rm
```

Automatically removes the container after execution.

This prevents unnecessary containers from remaining
on the runner.

### 8.6. Security Hardening Summary

| Security Control | Configuration | Purpose |
|------------------|---------------|---------|
| Network Isolation | `--network none` | Restrict container network access |
| Capability Restriction | `--cap-drop ALL` | Remove unnecessary Linux capabilities |
| Privilege Escalation | `no-new-privileges` | Prevent acquisition of additional privileges |
| Repository Protection | Read-only mount | Prevent repository modifications |
| Container Cleanup | `--rm` | Remove container after execution |
| Image Integrity | SHA256 digest | Reference a specific scanner image |
| Credential Protection | `persist-credentials: false` | Avoid persistent checkout credentials |

## 9. Gitleaks Configuration

The scanner is executed using the following command:

```bash
gitleaks git /repo --redact --verbose --exit-code 1
```

| Parameter | Description |
|-----------|-------------|
| `git` | Scan Git repository history |
| `/repo` | Repository location inside the container |
| `--redact` | Redact detected secret values from output |
| `--verbose` | Enable detailed scanning output |
| `--exit-code 1` | Return exit code 1 when leaks are detected |

The workflow does not explicitly provide a custom Gitleaks
configuration file.

The effective scanning rules depend on the Gitleaks defaults
and its configuration discovery behavior.

## 10. Permissions

The workflow follows the principle of least privilege.

```yaml
permissions:
  contents: read
```

The workflow does not require:

- Repository write permissions
- Package registry write permissions
- Security event write permissions
- OIDC token permissions
- Additional repository secrets

## 11. Execution Timeout

```yaml
timeout-minutes: 10
```

The workflow defines a maximum job execution time
of 10 minutes.

This prevents unexpectedly long executions from consuming
runner resources indefinitely.

## 12. Security Quality Gate

Gitleaks acts as a blocking Security Quality Gate.

| Scan Result | Workflow Status |
|-------------|-----------------|
| No secrets detected | SUCCESS |
| Secrets detected | FAILURE |
| Scanner execution error | FAILURE |
| Execution timeout | FAILURE |

The workflow does not use `continue-on-error`.

A failed secret scan propagates its failure status
to the caller workflow.

To prevent merging insecure changes, the corresponding
status check must additionally be configured as required
in the consuming repository.

## 13. Workflow Usage

### 13.1. Local Repository Usage

The reusable workflow can be called from another workflow
within the same repository.

```yaml
jobs:
  secrets:
    uses: ./.github/workflows/gitleaks.yml
```

The caller and reusable workflow are resolved from
the same commit.

### 13.2. Cross-Repository Usage

Other repositories can consume the centralized workflow.

```yaml
name: Secret Detection

on:
  pull_request:
    branches: [main]

  push:
    branches: [main]

permissions:
  contents: read

jobs:
  secrets:
    uses: toma-soft/github-actions/.github/workflows/gitleaks.yml@v1.0.0
```

The version reference above is an illustrative release tag.

For production usage, reusable workflows should preferably
be pinned to a verified full commit SHA.

## 14. Limitations

Secret Detection is an important security control,
but it does not guarantee that a repository is free
from sensitive information.

The current implementation has the following limitations:

- Detection depends on the available scanning rules.
- Custom or previously unknown secret formats may not be detected.
- Uncommitted local files are not included in Git history scanning.
- Unreachable or unavailable Git history may not be scanned.
- The scanner does not automatically revoke exposed credentials.
- No dedicated JSON or SARIF report artifact is generated.

If an exposed credential is detected, it must be considered
potentially compromised and rotated or revoked.

Removing the credential from Git history alone is insufficient.

## 15. Design Principles

| Principle | Description |
|-----------|-------------|
| Single Responsibility | The workflow performs Secret Detection only. |
| DRY | Secret scanning logic is maintained centrally. |
| Reusability | Multiple repositories can consume the workflow. |
| Least Privilege | Only necessary permissions are granted. |
| Fail Closed | Scanner failures prevent successful validation. |
| Defense in Depth | Multiple container security controls are applied. |
| Reproducibility | The scanner image is pinned by digest. |
| Separation of Concerns | Workflow triggers are defined by the caller. |

## 16. References

- [Gitleaks – Official Repository](https://github.com/gitleaks/gitleaks)
- [GitHub Actions – Reusing Workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
- [GitHub Actions – Checkout](https://github.com/actions/checkout)
- [Docker – Runtime Privilege and Linux Capabilities](https://docs.docker.com/engine/containers/run/#runtime-privilege-and-linux-capabilities)
- [Docker – Bind Mounts](https://docs.docker.com/engine/storage/bind-mounts/)

---

Maintained by **TOMA Software**.
