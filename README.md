# NEON REBOUND: ARENA
A browser-based 3D-styled real-time multiplayer arena prototype for CrazyGames.

## What's included
- Three.js 3D arena, lighting, player avatars, energy pickups and shrinking play zone.
- WebSocket matchmaking, private room codes, join-by-code, player movement, dash, projectile combat, health, eliminations and rematches.
- CrazyGames HTML5 SDK v3 initialization, gameplay start/stop, room data, invite links, join-room listener and instant-multiplayer entry point.
- Responsive desktop and mobile touch controls.

## Free multiplayer hosting (Render)

This repository includes `render.yaml` for a free Render Web Service. The server exposes an HTTP `/health` endpoint and a WebSocket endpoint at `/ws` on the same `PORT`, which is the expected deployment shape for Render.

### Deploy for free

1. Create/sign in to a GitHub account and create a **private** repository named `neon-rebound-arena`.
2. Upload the contents of this project folder to the repository root (so `render.yaml` is at the top level and `server/` is a top-level folder).
3. Create/sign in to Render and choose **New → Blueprint**. Connect GitHub and select `neon-rebound-arena`.
4. Review the Blueprint. Confirm the service plan is **Free**, then apply/deploy. No paid plan is required for this test deployment.
5. When Render shows the service as Live, open `https://YOUR-SERVICE.onrender.com/health`. It should return JSON with `ok: true`.
6. Copy the service hostname and set `config.js` to `wss://YOUR-SERVICE.onrender.com/ws` (keep `/ws`). This `config.js` change is for the CrazyGames game package; the multiplayer server itself does not need a redeploy for a client URL change.
7. Re-zip the game files for CrazyGames after setting the final URL.

### Render free-plan caveats

- Free web services sleep after 15 minutes without inbound traffic; a new connection can take about one minute to wake the service.
- The free service has 750 instance-hours per workspace per calendar month and an ephemeral filesystem. Do not store player accounts or persistent progression on local disk.
- Render may restart free instances. In-memory matches and rooms are lost on restart.
- This is suitable for an initial test, not a guaranteed always-on commercial multiplayer backend. Do not use paid upgrades or add a payment method unless you explicitly decide to.

## Local testing

Terminal 1:
```bash
cd server
npm install
npm start
```

Terminal 2 (from the project root):
```bash
python -m http.server 5173
```

For local play, temporarily set `config.js` to `ws://localhost:10000/ws`, then open `http://localhost:5173` in two browser tabs.

## Controls
- Desktop: WASD move, mouse aim, hold left mouse button to fire, Space to dash.
- Mobile: left virtual stick moves, right virtual stick aims, DASH button dashes. Tap/hold the arena to fire.

## Current prototype limitations / release blockers
- This is an MVP foundation, not a production-ready launch candidate.
- Render server must be deployed and `config.js` must contain its final `wss://.../ws` URL before real online matches can work.
- No persistent database, account progression, anti-cheat service, region selection, chat, or moderation system.
- Server currently uses in-memory rooms and match state; restarting the server ends all rooms.
- CrazyGames SDK v3 integration is included, but must be tested with CrazyGames' QA Tool and portal build.
- Three.js is loaded from jsDelivr CDN, so the game needs internet access and this external dependency should be validated against CrazyGames' current policy and load performance.
- No ads are integrated; Basic Launch does not allow ads. Full Launch ad integration should be added only after gameplay and SDK QA.

## CrazyGames submission checklist
1. Deploy and load-test the WSS game server.
2. Replace the WebSocket URL and test 2–12 real clients, private invites, disconnects, match end and rematch.
3. Host the game over HTTPS and test desktop, mobile, iframe and fullscreen resolutions.
4. Run the CrazyGames QA Tool; verify SDK v3 initialization, gameplay events, room updates, invite links, join-room listener and instant multiplayer.
5. Create original cover art and gameplay trailer; provide English title, description and controls.
6. Submit at https://developer.crazygames.com/ and complete the review process.

## Suggested metadata
Title: NEON REBOUND: ARENA
Short description: Dash, collect energy and blast rivals in a fast 3D neon arena. Play solo or invite friends to a private room.
Category: .io / Action / Multiplayer
Lobby size: 12

## Build validation performed
- JavaScript syntax checks passed for `client.js` and `server/server.js` using Node.js 22.
- Dependency installation was attempted in this environment but did not complete before timeout; the WebSocket server has therefore not been launched or load-tested here.
- No real multi-client gameplay test or CrazyGames QA Tool run has been performed yet.
