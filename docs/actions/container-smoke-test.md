# Container Smoke Test – Composite Action

## 1. Overview

The Container Smoke Test composite action provides
centralized runtime validation of locally built
container images.

Its primary responsibility is to verify that an
application starts successfully and responds to
HTTP health check requests.

The action complements container image building
and vulnerability scanning.

It is maintained as a reusable CI/CD component by
TOMA Software.

## 2. Action Location

`.github/actions/container-smoke-test/action.yml`

## 3. Composite Action Architecture

The action executes within the same GitHub Actions
job as the Docker Build and Trivy Image Scan actions.

All components operate on the same local container
image without requiring registry publication.

```mermaid
flowchart TD
    CALLER[Caller Workflow]

    subgraph JOB["GitHub Actions Job"]
        BUILD[Docker Build Action]
        SCAN[Trivy Image Scan Action]
        SMOKE[Container Smoke Test Action]

        ENGINE[(Local Docker Engine)]

        BUILD --> ENGINE
        ENGINE --> SCAN
        ENGINE --> SMOKE

        BUILD --> SCAN
        SCAN --> SMOKE
    end

    CALLER --> BUILD

    SMOKE --> RESULT{Runtime Validation Passed?}

    RESULT -->|Yes| CONTINUE[Continue Validation]
    RESULT -->|No| FAIL[Pipeline Blocked]

    style BUILD fill:#1d4ed8,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style SMOKE fill:#1d4ed8,color:#fff
    style ENGINE fill:#6d28d9,color:#fff
    style RESULT fill:#92400e,color:#fff
    style CONTINUE fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

The action does not build, scan or publish
container images.

## 4. Smoke Testing Scope

A smoke test provides basic runtime validation
of an application.

It verifies that the application can start and
provide a successful response through a defined
HTTP health check endpoint.

| Validation | Supported |
|------------|-----------|
| Local image availability | Yes |
| Container startup | Yes |
| Container running state | Yes |
| HTTP endpoint availability | Yes |
| HTTP response status validation | Yes |
| Startup timeout | Yes |
| Failure diagnostics | Yes |
| Container cleanup | Yes |
| Business logic validation | No |
| Full integration testing | No |
| Performance testing | No |

A successful smoke test does not guarantee
complete application correctness.

## 5. Action Components

| Component | Responsibility |
|-----------|----------------|
| GitHub Actions | Execution orchestration |
| Docker Engine | Container runtime |
| Docker CLI | Container lifecycle management |
| Bash | Validation and cleanup logic |
| curl | HTTP health check requests |
| EXIT trap | Automatic cleanup |
| Health endpoint | Application availability signal |

## 6. Input Parameters

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| image-id | Yes | None | Local container image identifier |
| container-port | No | 8080 | Internal application HTTP port |
| health-path | No | /health | Application health endpoint |
| startup-timeout | No | 60 | Startup retry window in seconds |

### 6.1. Container Image Identifier

```yaml
image-id: ${{ steps.build.outputs.image-id }}
```

The image must be available in the local
Docker Engine.

The action expects the image identifier
produced by the Docker Build action.

### 6.2. Container Port

```yaml
container-port: "8080"
```

Defines the internal HTTP port exposed by
the application.

The application must listen on an interface
accessible through Docker port forwarding.

### 6.3. Health Endpoint

```yaml
health-path: "/health"
```

Defines the HTTP endpoint used for runtime
availability validation.

Successful HTTP responses must use a
status code in the 2xx range.

The current implementation does not validate
the response body.

### 6.4. Startup Timeout

```yaml
startup-timeout: "60"
```

Defines the approximate maximum retry window
allowed for application startup.

Individual HTTP requests are additionally
limited by their own request timeout.

Docker startup and cleanup operations are
outside the health check retry window.

## 7. Container Image Identity

The action validates the existing image
rather than building a new image.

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

The same local image identifier should be
used throughout the artifact validation
process.

The local image ID must not be confused
with a registry manifest digest.

## 8. Input Validation

The action verifies the availability of
the requested image.

```bash
docker image inspect -- "$IMAGE_ID" > /dev/null
```

The action additionally validates:

- Container port syntax and range.
- Positive startup timeout.
- Health endpoint path prefix.

Caller-controlled inputs are passed through
environment variables and quoted during
shell execution.

Invalid inputs cause action failure.

## 9. Container Startup

The application container is started using
the existing local image.

```bash
docker run -d \
  --pull never \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,nodev,size=64m \
  --publish "127.0.0.1::${CONTAINER_PORT}" \
  "$IMAGE_ID"
```

The action does not override the image
entrypoint or default command.

This allows validation of the startup
behavior defined by the container image.

The resulting container identifier is
stored for lifecycle management.

## 10. Dynamic Port Allocation

The action does not require a fixed
host port.

```bash
--publish "127.0.0.1::${CONTAINER_PORT}"
```

Docker dynamically allocates a host port
and forwards incoming connections to
the application container port.

The assigned port is obtained using:

```bash
docker port "$CONTAINER_ID" \
  "${CONTAINER_PORT}/tcp"
```

### 10.1. Network Architecture

```mermaid
flowchart TD
    subgraph HOST["GitHub-hosted Runner"]
        CURL[HTTP Health Check]

        LOOPBACK["127.0.0.1:Dynamic Port"]

        subgraph CONTAINER["Application Container"]
            PORT[Container HTTP Port]
            HEALTH[Health Endpoint]

            PORT --> HEALTH
        end

        CURL --> LOOPBACK
        LOOPBACK --> PORT
    end

    style CURL fill:#1d4ed8,color:#fff
    style LOOPBACK fill:#6d28d9,color:#fff
    style HEALTH fill:#166534,color:#fff
```

Binding the published port to loopback
limits its normal accessibility to the
Docker host.

This does not prevent outbound network
communication from the application container.

## 11. HTTP Health Check

The action constructs the health check URL
using the dynamically allocated host port.

```bash
HEALTH_URL="http://127.0.0.1:${HOST_PORT}${HEALTH_PATH}"
```

HTTP requests are performed using curl.

```bash
curl --silent \
  --output /dev/null \
  --write-out '%{http_code}' \
  --noproxy '*' \
  --max-time 2 \
  -- "$HEALTH_URL"
```

The response body is discarded.

Only successful HTTP status codes within
the 2xx range satisfy the health check.

Redirect responses are not considered
successful health checks.

## 12. Startup Retry Mechanism

Applications may require time to initialize
before accepting HTTP requests.

The action therefore retries health checks
within a configurable startup window.

### 12.1. Retry Architecture

```mermaid
flowchart TD
    START[Start Container]

    START --> DEADLINE[Initialize Deadline]

    DEADLINE --> RUNNING{Container Running?}

    RUNNING -->|No| FAIL[Smoke Test Failed]
    RUNNING -->|Yes| HTTP[HTTP Health Check]

    HTTP --> STATUS{HTTP 2xx?}

    STATUS -->|Yes| PASS[Smoke Test Passed]
    STATUS -->|No| TIME{Retry Window Available?}

    TIME -->|Yes| WAIT[Wait 2 Seconds]
    WAIT --> RUNNING

    TIME -->|No| FAIL

    style HTTP fill:#1d4ed8,color:#fff
    style RUNNING fill:#92400e,color:#fff
    style STATUS fill:#92400e,color:#fff
    style TIME fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

Each retry checks whether the application
container is still running.

If the container stops unexpectedly,
the action fails without waiting for
the entire startup timeout.

### 12.2. Retry Configuration

| Parameter | Value |
|-----------|-------|
| Default startup timeout | 60 seconds |
| HTTP request timeout | 2 seconds |
| Retry interval | 2 seconds |
| Successful HTTP status | 2xx |

The retry window is not a strict
wall-clock execution limit.

The parent workflow additionally controls
the overall job timeout.

## 13. Runtime Security Hardening

The action starts the application container
with restricted runtime privileges.

### 13.1. Local Image Enforcement

```bash
--pull never
```

Prevents Docker from automatically pulling
an image from an external registry.

The requested artifact must already exist
in the local Docker Engine.

### 13.2. Linux Capabilities

```bash
--cap-drop ALL
```

Removes default Linux capabilities from
the application container.

Applications requiring additional capabilities
are outside the scope of the initial
implementation.

### 13.3. Privilege Escalation Prevention

```bash
--security-opt no-new-privileges
```

Prevents container processes from acquiring
additional privileges through executable files.

### 13.4. Read-Only Root Filesystem

```bash
--read-only
```

Mounts the application container root
filesystem in read-only mode.

The application must be compatible with
restricted filesystem writes.

This configuration does not make every
possible container mount read-only.

### 13.5. Temporary Storage

```bash
--tmpfs /tmp:rw,noexec,nosuid,nodev,size=64m
```

Provides a restricted writable temporary
filesystem.

| Option | Responsibility |
|--------|----------------|
| rw | Allow temporary file writes |
| noexec | Prevent direct executable file execution |
| nosuid | Ignore set-user-ID and set-group-ID bits |
| nodev | Prevent device file interpretation |
| size=64m | Limit temporary filesystem size |

The noexec option does not prevent every
possible form of code execution.

### 13.6. Runtime User

The action does not override the user
defined by the container image.

Application images should define a
dedicated non-root runtime user.

Explicit non-root policy enforcement is
outside the scope of this action.

### 13.7. Security Controls

| Security Control | Implementation |
|------------------|----------------|
| Registry pull prevention | --pull never |
| Capability restriction | --cap-drop ALL |
| Privilege escalation | no-new-privileges |
| Root filesystem protection | --read-only |
| Temporary storage | Restricted tmpfs |
| Published port exposure | Loopback binding |
| Docker socket | Not mounted |
| Explicit host directory mounts | None |
| Runtime user | Inherited from image |

### 13.8. Runtime Trust Boundaries

```mermaid
flowchart TD
    subgraph RUNNER["GitHub-hosted Runner"]
        HEALTH[HTTP Health Check]

        subgraph CONTAINER["Restricted Application Container"]
            APP[Application Process]
            ROOT[Read-Only Root Filesystem]
            TMP[Restricted Temporary Storage]

            APP --> ROOT
            APP --> TMP
        end

        HEALTH -->|Loopback Port Forwarding| APP
    end

    APP -.-> NETWORK[External Network]

    style APP fill:#1d4ed8,color:#fff
    style ROOT fill:#6d28d9,color:#fff
    style TMP fill:#6d28d9,color:#fff
    style NETWORK fill:#92400e,color:#fff
```

The container may retain outbound network
access through its Docker network.

Container isolation does not guarantee
protection against every malicious
application behavior.

## 14. Runtime Security Compatibility

The action validates application startup
under the selected runtime restrictions.

This provides early feedback on whether
the application is compatible with a
hardened container execution environment.

Examples of detected compatibility issues
may include:

- Application writes to read-only directories.
- Startup requiring unnecessary capabilities.
- Invalid default application command.
- Incorrect application port configuration.
- Unexpected process termination.
- Application initialization failures.

The action does not establish full
compatibility with Kubernetes security
policies or production deployment settings.

## 15. Automatic Container Cleanup

The action registers a Bash EXIT trap.

```bash
trap cleanup EXIT
```

The cleanup function is executed when
the shell exits normally or due to
a handled execution failure.

The function preserves the original
smoke test execution result.

### 15.1. Successful Execution

Following a successful health check,
the temporary application container
is removed.

```bash
docker rm -f "$CONTAINER_ID"
```

### 15.2. Failed Execution

When the smoke test fails, the cleanup
function attempts to retrieve the
application container logs.

```bash
docker logs --tail 100 "$CONTAINER_ID"
```

The container is subsequently removed.

### 15.3. Cleanup Architecture

```mermaid
flowchart TD
    TEST[Container Smoke Test]

    TEST --> RESULT{Execution Result}

    RESULT -->|Success| EXIT0[Exit Code 0]
    RESULT -->|Failure| EXIT1[Non-Zero Exit Code]

    EXIT0 --> TRAP[EXIT Trap]
    EXIT1 --> TRAP

    TRAP --> STATUS{Failed Execution?}

    STATUS -->|Yes| LOGS[Collect Container Logs]
    STATUS -->|No| REMOVE[Remove Container]

    LOGS --> REMOVE

    style TRAP fill:#6d28d9,color:#fff
    style STATUS fill:#92400e,color:#fff
    style EXIT0 fill:#166534,color:#fff
    style EXIT1 fill:#991b1b,color:#fff
```

Cleanup operations are best-effort.

Unexpected runner termination, forced
process termination or Docker Engine
failures may prevent successful cleanup.

## 16. Smoke Test Quality Gate

The action provides a runtime availability
quality gate.

| Execution Result | Action Status |
|------------------|---------------|
| Application responds with HTTP 2xx | SUCCESS |
| Local image unavailable | FAILURE |
| Invalid action input | FAILURE |
| Container startup failure | FAILURE |
| Unexpected container termination | FAILURE |
| Health endpoint unavailable | FAILURE after retry window |
| Persistent non-2xx response | FAILURE after retry window |
| Startup retry window exceeded | FAILURE |

The workflow does not use continue-on-error
for application validation.

Diagnostic and cleanup operations use
best-effort error handling to preserve
the original validation result.

## 17. Execution Lifecycle

```mermaid
sequenceDiagram
    participant CI as Caller Job
    participant DE as Docker Engine
    participant APP as Application Container
    participant CURL as HTTP Client

    CI->>DE: Verify local image ID

    DE-->>CI: Image available

    CI->>DE: Start restricted container

    DE->>APP: Execute image command
    DE-->>CI: Container identifier

    CI->>DE: Retrieve allocated host port

    loop Until healthy or startup timeout
        CI->>DE: Check container running state
        CI->>CURL: Execute HTTP health check
        CURL->>APP: GET /health
        APP-->>CURL: HTTP response
        CURL-->>CI: Response status
    end

    alt Application healthy
        CI->>CI: Smoke test passed
    else Application unavailable
        CI->>DE: Retrieve container logs
        CI->>CI: Smoke test failed
    end

    CI->>DE: Remove temporary container
```

The diagram represents the expected
container validation lifecycle.

## 18. Action Usage

### 18.1. Local Repository Usage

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
      container-port: "8080"
      health-path: "/health"
      startup-timeout: "60"
```

All composite actions operate within the
same GitHub Actions job.

### 18.2. Cross-Repository Usage

```yaml
- name: Run container smoke test
  uses: toma-soft/github-actions/.github/actions/container-smoke-test@v1.0.0
  with:
    image-id: ${{ steps.build.outputs.image-id }}
    container-port: "8080"
    health-path: "/health"
    startup-timeout: "60"
```

The release reference is illustrative.

Production consumers should use a verified
release reference, preferably a full
commit SHA.

## 19. Composite Action Testing

The shared GitHub Actions repository
provides a dedicated application fixture
for container runtime validation.

### 19.1. Fixture Location

```text
tests/fixtures/container-smoke-test/
├── Dockerfile
└── app.py
```

### 19.2. Test Application

The test application uses the Python
standard library HTTP server.

It exposes the following endpoint:

```text
GET /health
```

Expected response:

```json
{
  "status": "healthy"
}
```

The expected HTTP response status is 200.

The application does not require external
Python packages.

It is intended exclusively for CI
integration testing.

### 19.3. Fixture Container

The fixture uses a Python slim base image
and a dedicated non-root runtime user.

The container exposes port 8080 and
defines a Docker health check.

The composite action performs its own
HTTP check independently of Docker's
internal health status.

### 19.4. Validation Architecture

```mermaid
flowchart TD
    CI[Central CI Workflow]

    FIXTURE[HTTP Test Application] --> BUILD

    CI --> BUILD[Docker Build Action]

    BUILD --> ID[Local Image ID]

    ID --> SCAN[Trivy Image Scan]

    SCAN --> SMOKE[Container Smoke Test]

    SMOKE --> GATE{HTTP Health Check Passed?}

    GATE -->|Yes| PASS[Integration Check Passed]
    GATE -->|No| FAIL[Integration Check Failed]

    style FIXTURE fill:#6d28d9,color:#fff
    style ID fill:#6d28d9,color:#fff
    style BUILD fill:#1d4ed8,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style SMOKE fill:#1d4ed8,color:#fff
    style GATE fill:#92400e,color:#fff
    style PASS fill:#166534,color:#fff
    style FAIL fill:#991b1b,color:#fff
```

### 19.5. Validation Scenarios

| Scenario | Expected Result |
|----------|-----------------|
| Healthy HTTP application | PASS |
| Missing local image | FAIL |
| Invalid container port | FAIL |
| Application startup failure | FAIL |
| Incorrect health endpoint | FAIL |
| Persistent HTTP 500 response | FAIL |
| Application startup timeout | FAIL |
| Application incompatible with read-only filesystem | FAIL if startup or availability is affected |

Negative scenarios must be validated
separately before considering the
action fully verified.

## 20. Container Validation within the DevSecOps Architecture

Container smoke testing complements
static source code analysis and container
image vulnerability scanning.

```mermaid
flowchart TD
    SOURCE[Application Source Code]

    SOURCE --> CI[Source Security and Application CI]

    CI --> BUILD[Docker Build Action]

    BUILD --> IMAGE[Local Container Image]

    IMAGE --> SCAN[Trivy Image Scan]

    SCAN --> SECURITY{Image Security Passed?}

    SECURITY -->|No| BLOCK[Publication Blocked]
    SECURITY -->|Yes| SMOKE[Container Smoke Test]

    SMOKE --> RUNTIME{Runtime Validation Passed?}

    RUNTIME -->|No| BLOCK
    RUNTIME -->|Yes| SBOM[SBOM Generation]

    SBOM --> PUBLISH[Registry Publication]

    PUBLISH --> SIGN[Artifact Signing]

    style BUILD fill:#1d4ed8,color:#fff
    style IMAGE fill:#6d28d9,color:#fff
    style SCAN fill:#1d4ed8,color:#fff
    style SMOKE fill:#1d4ed8,color:#fff
    style SECURITY fill:#92400e,color:#fff
    style RUNTIME fill:#92400e,color:#fff
    style BLOCK fill:#991b1b,color:#fff
    style SIGN fill:#166534,color:#fff
```

The container image should not be rebuilt
between validation and publication.

The current action does not implement
SBOM generation, publication or signing.

## 21. Limitations

- Only HTTP-based health checks are supported.
- HTTPS health checks are not implemented.
- HTTP response bodies are not validated.
- Docker internal health status is not evaluated.
- Runtime user identity is not explicitly enforced.
- Additional container environment variables are
  not exposed as action inputs.
- External application dependencies are not
  automatically provisioned.
- Container outbound network access is not disabled.
- Application CPU and memory limits are not
  explicitly configured.
- Applications must support the configured
  runtime security restrictions.
- Startup retry timing is approximate.
- Container cleanup is best-effort.
- Failure logs may contain sensitive
  application information.
- Base image digest pinning is not implemented
  in the current test fixture.
- The smoke test does not validate long-term
  application stability.
- A successful health check does not guarantee
  complete application correctness.

Smoke testing must be combined with automated
application tests, vulnerability scanning
and production runtime security controls.

## 22. Design Principles

| Principle | Description |
|-----------|-------------|
| Single Responsibility | Basic application runtime validation |
| Separation of Concerns | Independent build, scan and runtime testing |
| DRY | Centralized smoke test implementation |
| Reusability | Cross-repository composite action |
| Build Once | Validate the existing local image |
| Artifact Identity | Use a consistent local image identifier |
| Least Privilege | Restricted container runtime configuration |
| Fail Closed | Runtime validation failures stop execution |
| Resource Cleanup | Remove temporary application containers |
| Defense in Depth | Complement static security validation |
| Testability | Dedicated HTTP application fixture |
| Documentation as Code | Version-controlled documentation |

## 23. References

- [Docker Container Run](https://docs.docker.com/reference/cli/docker/container/run/)
- [Docker Container Port](https://docs.docker.com/reference/cli/docker/container/port/)
- [Docker Port Publishing](https://docs.docker.com/engine/network/port-publishing/)
- [Docker Security](https://docs.docker.com/engine/security/)
- [GitHub Composite Actions](https://docs.github.com/en/actions/tutorials/create-actions/create-a-composite-action)
- [Python HTTP Server](https://docs.python.org/3/library/http.server.html)
- [curl Documentation](https://curl.se/docs/manpage.html)

---

Maintained by **TOMA Software**.
