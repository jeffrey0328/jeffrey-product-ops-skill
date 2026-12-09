# Case: self-hosted feed replacing an unreliable release route

Worked case from a real run; values are placeholders, bindings come from `local.md`. Playbooks: `references/cloud-site.md`, `references/release-channels.md`.

Situation: the installed app's GitHub channel checked updates in seconds but the installer download reset after minutes; retries crawled. The user asked for a self-hosted site keeping only the latest package, with the release host keeping history.

Steps, in order, each proven before the next:

1. DNS console: added `A <subdomain> → <server address>`, matching the sibling records' server. Proof: record row present.
2. Server via web terminal: created `<webroot>/<app>/` and an ACME webroot, owned by the ssh user. Proof: `DIRS_OK` line.
3. Uploaded a setup script through the terminal file manager (typing the heredoc had stalled); ran it with one short command. The script wrote the port-80 nginx server (ACME path + redirect), tested and reloaded, issued the certificate in webroot mode, appended the port-443 static server, tested and reloaded, registered the automation public key, wrote a probe file. Proof: certificate success line, two config-test lines, `SETUP_OK`.
4. From the user's machine: https fetch of the probe returned 200 with its content; ssh with the dedicated key worked; probe deleted.
5. Publish script: built and smoke-tested the release, uploaded installer then manifest (atomic move), deleted older site installers, created the release-host release, fetched the site manifest. Proof: script line plus the three read-backs — manifest names the version, site listing holds manifest + one installer, release list shows the new tag among older ones.
6. Channel switch: wrote `update-feed-url` with the feed base URL; parked the token file renamed `.disabled`. The running app keeps its old channel until restart; after restart it checks the site.

Outcome: the next restart installed from the site in seconds; later site publishes are picked up by the running app's periodic check without restarts.

Judgment points this case did not decide: storage choice beyond server disk, and multi-app path layout — both settled by the user before the run.
