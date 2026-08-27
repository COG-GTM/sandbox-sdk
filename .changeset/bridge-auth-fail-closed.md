---
'@cloudflare/sandbox': patch
---

Bridge authentication now fails closed. Previously, deploying the bridge without
`SANDBOX_API_KEY` skipped authentication entirely and served every `/v1` route —
including command execution and file access — to anonymous callers. Those routes
now return `503 auth_not_configured` until the secret is set. To run without a
token locally, set `ALLOW_UNAUTHENTICATED="true"` in `.dev.vars`.
