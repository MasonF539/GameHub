# Stable release verification: 2026-12-03

## Versions and sources

- GameHub application: `1.2.0`, GitHub tag `v1.2.0`.
- Game SDK: npm `@masonf539/game-sdk@1.1.0`, source commit `1e70c32`,
  GitHub tag `game-sdk-v1.1.0`.
- Egyptian War: npm `@masonf539/egyptian-war@1.1.0`, source commit `a2d9a2e`,
  GitHub tag `v1.1.0`.
- Bundled private Loaded Roulette: `0.1.0`, source commit `d94eb82`, including
  the already merged scoreboard title divider. No Roulette npm release was made.

GameHub pins both stable npm versions, removes the obsolete Egyptian War 1.0.1
patch, and retains the patch hook for future development. Registry integrity
values for both new published packages match their reviewed tarballs.

## Passed checks

- Clean Windows installs, application and SDK type checks, 247 GameHub tests,
  and 12 SDK tests against the stable dependency versions.
- Egyptian War type checks and all 99 tests with the exact SDK artifact; its
  lockfile also clean-installs the same SDK from the registry.
- Loaded Roulette type checks, all 462 tests, rebuilt private artifact and
  fresh-consumer verification.
- SDK comparison against published 1.0.1: all 33 previous exported types, six
  reverse host/plugin assignments, all five runtime exports and 64 supported
  legacy manifests. Manifest API version remains 1. Details are in the
  [SDK review](../sdk-1.1.0-review.md).
- Package contents include the required JavaScript, declarations, license,
  documentation and browser assets; both games register in an empty consumer
  and share the same SDK installation.
- Production Docker build from a tracked-file snapshot, including Linux tests,
  fresh npm installation with no active patches, and package verification.
- Eight real socket clients against the non-root production container: both
  games start, pause/resume, return to the lobby and switch games. Asset serving,
  scoreboard divider styles, game-specific chat permissions, Roulette loans,
  loan privacy, bet placement and room closure pass. Production package versions
  and one shared SDK installation were checked inside the container.

## Scope of this pass

Physical-phone performance, audible sound, full-length manual matches and the
live public tunnel were not repeated. Earlier manual and stress-test evidence
remains in the existing review history. Test containers were isolated from the
normal application and removed when their checks completed.
