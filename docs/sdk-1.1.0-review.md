# Game SDK 1.1.0 compatibility review

Reviewed on 2026-12-03 against the published `@masonf539/game-sdk@1.0.1`
artifact, rather than an older working checkout.

## Compatibility

All 33 previously exported types remain assignable to the candidate. Six
host/plugin contracts were also checked in the reverse direction. All five
runtime exports retain their names and kinds, and the manifest `apiVersion`
remains `1`. No existing required hook was removed or added.

The changes add optional display preferences, scoreboard metadata and events,
statistics recording, spectator admission, disconnect deadlines, keybinding
inspection/change notifications, audio stop handles, and scoreboard toggling.
Games must check optional host services and ignore unused platform events.

Numeric manifest validation now rejects fractional settings and range defaults
that do not match their step. These values could not be saved by GameHub's
integer-based settings UI. Existing plugins using such metadata must align it
with the documented integer contract before updating.

## Verification

- Strict TypeScript assignability checks against all previous exported types.
- Sixty-four supported legacy manifests accepted by both registries.
- SDK type checks and all 12 registry tests passing, including added coverage
  for scoreboard bounds/aggregation, display choices and client asset paths.
- Egyptian War type checks and all 99 tests passing against the packed SDK.
- CommonJS entry point, declarations, license and README present in the artifact.

The backward-compatible additions support a minor release, `1.1.0`, with no
manifest API version bump. SDK GitHub tags use `game-sdk-v1.1.0`; application
tags continue to use `vX.Y.Z` independently.
