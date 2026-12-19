# Local toolchain audit

**Goal** — distinguish an installed command from a reachable service. Run these checks in a terminal on your own Mac. No cloud account, installation or administrator access is required.

## 1. Inventory the clients

Run each line separately. A missing command is a useful finding. Continue with the next line.

```sh
git --version
python3 --version
docker --version
docker compose version
kubectl version --client
```

The last command checks only the Kubernetes client. It tells you nothing about a cluster's availability.

## 2. Check the Docker destination

```sh
printenv DOCKER_HOST
printenv DOCKER_CONTEXT
docker context show
docker context inspect --format '{{.Endpoints.docker.Host}}'
```

Inspect the output privately. If Docker is missing, an override is set, or the endpoint is unfamiliar, skip the engine check and record why. For this lab, continue only with a known local Unix socket such as `unix:///var/run/docker.sock`.

## 3. Compare client and engine

```sh
docker version
```

A Client section confirms the CLI runs. A Server section with a version confirms the engine answered. If only the client responds, check that the local runtime is running and the context points at its socket. Avoid changing socket permissions to bypass an error.

## 4. Record the result

Copy this table into your issue or pull request. Use versions and short observations only. Omit raw terminal transcripts, usernames, hostnames and socket paths.

| Check | Version or status | Next action |
| --- | --- | --- |
| Git | | |
| Python | | |
| Docker CLI | | |
| Docker engine | | |
| Compose | | |
| kubectl client | | |

Finish with one sentence explaining why a working Docker CLI can coexist with an unreachable engine.
