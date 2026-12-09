# Self-hosted update site and cloud infrastructure

读法: adding a site or subdomain → § Site setup; server access → § Server access; uploads and retention → § Uploads and retention; certificates → § Certificates; storage choices → § Storage.

All concrete hosts, addresses, web roots, key paths and console URLs come from `local.md`; this file describes the shape of the setup, not the user's values.

## Site setup

The update site is a static HTTPS host: one subdomain per service family, path per app (`https://<feed-host>/<app>/`), serving exactly `latest.yml` plus the newest installer.

Order of work for a new site:

1. DNS: add an A record for the subdomain to the server's public address in the provider's DNS console; existing sibling records show the intended server.
2. Web root: create the app directory and an ACME webroot directory, owned by the ssh user so uploads need no privilege escalation.
3. nginx: one site config with a port-80 server that serves only `/.well-known/acme-challenge/` from the ACME webroot and redirects everything else to https; test and reload.
4. Certificate: issue with the ACME client in webroot mode against the new host (see § Certificates).
5. Append the port-443 server: the issued certificate paths, the shared ssl options include, static root at the web root, `try_files $uri =404` (no directory listing); test and reload.
6. Prove from the user's machine: fetch a probe file over https, then delete the probe.

Must: verify each step against the live server (config test output, certificate success line, https fetch) before moving to the next; a console click or a script line is not proof.
Must: keep the port-80 server limited to the ACME path plus redirect, so the challenge keeps working at renewal time.

## Server access

Two paths, in preference order:

- ssh/scp with a dedicated passphrase-less key registered in the server user's `authorized_keys`; this is the path scripts use.
- the provider's web terminal (passwordless agent connection) for bootstrap and for operations when no key works yet.

Must: when the user's existing key carries a passphrase, generate a dedicated passphrase-less key for automation instead of asking for the passphrase; register its public key through the web terminal.
Must: move multi-step server work into a script file, upload it through the terminal's file manager, and run it with one short command.
Must not: type long multi-line scripts into a web terminal keystroke by keystroke; long heredocs typed into the terminal stall and leave half-entered shells.
Must: after a failed or interrupted terminal input, cancel the partial line before typing the next command.

## Uploads and retention

- Upload the immutable installer first, then the manifest under a temp name, then move the manifest into place atomically.
- Retention is a policy per surface: the site keeps only the newest installer (delete older ones after the new manifest is live); the release host keeps every version.
- Cleanup matches only the installer naming pattern and excludes the current installer name, so a stray file is never deleted.

Must: check free disk on the server before uploading a package; one installer plus headroom for the next upload is the minimum.

## Certificates

One certificate per host, issued by the ACME client in webroot mode, with the client's scheduled renewal already active on the server. After issuing, confirm the renewal hook covers the new host (the client lists it among managed certificates).

Must: reuse the server's existing ACME account and ssl options include rather than introducing a second certificate stack.

## Storage

Prefer the server's own disk for a latest-only feed: simple, atomic replace, no extra service. Object storage plus CDN is the alternative when geography or bandwidth demands it; it changes the upload path (provider CLI or API) and the retention cleanup (delete old objects), and the manifest URL must stay a plain https GET.

Must: decide storage by the download path's reliability for the user's network, not by feature count; a feed whose asset route resets connections is worse than a slower but stable one.
