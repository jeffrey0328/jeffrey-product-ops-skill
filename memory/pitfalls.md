# Pitfalls

Experience records from release/deploy/infra runs. Read `## Distilled` before the work these cover; append what a run showed. Layout and write rules: `references/update-loop.md`.

## Distilled

| Symptom | Do next time |
|---------|--------------|
| Update check fast, installer download resets after minutes or crawls | Measure the cache temp file twice; probe the asset route; move the channel to a stable feed instead of retrying |
| Long command typed into a web terminal stalls or leaves a half-entered shell | Upload a script file through the terminal file manager; run it with one short command; cancel partial lines first |
| ssh offers a key, server accepts it, batch auth still denied | The key carries a passphrase; use a dedicated passphrase-less automation key |
| Browser automation refuses a console host as a private address | Tunnel-proxy fake-IP DNS; allow the exact hostname in the tab allowlist |
| Benchmark looks like an endless loop of page opens | Finite paired runs open the page once per pair; stream output to a log and explain the pattern before starting |
| Headless benchmark refuses interaction metrics | Headless draws nothing to a display; use it for duration metrics only and state the refusal |
| Benchmark exit nonzero while intervals cross zero | Background-load and variance warnings mean undetermined, not regression; read verdicts and record the environment limit |
| Installed app never sees releases on a newly added channel | The installed binary predates the channel; bootstrap-copy the release onto a channel it still reads, then let the new channel take over |
| Publish dies mid-upload; release host holds a draft with only the manifest | Delete the draft without `--cleanup-tag` (drafts carry no tag); repair from kept staging when its manifest matches the site, else rerun the publish script's repair branch instead of rebuilding |
| Web terminal prompt shows a command nobody typed | It is the terminal AI's suggestion; clear the line before typing and verify each command by its output, not by the typed text |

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

### Benchmark run read as a runaway loop

**Applies to**: paired base/head performance gates on a busy user machine.
**Symptom**: the user saw repeated new-conversation page opens and asked whether an infinite loop was running; a tail-only pipe hid all progress for 15+ minutes; the headless rerun exited nonzero.
**Cause**: paired runs open the measured page once per pair by design; the pipe buffered output; nonzero exit came from background-load and variance warnings while both cases' intervals crossed zero (no regression signal); headless refuses interaction metrics because nothing reaches a display.
**Do next time**: stream the run to a log, explain the per-pair page opens before starting, use headless only for duration metrics, and read verdicts instead of the exit code. Steps now live in `references/release-channels.md` § Performance gate.
**Logged**: 2026-12-09

### Installed base blind to a newly added channel

**Applies to**: shipping a release that introduces a new update channel.
**Symptom**: after publishing to the new site, the installed app reported up-to-date forever; its log's "latest version" equalled the local-directory manifest, not the site's.
**Cause**: the installed binary was built before the channel-selection code existed, so it only read the channels it knew; the new channel's releases were invisible to it.
**Do next time**: bootstrap-copy the release (installer plus manifest) onto a channel the installed binary still reads; it installs that, and the new channel takes over from then on. Steps now live in `references/release-channels.md` § Channel selection.
**Logged**: 2026-12-09

### Interrupted publish leaves a draft with partial assets

**Applies to**: multi-surface publish scripts that create the release-host entry before all assets finish uploading.
**Symptom**: the installer upload died with a connection EOF after the manifest had landed; the script exited nonzero and kept staging; the release host showed a draft whose only asset was the manifest.
**Cause**: the release entry exists before assets complete, and a draft carries no git tag, so tag cleanup on delete fails with 422 after the release itself is already gone.
**Do next time**: delete the draft without `--cleanup-tag`, confirm it is gone, then repair without rebuilding: upload the kept staging's installer and manifest when the staging manifest matches the serving surface byte-for-byte (the site's asset route may reset large downloads); otherwise rerun the publish script so its repair branch uploads from the site. Prove both surfaces by read-back afterwards.
**Logged**: 2026-12-09

### Web terminal AI suggestion sits at the prompt

**Applies to**: provider web terminals with an AI command-suggestion feature.
**Symptom**: after a command ran, the prompt line held a different, longer command than the one typed, shown as a grey suggestion with an accept arrow; typing on would mix with it.
**Cause**: the terminal AI proposes a rewrite of the last command at the prompt line.
**Do next time**: treat unexpected prompt content as a suggestion, clear the line before typing the next command, and verify each command by screenshot or output read-back rather than by the text sent.
**Logged**: 2026-12-09
