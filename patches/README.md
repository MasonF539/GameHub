# Game package patches

No game patches are active in GameHub 1.2.0. Egyptian War 1.1.0 contains the
felt treatment, background music rename, scoreboard modal and heading divider,
live ping status, and per-match scoreboard behavior previously patched into
1.0.1. GameHub installs the exact 1.1.0 package directly from npm.

For future unpublished game fixes, edit the independent game repository first,
refresh the installed package, and track a version-specific patch here. Normal
installation and both Docker stages retain the patch hook; an empty patch set
is a no-op. Patch failures stop installation instead of silently dropping fixes.
Remove an obsolete patch when adopting a release that includes its changes.

The package under `node_modules/@masonf539/egyptian-war` is what GameHub runs.
Editing the separate source checkout alone does not update the normal build.

Keep surrounding context in generated diffs. Context-free insertion hunks can be
applied at incorrect scopes by patch-package despite reporting success. The
package-consumer verifier executes installed classic clients against their own
markup and checks registration, catching these runtime failures.
