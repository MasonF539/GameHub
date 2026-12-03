# GameHub

Current GameHub application release: **1.2.0**. This release pins Egyptian War to
**1.1.0 stable** and the shared SDK to **1.1.0 stable**. GameHub 1.0.0 was the
first official application release.

GameHub is a self-hosted, real-time browser game platform. A host creates a room, players join from their browsers, and the host chooses which game to start.

The server runs locally in Docker and can optionally use a temporary Cloudflare Tunnel so players outside the host's Wi-Fi can connect.

GameHub's application version identifies the complete project distributed through
GitHub and built with Docker. The application does not require an npm publication.
The shared SDK and game plugins are published to npm and versioned independently;
their versions do not need to match the GameHub application version.

## Current features

- Cryptographically generated six-character room codes with hide/reveal controls and invalid-join throttling
- Shared lobby visible to the host and joined players
- Player names and a centrally validated set of broadly supported selectable avatars
- Host identification in the player list
- Live player joining and disconnection
- Server-controlled room state
- Host-only game starting
- Real-time communication with Socket.IO
- Responsive Bootstrap interface
- Local and public hosting modes
- PowerShell control menu
- Docker-based setup with no local Node.js installation required
- Reusable game rules and settings panels
- Game-specific minimum and maximum player limits
- Twelve-player lobby capacity
- Host-controlled lobby locking and unlocking
- Host-controlled player removal, plus a Leave Room button for everyone else
- Synchronized game selection and settings
- Bootstrap game picker with responsive cards and an optimized Egyptian War gameplay preview
- Egyptian War rules with configurable decks, slap patterns, false-slap penalties, and a turn timer
- Playable, server-authoritative Egyptian War with challenges, slap arbitration, turn timers, pausing, and reconnect recovery
- Late-game joining as a read-only spectator, with live public state, spectator reconnect support, in-game chat, voluntary return to the lobby, and a lobby action for spectating again while the game remains active
- Display-only network ping indicator that does not influence gameplay arbitration
- Viewport-fitted Egyptian War interface with a casino-style table, responsive player seats and controls, a full-width numeric turn timer with a stationary seconds label, a tabbed chat/spectator overlay, stable mobile positioning, and a compact in-game Settings shortcut
- A responsive tabbed GameHub Settings panel with reusable Game actions for full screen, pausing, and exiting; persistent independent audio controls; and locally saved keybinds grouped into collapsible General and per-game package sections with visible conflict warnings, safe browser-shortcut handling, and Backspace-to-clear rebinding

Game events and game-specific sounds are sent only to people currently viewing the active board. A lobby member therefore cannot hear a delayed game-win effect. When a game ends, people already waiting in the lobby hear a separate GameHub completion chime; returning participants are not mistaken for new joins and do not trigger the player-join sound.

Room chat keeps the latest 50 messages for the active match in server memory.
It restores them only for people viewing that match when joining, reconnecting,
or returning as a spectator; lobby waiters do not receive them. History clears
when a match starts or ends, when the room closes, or when the server restarts.
Chat size, minimized state, and slap-rule visibility are saved locally in the
browser; phones default to minimized chat and collapsed rules when there are
no saved preferences.

Browser fullscreen is available through Settings where supported and is enabled
only when you choose it.

GameHub's replaceable platform sound files live in `public/assets/audio`. The lobby completion alert is `public/assets/audio/effects/game-finished.mp3`.

Egyptian War is the first playable game. Its hidden decks, turns, challenges, slap validation, server-receipt-time arbitration, penalties, pile awards, timers, and win conditions are controlled by the server. A player who false-slaps away their last card cannot retry the unchanged pile but may attempt the next played card. If an already eliminated player false-slaps, they skip the next two played cards and may try again on the third.

## Requirements

The host computer needs:

- Windows
- Docker Desktop
- WSL 2 for Docker's Linux containers
- Visual Studio Code for development

Players only need a modern web browser.

See [security boundaries](docs/security-boundaries.md) for sensitive-file
exclusions and the distinction between repository ignores and agent read permissions.

## Starting GameHub

Open the project in Visual Studio Code and press:

```text
Ctrl+Shift+B
```

This opens the GameHub control menu:

```text
1. Start locally
2. Start publicly
3. Show status
4. Show recent logs
5. Stop GameHub
Q. Exit controls
```

### Local mode

Local mode stops any existing public tunnel, then starts GameHub at:

```text
http://localhost:3000
```

This mode is intended for development and testing on the host computer.

### Public mode

Public mode starts GameHub and requests a temporary Cloudflare Quick Tunnel.

The host uses:

```text
http://localhost:3000
```

Players use the generated address:

```text
https://example.trycloudflare.com
```

The complete public address is copied to the Windows clipboard and verified before the browser opens. Quick Tunnel addresses are temporary and normally change each time the tunnel starts.

Public mode also gives the detected tunnel address to the server. The host can
stay on localhost; the lobby's **Copy link** button uses the public address for
invites. Connected tabs receive address changes automatically when the server
registration is updated or cleared; copying a link makes no additional server
request. Without a registered public address, it uses the current page address.

## Manual Docker commands

Start locally:

```powershell
docker compose up --build
```

Start with public access:

```powershell
docker compose --profile public up --build
```

Stop and remove the containers and network:

```powershell
docker compose --profile public down
```

## Project structure

GameHub keeps the platform-owned `@masonf539/game-sdk` source as an npm
workspace under `packages/game-sdk`. It contains the shared contracts that
connect GameHub to every game plugin; it is reusable platform code, not a
playable game.

Egyptian War is maintained independently in the
[Egyptian War repository](https://github.com/MasonF539/Egyptian-War) and
installed here as the exact published
`@masonf539/egyptian-war` dependency. Its repository owns the game engine,
tests, documentation, preview media, game-specific audio, markup, styles,
browser controller, and authoritative server session. GameHub loads enabled
game packages from
`gamehub.config.json` (or the `GAMEHUB_GAME_PACKAGES` environment override)
and communicates through the SDK contracts.

```text
GameHub/
├── .vscode/
│   └── tasks.json
├── docs/
│   ├── game-plugin-architecture.md
│   └── plugin-extraction-progress.md
├── public/
│   ├── assets/
│   │   ├── audio/
│   │   │   ├── effects/
│   │   │   └── music/
│   ├── audio.js
│   ├── client.js
│   ├── index.html
│   └── style.css
├── packages/
│   └── game-sdk/
│       ├── src/
│       ├── LICENSE
│       ├── package.json
│       ├── tsconfig.json
│       └── tsconfig.test.json
├── src/
│   ├── failedAttemptLimiter.ts
│   ├── server.integration.test.ts
│   └── server.ts
├── scripts/
│   └── verify-package-artifacts.mjs
├── test/
│   ├── fixtures/
│   │   └── minimal-game-plugin/
│   ├── audio.test.js
│   ├── gameHost.test.js
│   └── gamePicker.test.js
├── .dockerignore
├── .gitignore
├── compose.yaml
├── Dockerfile
├── GameHub.ps1
├── gamehub.config.json
├── LICENSE
├── package.json
├── package-lock.json
├── README.md
├── TODO.md
├── tsconfig.json
└── tsconfig.test.json
```

## Technologies

- TypeScript
- Node.js
- Express
- Socket.IO
- HTML
- JavaScript
- Bootstrap
- Custom CSS
- Docker and Docker Compose
- Cloudflare Quick Tunnels
- PowerShell

## Development dependencies

The declared Node.js >=20 range is the production runtime minimum, matching the
SDK and game packages. Development dependencies can require newer Node versions.

For local development, use Node.js 24.15.0 or later in the Node 24 line, matching
the Docker build. The locked jsdom test dependency supports Node 22.22.2+, Node
24.15.0+, or Node 26+; an older Node installation may run production code but
cannot run this dependency set's development checks reliably.

`npm ci` installs the pinned game release directly. Egyptian War declares the SDK
as a compatible peer dependency so it shares the hub's SDK installation.

Dependencies are installed inside Docker when GameHub builds.

To give Visual Studio Code access to TypeScript definitions and autocomplete without installing Node.js directly on Windows, run:

```powershell
docker run --rm -v "${PWD}:/app" -w /app node:24-alpine npm ci
```

The resulting `node_modules` folder is excluded from Git.

## Current limitations

- Rooms are stored in memory and disappear when the server stops.
- Active-game reconnect recovery is temporary and remains in memory only.
- While disconnected, room and game requests fail immediately instead of queuing for replay; gameplay shortcuts wait for reconnection.
- Quick Tunnels have no uptime guarantee.
- The public address changes when the tunnel restarts.
- Egyptian War is currently the only playable game.
- Accounts, persistent data, and moderation tools have not been implemented.
- A disconnected host has 60 seconds to return before control transfers to a connected player. If no eligible player is available, the room closes.

## Security model

Players send actions to the server, but the server remains responsible for validating rooms, host permissions, game state, timing, and scores.

Anything delivered to a browser can be inspected by that player. Secret values, correct answers, authoritative timers, and score calculations should remain on the server. The public game state therefore does not say whether the pile can currently be slapped.

Other protections:

- Failed join attempts, room creation, and per-connection requests are rate limited, and the number of rooms is capped.
- Saved room sessions (resume tokens) expire after 24 hours.
- Player names must be unique within a room and cannot contain invisible or direction-override characters.
- Pages are served with a Content-Security-Policy and other security headers.

### Settings

These can be set as environment variables (the Docker compose file passes them through):

| Variable | Default | Purpose |
| --- | --- | --- |
| `GAMEHUB_TRUST_CLOUDFLARE_IP` | `false` | Use Cloudflare's `cf-connecting-ip` header to identify visitors. The launcher's Public mode turns this on. Only enable it when GameHub is reached through the tunnel and untrusted people cannot reach port 3000 directly, because otherwise the header can be forged. |
| `GAMEHUB_MAX_ROOMS` | `200` | Maximum number of rooms the server holds at once. |
| `GAMEHUB_PUBLIC_URL` | Unset | Optional public base URL for copied room invites. The Windows Public launcher registers its detected TryCloudflare URL automatically; this override is useful for other launch methods or a fixed domain. |
| `CLOUDFLARED_VERSION` | `latest` | Cloudflare tunnel image tag. Set it to a specific release to pin the tunnel version. |


## Continuous verification

The [verification workflow](.github/workflows/verify.yml) runs on pushes and pull
requests using Node 24 on Linux and Windows. It performs a locked installation,
type checks, the full test suite, and package-artifact verification. Windows also
runs the PowerShell launcher regressions that are skipped on Linux. The workflow
has read-only repository permissions and does not publish packages.


### Personal graphics settings

Settings > Graphics > General Graphics offers background blur, reduced shadows,
simple backgrounds, reduced interface motion, disabled game preview videos, and
reduced transparency. These apply immediately across the interface and save in
your browser. Blur defaults off; the other performance switches are opt-in.
Opaque windows bypass blur while retaining the saved blur choice. Game-Specific
Graphics contains each game's existing visual choices and performance options.


### Bundled Loaded Roulette preview

GameHub includes Loaded Roulette as a reviewed, locked private `vendor/`
tarball. It supports 2-12 players, conventional single-zero betting (including
split, corner, and edge targets), click/drag chips, abbreviated whole-money
inputs, proportional chip stacks, and a shared animated wheel.

From round 2, players receive private card rewards and move through Shop, Card
Theft, Public Effects, Betting, and Final Preparations before the spin and
results. Shops include personal/shared offers, discounts and rerolls; card
hands include active and passive effects, trades and theft interactions. Call
Bank provides loans and repayments. Winners are compared using net balance:
cash minus outstanding debt. Optional late entry and returning-player catch-up
are supported. Roulette remains a bundled preview rather than a new npm release.

Rebuild/start GameHub normally, then select Loaded Roulette in the lobby. After
editing the sibling Loaded-Roulette source, run `npm run update:roulette` from
GameHub, then rebuild/restart. Install source development dependencies with
`npm ci` in Loaded-Roulette once on a fresh checkout. The update helper checks
and tests the source, builds/packs it, refreshes the locked dependency, and checks
a fresh consumer. No npm publication is required.
