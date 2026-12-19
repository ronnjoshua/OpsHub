# OpsHub

OpsHub is a local DevOps lab for learning how to detect a service outage, diagnose it and verify recovery. The first exercise follows a request from a terminal to a running process.

**Current status** — The lab guide and project workflow are ready. The application and deployment pipeline are planned. No cloud account or paid service is required.

## Start here

Open [the toolchain audit](docs/runbooks/local-audit.md) and work through [issue #2](https://github.com/ronnjoshua/OpsHub/issues/2). The first question is whether a successful `docker --version` tells you the Docker engine is running.

## First milestones

| Lab | Evidence to collect |
| --- | --- |
| [#2 · Local audit](https://github.com/ronnjoshua/OpsHub/issues/2) | Separate client versions from engine availability |
| [#3 · Ubuntu and SSH](https://github.com/ronnjoshua/OpsHub/issues/3) | Verify key-based login as a non-root user |
| [#4 · HTTP networking](https://github.com/ronnjoshua/OpsHub/issues/4) | Explain why one port answers and another refuses a connection |
| [#5 · Health API](https://github.com/ronnjoshua/OpsHub/issues/5) | Test a healthy endpoint and observe a stopped process |
| [#6 · Container recovery](https://github.com/ronnjoshua/OpsHub/issues/6) | Recreate a container and verify the endpoint recovers |

Later labs will use Kubernetes for deployment, Prometheus and Grafana for monitoring, and Kafka for incident events. Each will include a failure exercise and a recovery procedure.

## Repository map

| Path | Purpose |
| --- | --- |
| [services/health](services/health/) | First API contract and planned tests |
| [deploy](deploy/) | Local Compose and Kubernetes deployment plans |
| [observability](observability/) | Monitoring goals and alert design |
| [scripts](scripts/) | Guidelines for reusable automation |
| [docs/runbooks](docs/runbooks/) | Step-by-step operational procedures |

See [Contributing](CONTRIBUTING.md) for the branch, commit and pull request workflow. Use synthetic examples and sanitized observations in this public repository.
