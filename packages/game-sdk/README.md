# GameHub Game SDK

Versioned TypeScript contracts used by GameHub and its trusted game packages.
Game packages depend on this package instead of importing GameHub's private
server source.

This package is reusable GameHub platform infrastructure, not a playable game.
It lives under `packages/` and remains owned by the GameHub repository when
individual games move into their own repositories. Egyptian War and future
games consume a compatible SDK peer dependency from the public npm registry.
Hosts and development builds pin the exact SDK release they test.

The SDK defines package manifests, authoritative `GameSession` lifecycle
hooks, viewer-safe state and event envelopes, browser-module platform
services, and optional named keybind actions. A game declares stable action
IDs and defaults; GameHub owns the remapping UI, local persistence, and input
routing through `GameClientContext.input`. GameHub treats installed packages
as trusted code and does not expose its private room implementation through
these contracts.

Keybind defaults are validated `KeyboardEvent.code` values. Letters, numbers,
arrows, Space, Enter, Escape, punctuation, and ordinary numpad keys are
assignable; Tab, function keys, and standalone modifiers are reserved by the
platform. Games must subscribe only to action IDs declared in their manifest.

Optional scoreboard columns declare room-only counters. Games report resolved
statistics with `GameSessionContext.recordStat`; the platform counts match wins.
Clients receive scoreboard and host-change platform events. `context.isHost`
reflects current ownership; update visible host controls on `host-changed`.
Optional lifecycle disconnection deadlines support local countdown displays.
SDK 1.1.0 keeps manifest `apiVersion: 1` and the existing required contracts.
Display preferences, spectator admission, statistics, key hints, audio stop
handles, and scoreboard toggling are optional additions. Older hosts may omit
them; games must check optional services before calling them. Platform event
handlers should ignore event types they do not use.

## Releasing

The package is configured for public npm publication. From the repository
root, first update its semantic version and verify the full suite, then run:

```powershell
npm publish --workspace @masonf539/game-sdk --tag latest
```

Use `--tag beta` for prereleases so the stable npm tag stays unchanged.
SDK GitHub releases use `game-sdk-vX.Y.Z` tags in the GameHub repository;
application releases use `vX.Y.Z`.
Publishing requires npm access to the `@masonf539` scope. Games declare compatible
SDK peer ranges, including an explicit prerelease range when testing an SDK beta,
so the game and host share one installation. Pin the development dependency to
the SDK release used for builds and tests.

Numeric rule settings use integers. Select defaults must appear in their integer
choices. Range bounds and steps must be integers, with a positive step, and the
default must be in bounds at `min + n * step`. The registry rejects definitions
that the host's settings validation could not save.
