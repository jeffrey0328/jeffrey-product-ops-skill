---
name: jeffrey-product-ops-skill
description: Load before publishing or packaging a release, switching or debugging an update channel, setting up a self-hosted update site, cloud server, DNS, TLS certificate or release storage; also when an update download stalls or spins. Covers release/deploy playbooks and machine-local cloud bindings.
---

# Product ops

Playbooks for shipping product releases and running the infrastructure they land on: update channels, self-hosted update sites, cloud servers, DNS, certificates, storage and uploads. Machine-local endpoints and credentials locations live in `local.md` (git-ignored); read it before any operation that touches the user's infrastructure.

## Route

| User intent | Read first |
|-------------|------------|
| Publish/package a release, choose or switch an update channel, debug an update that spins or fails | `references/release-channels.md` |
| General multi-surface release norms; which platform owns which release script | `references/release-flow.md` |
| Set up or change a self-hosted update site, cloud server, DNS record, TLS certificate, upload path or release storage | `references/cloud-site.md` |
| A release download stalls, resets, or crawls; proxy questions about the product's network paths | `references/proxy-and-network.md` |
| Apply, extend or replace a release-host access token; an update check failing authentication | `references/token-lifecycle.md` |
| Where a machine-local value lives, adding a server/domain/key binding, privacy of committed content | `references/local-bindings.md` |
| After a run taught something new (evolving kind): record or distil it | `references/update-loop.md`, then `memory/pitfalls.md` |
| Worked end-to-end case to copy | `examples/case-index.md` |

## Layers

| Layer | Path | Role |
|-------|------|------|
| 1 Index | this file | routing only |
| 2 Content | `references/` | playbooks, bindings rules, update loop, cross-reference record |
| 3 Cases | `examples/` | worked cases |

## Always

- Read `local.md` before operating on the user's servers, domains, feeds or keys; when a binding is missing, add it there (and to `local.example.md` as a placeholder), never into committed prose.
- Prove every publish by read-back: fetch the feed manifest, list the site directory, list the remote releases; a script's success line alone is not proof.
- Collect secrets (tokens, passwords) through the private-input tool of the toolbox skill, never through chat or committed files.
- Before editing any file of this skill, read `references/cross-reference.md`; update it after the edit.
- `<agent>-spec.md` in this folder, on the current agent's base branch, holds the part only that agent app understands; read the one for the current agent app if it exists.
