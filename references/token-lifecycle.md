# Token lifecycle: apply, extend, replace

读法: creating a token → § Apply; living longer → § Extend; swapping the secret → § Replace; an auth-failing update check → § Expiry diagnosis; proving any of them → § Proof.

Scope: read-only personal access tokens for a release host's private repositories, as consumed by the product's update channel. The token file path and the recorded expiry come from `local.md` (`GITHUB_TOKEN_FILE`, `GITHUB_TOKEN_EXPIRES`). All steps below were observed against the live host UI, not recalled.

## Apply

In the user's signed-in browser, on the host's fine-grained token list:

1. Generate new token; fill name and a description naming the consumer and the repository.
2. Expiration: pick the agreed length (options: 7/30/60/90 days, custom, no expiration).
3. Repository access: only select repositories; pick the single repository the consumer reads.
4. Permissions: add Contents at read-only; the host adds read-only Metadata as required. Nothing else.
5. Generate token, then confirm in the dialog.
6. If the host demands re-authentication (passkey, authenticator, email code), hand the tab to the user and wait; that step is the user's, never the agent's.
7. The secret is shown exactly once, with a copy button. Press copy, then move clipboard → token file with a script that never prints the value; clear the clipboard afterwards.
8. Prove per § Proof, then close the tab.

Must: keep the scope minimal (one repository, Contents read-only) so a leaked token reads releases and nothing else.
Must: move the secret page → clipboard → file without echoing it; check presence and API status only.
Must not: read the secret into chat, tool output, arguments, or any committed or local binding file; the clipboard-to-file script is the only transport.

## Extend

Observed: the token's Edit form carries only name and description; the access edit carries only repository access and permissions. **No form edits the expiration of a live fine-grained token.** The Regenerate form carries the expiration dropdown (default 30 days, options as in § Apply).

Therefore extending means regenerating with a longer expiration, which is also a replacement: the old secret dies at regeneration.

Must: run § Replace as the extend operation, choosing the longer expiration in the regenerate form; update every consumer in the same operation.
Must: record the new expiry in `local.md` (`GITHUB_TOKEN_EXPIRES`) so the next expiry diagnosis starts from a true date.

## Replace

1. Enumerate the consumers of the old secret (channel files, scripts, other machines) and confirm each can receive the new secret in this operation.
2. Token page → Regenerate token → pick the expiration → confirm; hand over re-authentication if demanded.
3. Copy the once-shown secret; overwrite `GITHUB_TOKEN_FILE` via the clipboard-to-file script; clear the clipboard.
4. Prove per § Proof; restart consumers that read the token at startup (the desktop app selects its channel at startup).

Must: overwrite the consumer's token file before any consumer retries with the old secret; regeneration invalidates it immediately.
Must not: regenerate while a consumer that cannot be updated in this operation still depends on the old secret; park or move that consumer first.

## Expiry diagnosis

Symptom: the update check fails with an authentication error while the feed and manifest stay reachable; the token page's "Expires on" date is past or near. Treat as expiry, not as a channel or manifest fault.

Must: compare the recorded `GITHUB_TOKEN_EXPIRES` with the token page before replacing; a mismatch means the binding is stale, fix the binding too.

## Proof

After apply, extend or replace, three read-backs:

- an authenticated API read of the repository (and its releases) with the new secret returns success; print status only,
- the same read with the old secret fails authentication (proves the swap took effect),
- the token page shows the chosen expiration and a fresh creation line.

A copy button press or a form submit is a claim; the three read-backs are the proof.
