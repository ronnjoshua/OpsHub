# Local DevOps toolchain audit

[Issue #2](https://github.com/ronnjoshua/OpsHub/issues/2) · [Repeat the audit](runbooks/local-audit.md)

All five client tools responded, and the local Docker engine answered a read-only request. No installations or configuration changes were needed.

| Check | Command | Observed result | What it establishes |
| --- | --- | --- | --- |
| Git | `git --version` | 2.50.1 | The shell can run Git. |
| Python | `python3 --version` | 3.14.7 | The Python 3 interpreter is available. |
| Docker CLI | `docker --version` | 29.7.2 | The client runs independently of the engine. |
| Compose | `docker compose version` | 5.4.0 | The Docker CLI can load Compose. |
| kubectl | `kubectl version --client` | 1.35.0, Kustomize 5.7.1 | The client is available. Cluster access was outside this check. |
| Docker engine | `docker version` | Server 29.7.2, Docker Desktop 4.88.1 | The local engine responded to an API request. |

## Check the destination before connecting

1. `printenv DOCKER_HOST` and `printenv DOCKER_CONTEXT` each returned no output and exit code 1. Neither variable was set.
2. `docker context show` reported `desktop-linux` as the active context.
3. `docker context inspect --format '{{.Endpoints.docker.Host}}'` confirmed a local Unix socket before the engine check.

## Troubleshooting a permission error

The first `docker version` attempt printed client details and failed with a socket permission error in a restricted sandbox. The same read-only command outside that sandbox returned both Client and Server sections with exit code 0. The client used macOS on ARM64 and the engine used Linux on ARM64.

The CLI can print its own version without opening the socket. Reading the engine version requires permission to connect. If this recurs, check the selected endpoint and the caller's access before restarting Docker or changing permissions.

## Next action

Prepare the [isolated Ubuntu and SSH lab](https://github.com/ronnjoshua/OpsHub/issues/3). Container startup and Kubernetes cluster connectivity remain untested.
