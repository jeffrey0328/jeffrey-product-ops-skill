# Proxy layers and stalled downloads

读法: which network path uses which proxy → § Three network paths; a download resets or crawls → § Stalled asset downloads; service proxy config → § Service environment.

## Three network paths

A desktop product has three distinct network stacks with different proxy rules:

| Path | Follows |
|------|---------|
| UI / embedded browser (Chromium renderer) | the operating system's proxy settings |
| Main-process Node http (update checks and downloads) | proxy environment variables only, when the app wires them at startup; never the OS proxy settings |
| Background service / CLI fetch and websockets | proxy environment variables only |

A tunnel-mode proxy (virtual network adapter) carries all three regardless of their settings, because it intercepts at the network layer. A system-proxy-only setup carries the first path and leaves the other two direct unless environment variables are set.

Must: when diagnosing "does the product use my proxy", check all three: OS proxy state, the process environment the app was launched with, and whether a tunnel adapter is up. Answer per path, not with a single yes/no.
Must: remember loopback belongs in the no-proxy list so internal service traffic never detours through the proxy.

## Stalled asset downloads

Release asset downloads can reset mid-transfer on some networks while the metadata API stays fast: the check succeeds in seconds, the installer download dies after minutes or crawls at ~100KB/s.

Order of diagnosis:

1. Read the app log's updater state transitions and error lines (see `release-channels.md` § Diagnosing a stuck update).
2. Measure the updater cache temp file twice to separate dead from slow.
3. Probe the feed and the asset route from the user's machine with and without the proxy environment, comparing reachability and speed.
4. When the asset route is the unreliable part, move the channel to a feed whose download path is stable (self-hosted site on a reachable server) instead of retrying the broken route.

Must: treat a metadata-fast / asset-dead split as a route problem, not a token or manifest problem; the token and manifest already proved themselves in the check step.

## Service environment

The background service keeps its own persisted environment (set through the product's service config command), independent of the desktop app's launch environment. A proxy set there covers model and API requests even when the desktop was launched without it.

Must: when a proxy must survive every launch path, set it in the service environment and in the user-level environment, not only in one terminal session.
