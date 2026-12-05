---
'@cloudflare/containers': patch
---

Fix `containerFetch` throwing when the container answers with a 204, 205 or 304 and an empty body stream.
