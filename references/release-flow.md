# General release flow (multi-surface, read-back, repair, bootstrap)

读法: the ordered flow → § Flow; surfaces and retention → § Surfaces; guarantees → § Guarantees; who owns which script → § Script ownership.

This flow is the shared norm; the scripts that implement it are owned per product category, never one shared runnable. `references/release-channels.md` binds the flow to one desktop product's update channels and its repo-owned site script.

## Flow

1. One build produces one versioned artifact set (installer + manifest). Never build per surface.
2. Publish surfaces in a fixed order, immutable artifact first and manifest second, manifest moved atomically where the surface allows.
3. Read every configured surface back: the manifest-serving surface must name the version; the release-host surface must carry the artifact and manifest assets; a directory surface must hold both files.
4. Clean staging only after every surface read back; otherwise keep it and name the missing surface.
5. On a later run, if a manifest-serving surface holds a version the release host lacks, repair the release host from the serving surface's own artifact — do not build a new version and leave the gap. When the kept staging of the interrupted run still holds that exact artifact set (its manifest matches the serving surface's byte-for-byte), upload from staging instead of re-downloading over the serving surface's asset route.
6. If the release introduces a surface the installed base cannot read, also place the release on a surface the installed base still reads (bootstrap); the new surface takes over after that install.

## Surfaces

| Surface | Transport | Retention | Read-back |
|---------|-----------|-----------|-----------|
| Static feed host | ssh/scp upload, atomic manifest move | newest artifact only | fetch manifest over https, version line |
| Release host | release CLI create with assets | every version | release asset names include artifact and manifest |
| Local directory | copy + atomic rename | every version (dev history) | read manifest file |

Retention is a per-surface policy, not a global one: the feed stays small, the release host keeps history, the dev directory keeps what iteration needs.

## Guarantees

Must: one version string across all surfaces, taken from the manifest, never re-stamped per surface.
Must: per-surface read-back inside the publishing run; a success line without read-backs is a claim, not a proof.
Must: repair from the surface that has the version; a rebuild creates a second version and leaves the first gap. Prefer kept staging whose manifest matches the serving surface over re-downloading through that surface's asset route.
Must: bootstrap onto a surface the installed base reads whenever a release adds a surface; the installed base cannot discover what it does not know.
Must not: clean staging or delete old artifacts before the read-backs pass; cleanup order is what makes a checking updater never see a manifest pointing at a missing artifact.

## Script ownership

Must: each platform owns its release script in the product's repo; the skill carries the flow and the guarantees, not a shared runnable publisher. A shared script couples every platform's releases to one bug and one machine's skill checkout. A cross-platform product therefore has one script per platform, all obeying this flow.

| Platform | Script home | Surfaces it publishes |
|----------|-------------|----------------------|
| Web | the product repo's deploy script | server directory plus service reload; no updater manifest |
| Windows desktop | the product repo's desktop package (site script, exists) | static feed, release host, local directory while bootstrapping |
| Android | self-distributed: the product repo's android publish script; Play store: a store-submission playbook like iOS (both after a proven run) | APK feed with the platform's manifest format, release host; signing key kept per product |
| iOS | a store-submission playbook, not a publisher script (after a proven run) | store console steps; self-hosted surfaces only for beta metadata |
| Mac | the product repo's mac publish script (after a proven run) | appcast feed, release host; signing and notarization before upload |

Must: every owned script implements § Flow and § Guarantees for its surfaces — ordered immutable-first uploads, atomic manifest moves, per-surface read-back inside the run, repair from the surface that has the version, bootstrap onto what the installed base reads, per-surface retention.
Must: keep the product's build smoke test before publishing; the publish half assumes the artifact set already proved it opens.
Must: write a platform's script or playbook only after a real release on that platform has run end-to-end once; record that run as a case in `examples/` and derive the row from what the run showed. Speculative adapters are sunk cost and wrong abstraction at once.
Must: do not extend another platform's script to cover a new platform; each row's script lives in its product repo.
