# Pitfalls

Experience records from release/deploy/infra runs. Read `## Distilled` before the work these cover; append what a run showed. Layout and write rules: `references/update-loop.md`.

## Distilled

| Symptom | Do next time |
|---------|--------------|
| Update check fast, installer download resets after minutes or crawls | Measure the cache temp file twice; probe the asset route; move the channel to a stable feed instead of retrying |
| Long command typed into a web terminal stalls or leaves a half-entered shell | Upload a script file through the terminal file manager; run it with one short command; cancel partial lines first |
| ssh offers a key, server accepts it, batch auth still denied | The key carries a passphrase; use a dedicated passphrase-less automation key |
| Browser automation refuses a console host as a private address | Tunnel-proxy fake-IP DNS; allow the exact hostname in the tab allowlist |

## Log

### Asset route cut while metadata stays fast

**Applies to**: release downloads over restricted networks.
**Symptom**: updater found the version in ~2s, download errored with a connection close after ~4min; retry progressed at ~100KB/s for a ~270MB installer.
**Cause**: the asset CDN route was reset/throttled; token and manifest were already proven by the fast check.
**Do next time**: read log state transitions, measure the cache temp file twice, then switch the channel to a feed with a reliable download path.
**Logged**: 2026-12-09

### Web terminal keystroke typing is not a script transport

**Applies to**: bootstrap commands on a cloud server through a provider web terminal.
**Symptom**: a multi-line heredoc typed keystroke-by-keystroke timed out mid-input, leaving the shell in heredoc continuation.
**Cause**: terminal input is slow per character and flaky over long texts.
**Do next time**: write the steps into a script file, upload via the terminal's file manager, execute with one short command; cancel any partial line before the next input.
**Logged**: 2026-12-09

### Passphrase key blocks unattended ssh

**Applies to**: scp/ssh upload paths in publish scripts.
**Symptom**: verbose ssh showed "Server accepts key" then permission denied in batch mode; interactive ssh hung at a passphrase prompt.
**Cause**: the user's existing private key carries a passphrase; unattended runs cannot unlock it.
**Do next time**: generate a dedicated passphrase-less key for automation and register its public key through the web terminal; leave the user's key untouched.
**Logged**: 2026-12-09

### Fake-IP DNS trips browser allowlists

**Applies to**: browser automation against cloud consoles while a tunnel proxy runs.
**Symptom**: opening a console tab was blocked because the hostname resolved into a private-looking range.
**Cause**: the tunnel's fake-IP DNS returns synthetic addresses; the automation treats them as private networks.
**Do next time**: name the exact console hostname in the tab's domain allowlist instead of widening to wildcards.
**Logged**: 2026-12-09
