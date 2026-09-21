# Deployment Guide

DreamRun is a template engine. Turning it into a commercial product is a deliberate, documented process. Observe the following recommendations before deployment.

## Production configuration

**1. WebSocket endpoint and reverse proxy.**
The game runs entirely over a WebSocket at `/api/game`. Make sure your reverse proxy (Nginx, Caddy, etc.) is configured to forward `Upgrade: websocket` requests to the Node.js process. Most proxies require explicit configuration for long-lived connections:

```
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
proxy_read_timeout 3600s;
```

**2. Session storage.**
Sessions live in an in-memory `Map` and are dropped when their socket closes. In production, if you want sessions to survive a server restart or to be shared across multiple processes, replace `sessions.ts` with Redis or a database.

**3. Save storage.**
By default, saves are written to `.saves.json` in the project root — a development convenience. Replace `saves.ts` with a database keyed on `ownerId` and slot number. The interface (`putSave`, `getSave`, `listSaves`, `deleteSave`) is deliberately narrow so a real store can be swapped in without touching the rest of the server.

**4. Static assets.**
Serve `/static/assets/` from a CDN or reverse proxy. The server only needs to validate that a file exists at compile time; it does not stream the asset itself.

**5. HTTPS.**
The WebSocket should be `wss://` in production. `ws://` works in development but is blocked by browsers on secure origins.

**6. Python sandboxing.**
`[python]` blocks execute in Pyodide, a browser-side WASM sandbox. They do **not** run on the server, so they cannot touch the filesystem or the network beyond what a browser page can. If you later move Python execution server-side, make sure it runs in a restricted context.

## Building the frontend

```
npm run build
```

The output is a SvelteKit server build. The WebSocket gateway (`ws_bootstrap.ts`) must be attached to the underlying HTTP server. In development this is done by a Vite plugin; in production you need a custom `server.js` that imports the built handler and calls `attachGameSocket(httpServer)` before listening.

A minimal production entry point:

```
import { handler } from './build/handler.js';
import { createServer } from 'node:http';
import { attachGameSocket } from './build/server/ws_bootstrap.js';

const httpServer = createServer(handler);
attachGameSocket(httpServer);
httpServer.listen(3000, () => {
    console.log('DreamRun listening on :3000');
});
```

## Compile-time cost

The compiler walks every reachable act once per server process and caches the result by source hash. Compilation is cheap for scenarios up to a few thousand steps. If you are deploying a very large scenario and want to avoid recompiling on every fresh process, persist the compiled graph to disk or a database and load it by hash on boot.

## Security notes

- **`[ts]` blocks execute as JavaScript in the server process.** They have access to the runtime environment, the session, and everything the server can reach. Only load scenarios from authors you trust.
- **`[python]` blocks execute in a browser-side WASM sandbox.** They cannot reach the server or the filesystem.
- **Save files are encrypted with a static project key.** This is tamper resistance, not confidentiality: anyone with the source can forge a save. If you need real integrity, replace `save_crypto.ts` with a per-user key derived from an authentication token.