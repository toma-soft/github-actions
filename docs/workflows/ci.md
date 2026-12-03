# Continuous Integration (CI)

## 1. Overview

The CI workflow is responsible for orchestrating automated
validation and security checks within the shared GitHub Actions
repository.

It acts as a caller workflow that executes reusable workflows
defined in this repository.

The main objective is to ensure that the shared CI/CD components
are continuously validated before being released and consumed
by other repositories.

## 2. Workflow Location

`.github/workflows/ci.yml`

## 3. Workflow Triggers

| Trigger | Branch | Description |
|---------|--------|-------------|
| `pull_request` | `main` | Validates proposed changes before merging. |
| `push` | `main` | Validates changes merged into the main branch. |
| `workflow_dispatch` | Any selected branch | Allows manual workflow execution. |

## 4. Architecture

The CI workflow follows the separation of concerns principle.

It defines when validation processes are executed, while
reusable workflows implement the actual validation logic.

```mermaid
flowchart TD
    PR[Pull Request]
    PUSH[Push to main]
    MANUAL[Manual Execution]

    PR --> CI
    PUSH --> CI
    MANUAL --> CI

    CI[CI Caller Workflow]

    CI --> GITLEAKS[Reusable Gitleaks Workflow]

    GITLEAKS --> SCAN[Secret Detection]

    SCAN --> RESULT{Scan Result}

    RESULT -->|Passed| SUCCESS[Pipeline Passed]
    RESULT -->|Failed| FAILURE[Pipeline Failed]
```

## 5. Jobs

| Job | Reusable Workflow | Responsibility |
|-----|-------------------|----------------|
| `secrets` | `gitleaks.yml` | Detect secrets in the Git repository history. |

Additional validation jobs will be introduced incrementally
as new reusable workflows become available.

## 6. Permissions

The workflow follows the principle of least privilege.

```yaml
permissions:
  contents: read
```

The CI workflow does not require:

- Repository write permissions
- Package registry write permissions
- OIDC token permissions
- Additional repository secrets

## 7. Reusable Workflow Integration

The CI workflow invokes reusable workflows located within
the same repository.

```yaml
jobs:
  secrets:
    uses: ./.github/workflows/gitleaks.yml
```

Using a local workflow reference ensures that the reusable
workflow is executed from the same commit as the caller
workflow.

This allows changes to reusable workflows to be validated
before merging into the main branch.

## 8. Security Considerations

- Minimal GitHub token permissions.
- No explicit secret inheritance.
- No container image publication.
- No privileged deployment operations.
- Failed security checks propagate to the caller workflow.
- Validation of workflow changes through Pull Requests.

## 9. Design Principles

| Principle | Description |
|-----------|-------------|
| Single Responsibility | The CI workflow is responsible for orchestration. |
| Separation of Concerns | Validation logic is implemented in reusable workflows. |
| DRY | Common validation logic is maintained in one place. |
| Least Privilege | Only required permissions are granted. |
| Composability | Additional validation jobs can be introduced independently. |
| Maintainability | Workflow definitions remain short and focused. |

## 10. References

- [GitHub Actions](https://docs.github.com/en/actions)
- [Reusing Workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
- [Workflow Syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)

---

Maintained by **TOMA Software**.```
