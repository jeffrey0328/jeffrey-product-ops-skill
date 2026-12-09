# Release channels and publishing

读法: switching or debugging a channel → § Channel selection; shipping a build → § Publish flow; proving a publish → § Read-back; an update that spins → § Diagnosing a stuck update; the performance gate → § Performance gate.

The shared norm behind these bindings (ordered surfaces, read-backs, repair, bootstrap, script ownership) lives in `references/release-flow.md`.

## Channel selection

A local-channel desktop build (version carries a `-local.<stamp>` suffix) picks its update feed at startup from the installed app's local state directory (`UPDATE_CHANNEL_DIR` in `local.md`), in this order:

1. `update-feed-url` — an https base URL of a self-hosted static feed. Only https is accepted; a trailing slash is normalized so the manifest resolves inside the app path.
2. `update-github-token` — a read-only token for the product fork's private GitHub releases.
3. Neither file — the `local-updates` directory beside them, served over a loopback HTTP server while the app runs.

Must: treat the files as the channel switch; changing channels means writing/removing the file and restarting the app once, because selection happens at startup. Later publishes on the selected channel are picked up by the running app's periodic check without a restart.
Must: keep the token file renamed (for example `.disabled`) rather than deleted when parking a channel, so switching back is a rename.
Must: when a release introduces a new channel, also place that release on a channel the currently installed binary still reads (bootstrap copy of installer plus manifest), because the installed base cannot discover a channel it does not know; after it installs the bootstrap release, the new channel takes over.
Must not: write a token value into chat, a commit, or any file other than the token file itself; collect it with the private-input tool.

## Publish flow

The product repo's desktop package owns two publish scripts (names in `local.md`): one publishes to the local directory feed, one to the self-hosted site plus GitHub releases. Both share one build module that:

1. computes the next `-local.<stamp>` version from the package version and the feed's previous stamp,
2. builds the CLI and the app with the local channel identity,
3. packs the installer and validates the generated manifest against it,
4. smoke-tests the unpacked app in an isolated home until its own background service answers, and only then returns.

The site publish then, in order: uploads the immutable installer first; uploads the manifest under a temp name and moves it into place atomically; deletes older installers on the site so the site keeps only the newest package; creates a GitHub release for the same version so GitHub keeps every history package; fetches the site manifest and fails if it does not name the new version.

Must: keep that order — installer before manifest, manifest move atomic, cleanup after the new manifest is live — so a checking updater never sees a manifest pointing at a missing or half-written installer.
Must: run publishes from a checkout that contains the intended commits; verify branch and HEAD against the remote before building.
Must: hold the publish lock the scripts use; a second publish waits or fails rather than racing the first.
Must: ship feature releases through the site script only; the local-directory script is for dev iteration. The site script publishes both surfaces from one build and reads both back (site manifest names the version; GitHub release carries installer and manifest assets) before cleaning staging.
Must: on a partial publish, repair the missing surface from the surface that has the version (the site script does this from the site's own installer) instead of building a new version and leaving the gap.

## Read-back

After every publish, prove all three surfaces:

- feed manifest fetched over https names the new version and installer;
- the site directory listing holds exactly the manifest plus the newest installer (only-latest policy);
- the remote release list contains the new tag alongside the older ones (history policy).

A publish script's final success line is a claim; the three read-backs are the proof. Record failures of any read-back as a failed publish even when the script exited zero.

## Performance gate

When a release carries UI changes, run the product's navigation benchmark base-versus-head before accepting:

1. Stream the run's output to a log file as it runs; a tail-only pipe hides progress for the whole run and makes a finite paired run look like an endless loop.
2. Headless mode is acceptable for duration metrics and keeps windows from popping; interaction and frame metrics are refused headless because nothing reaches a display — say so instead of reporting them as zero.
3. Read the verdicts, not the exit code: intervals crossing zero mean no regression signal; background-load warnings mean the machine could not decide, which is an environment limit to record, not a code regression.
4. A finite paired run opens the measured page once per pair by design; expect repeated page opens and say so before starting, so the user does not read it as a runaway loop.

## Diagnosing a stuck update

Read the installed app's main log (directory in `local.md`): the updater logs its configured channel, each state change, the found version, and download errors. Map the symptom:

- state stays `checking`: feed unreachable or manifest missing; check the channel file contents and the feed URL over https.
- `downloading` then `error` with a connection reset after minutes: the asset route is being cut (see `proxy-and-network.md`); the retry may crawl. Prefer moving the channel to a feed whose download path is reliable instead of waiting.
- `downloading` with a growing temp file in the updater cache directory: the download is alive; measure its size twice to estimate speed before declaring it stuck.

Must: distinguish a dead download from a slow one by measuring the cache temp file twice, and read the log's state transitions before changing any channel.
