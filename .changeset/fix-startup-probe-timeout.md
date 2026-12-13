---
'@cloudflare/containers': patch
---

Fix a hang in `startAndWaitForPorts` when the initial health check times out while the container is running. Startup now continues to port readiness checks instead of waiting for the container to exit.
