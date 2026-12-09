# Machine-local bindings and privacy

读法: what lives where → § Two files; adding a binding → § Adding a binding; secrets → § Secrets; committed-content scan → § Commit scan.

## Two files

| File | Committed | Holds |
|------|-----------|-------|
| `local.example.md` | yes | every key with a `<PLACEHOLDER>` value and one line of meaning |
| `local.md` | no (git-ignored) | this machine's real values: console URLs, server addresses and ssh users, public IPs, domain and feed URLs, web roots, key paths, channel directory, repo path and publish script names, release host |

Committed playbooks reference keys, never values. A playbook step says "the server in `SERVER_PRIMARY`", not an address.

Must: read `local.md` before any operation that touches the user's infrastructure; when a key is missing, add it to both files in the same change.
Must: keep `local.md` ignored on every machine; a fresh clone copies `local.example.md` to `local.md` and fills it.

## Adding a binding

One key per fact, uppercase snake case, value on the same line after `=`. Group by surface with comment lines. When a fact changes (new server, moved web root), update the value in `local.md` and leave the key stable so playbooks keep resolving.

## Secrets

Addresses, paths, hostnames and key locations are bindings, not secrets; they live in `local.md`. Secret values (tokens, passwords, private key contents) never live in `local.md` either: they stay in their own product files (the token file, the ssh key file) and `local.md` records only the path.

Must: collect a new secret through the private-input tool of the toolbox skill, writing it straight to its product file; check presence only afterwards.
Must not: print, echo, commit, or paste a secret value anywhere, including into `local.md`.

## Commit scan

Before every commit and push of this skill, scan the staged diff and unpushed commits for machine-local values: addresses with usernames, IPs, serials, account ids, tokens, key material. A hit blocks the step until the value moves to `local.md` or the user explicitly accepts it.
