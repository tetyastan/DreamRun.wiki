# API Reference

The FastAPI backend exposes a minimal set of REST endpoints for the frontend to consume. Session state is entirely managed on the backend.

## Endpoints

### `POST /api/game/start`
Creates a fresh session and returns the first batch of frames for `index.dreamrun`.

**Response:**
```json
{
  "session_id": "uuid",
  "steps": [ ... ],
  "variables": { ... }
}
```

### `POST /api/game/next`
Advances the current session by one prefetch window.
Rate-limited by `MINIMUM_READ_TIME` (default 0.6s) to prevent clients from burning through frames.

**Headers:**
`X-Session-ID`: The session UUID

**Response:**
```json
{
  "steps": [ ... ],
  "variables": { ... }
}
```

### `POST /api/game/choice`
Resolves a `[choice]` block by injecting the selected branch's steps ahead of the current pointer.
Rate-limited by `MINIMUM_CHOICE_DELAY` (default 0.1s).

**Headers:**
`X-Session-ID`: The session UUID

**Payload:**
```json
{
  "choice_index": 0
}
```

**Response:**
```json
{
  "steps": [ ... ],
  "variables": { ... }
}
```

## Session Lifecycle
- The backend stores active sessions in the `SESSIONS` memory dictionary (in `src/config.py`).
- Variables in the Python environment are automatically extracted and passed to the frontend in the `variables` key, stripping out internal types (like `Character` classes).
- The `steps` array contains parsed commands for the frontend to render (e.g., dialogues, image layers, audio tracks).
