# jeffrey-product-ops-skill

[中文](README.md)

Release and deployment operations: fixed playbooks for shipping releases and update channels, self-hosted update sites, cloud servers, DNS, certificates, storage and uploads. The user's machine-specific addresses, access methods and key locations live in the git-ignored `local.md`; the committed prose carries only generic steps and acceptance bars.

## Install

Install through the current agent, not by hand:

```
Install the skill "jeffrey-product-ops-skill" into the agent app you are currently running in.
Repo: https://github.com/jeffrey0328/jeffrey-product-ops-skill.git
Steps:
1. First read and follow this agent app's current skill spec (install directory, frontmatter, how skills are attached, project pointers, human-page requirements). Do not edit files until that spec is read. Do not apply another agent product's paths or fields from memory.
2. Following that spec, clone this repo into this agent app's default skills path, using the folder name "jeffrey-product-ops-skill".
3. Then change only the parts of this skill that must bind to the current agent, following that spec. Do not read through the process prose in references/ or examples/.
4. Copy local.example.md to local.md (git-ignored) and fill in this machine's servers, domains, feed, key paths and other bindings.
```

## Features

- Publishing: fixed publish order (installer before manifest, atomic manifest move) and three read-backs after every publish (feed manifest, site directory, remote release list); releases with UI changes add a base/head performance comparison read by interval verdicts, not exit codes.
- General release norms: one build, ordered surfaces, per-surface read-back, repair, bootstrap, per-surface retention; scripts owned per platform (one per platform for cross-platform products), no shared runnable publisher in the skill.
- Update channels: feed-url file over token file over local directory, channel switch and parking by file operations, log-based diagnosis of a stuck update.
- Self-hosted site: DNS record, nginx static site with the ACME path, per-host certificate with renewal, probe verification, in order.
- Servers and uploads: web-terminal bootstrap, dedicated passphrase-less key, scp uploads and old-package cleanup (site keeps latest, release host keeps history).
- Network diagnosis: the three network paths and their proxy rules; telling a dead download from a slow one.
- Token lifecycle: apply (minimal scope, re-auth handed to the user, clipboard-to-file), extend (observed: no direct expiry edit; regenerating is extend plus replace), replace and expiry diagnosis, with three read-backs.
- Machine bindings: `local.md` key conventions, adding missing keys, secrets only via private input, pre-commit privacy scan.

## How to use

Conditional auto-load: the description fires when the conversation touches publishing, packaging, update channels, self-hosted sites, cloud servers, DNS, certificates, storage/uploads, or a stuck update; `@jeffrey-product-ops-skill` or `/jeffrey-product-ops-skill` also pastes the hub.

| You say | What happens |
|---------|--------------|
| "ship a release", "package and publish" | Reads the publish flow, runs the fixed order, proves it with three read-backs |
| "the update keeps spinning", "download failed" | Reads the log diagnosis, separates dead from slow downloads, then decides on a channel move |
| "add an update site", "change server/domain" | Reads the site flow, reads local.md bindings first, verifies step by step |
| "does it use my proxy" | Answers per network path after checking OS proxy, environment and tunnel adapter |
| "record this server / this access" | Writes keys into local.md and the example template; committed prose keeps placeholders |
| "the token expired", "swap the token", "apply for a token" | Reads the token lifecycle: regenerate/create → clipboard → file → three read-backs |

## Common changes

| What to change | Say to the agent |
|----------------|------------------|
| Publish order or acceptance bar | "Change the publish acceptance to …, update the publish flow" |
| Site / certificate / upload practice | "In the site flow, change … to …" |
| This machine's servers, domains, keys | "Record … in the local document" (touches local.md and template keys only) |
| Trigger policy | "Make this skill resident / manual-only / conditional" |
| Token apply/extend/replace practice | "In the token flow, change … to …" |
| General release norms or script ownership | "In the release flow, change … to …" / "Add script ownership for the … platform" |
| A pitfall from a run | "Record the … pitfall from this run into the skill" |

## Extras

Privacy: machine-local values (addresses, IPs, usernames, key paths) live only in `local.md`; secret values (tokens, passwords) never enter `local.md` either — they stay in the product's own credential files and are collected through the private-input tool. Scan the staged diff and unpushed commits before every commit and push.
