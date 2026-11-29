# Release testing

Use this document as the active release gate for GameHub and its installed game
packages. Record durable requirements here; put dated verification narratives in
the [release-testing archive](archive/release-testing-history-2026-10-27-to-2026-11-14.md).

## Current recorded baseline

The latest archived verification checkpoint, completed on 2026-11-14, records:

- GameHub: 247 tests and nine SDK tests passing.
- Egyptian War: type checks and 99 tests passing.
- Loaded Roulette: type checks and 462 tests passing, including the corrected
  Debt Collector net, debt, and cash-change reporting.
- Game package installation and fresh-consumer verification passing.
- Desktop and emulated phone browser checks passing without document overflow
  or JavaScript errors.

These numbers are historical evidence, not substitutes for running the current
checkout's tests. The release candidate must pass the checks below again.

## Automated release gate

1. Run type checks and the complete test suite in GameHub, its SDK, and every
   configured game package.
2. Pack or publish each changed game package, install that exact artifact into
   GameHub, and run `npm run verify:packages`.
3. Build the production Docker image from a clean dependency installation.
4. Confirm Git and Docker exclusions still cover local environment files,
   private keys, and secret directories.
5. Record the tested commits and package versions in the release notes or the
   dated archive.

## Manual checklist

1. **Public joining:** start Public mode, keep the host on localhost, and open
   Copy Link on a real phone using mobile data. Confirm the room code prefills,
   hidden-code copying works, and the guest joins. Return to Local mode and
   verify newly copied links use the local address.
2. **Phone layout:** test portrait and landscape with a crowded lobby. Exercise
   game rules, scoreboards, chat or spectator panels, timers, and primary game
   controls. Confirm there is no page overflow and every action remains usable.
3. **Sound:** hear music and effects, adjust each volume category, mute it, and
   move between lobby and gameplay. Confirm the appropriate music returns once
   without duplicate playback.
4. **Recovery and preferences:** refresh, briefly lose connectivity, use a
   second tab, and close/reopen a player tab. Confirm the intended participant
   reconnects, active sessions are not taken over, and saved interface settings
   remain intact.
5. **Host controls:** test join approval, locked rooms, pause/resume, player
   disconnection, host transfer, removal, and clean game exit.
6. **Complete matches:** finish each installed game with representative player
   counts. Exercise its key rules and penalties, verify private information is
   not leaked, inspect final results, then start another match and confirm all
   match-local state resets.
7. **Physical-device pass:** repeat the highest-risk phone interactions on a
   real Android or iPhone. Emulator checks and audio decoding do not replace
   touch, performance, viewport, and audible-quality testing.

## Release decision

Do not mark a release ready when an automated gate fails, an installed artifact
differs from the tested source, or a high-risk manual check remains unresolved.
Document accepted limitations explicitly before tagging or publishing.
