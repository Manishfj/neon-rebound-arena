# NEON REBOUND ARENA server

Node.js WebSocket game server. The same HTTP server exposes `/health` for hosting health checks and `/ws` for WebSocket clients.

## Local run

```bash
npm install
npm start
```

The server listens on `0.0.0.0:$PORT` (defaults to `10000`). Health check: `http://localhost:10000/health`; WebSocket: `ws://localhost:10000/ws`.

## Render

The repository-root `render.yaml` is a Render Blueprint. It sets the service root to `server`, installs dependencies, starts `npm start`, and configures `/health`. Render terminates TLS, so clients must connect using `wss://YOUR-SERVICE.onrender.com/ws`.
