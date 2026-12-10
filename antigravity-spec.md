# Antigravity specification

Antigravity-specific execution rules for `jeffrey-product-ops-skill`.

## Network & remote read-back

- `run_command` runs without network access in Standard Sandbox Mode (`BypassSandbox: false`). Commands performing SSH, release uploads, feed manifest fetches, or reading `local.md` targets outside the workspace require `BypassSandbox: true`.
- On Windows PowerShell 5.1, use `;` instead of `&&`/`||`.
