# Health service

The first planned service will expose `GET /healthz`. A healthy process should return HTTP 200 and `{"status":"ok"}`. This check will establish that the process can answer requests. Dependency readiness belongs in a separate check.

Keep application code, tests and the Dockerfile together here. No server is implemented yet.
