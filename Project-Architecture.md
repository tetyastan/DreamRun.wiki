# Project Architecture

DreamRun consists of two strictly decoupled components communicating over HTTP. As highlighted in the Introduction, the architecture is **server-authoritative**: the server owns the state, the client owns the presentation, and frames are the only bridge.

## Backend (FastAPI)
The backend acts as the sole source of truth:
- **Parser & Runtime:** Parses `.dreamrun` scripts into an AST-like step sequence and executes Python blocks securely within a managed sandbox/environment.
- **Session State:** Maintains active sessions (variables, references, current node, execution history, return stack). Every decision about what happens next is made on the server.
- **Validation:** Strictly checks that all requested assets (`/assets/...`) exist on the disk *before* pushing them to the client, throwing HTTP 422 if assets are missing.
- **Rate-Limiting:** Enforces `MINIMUM_READ_TIME` and `MINIMUM_CHOICE_DELAY` to prevent clients from skipping through the game at bot-like speeds.

**Key tech:** Python 3.10+, FastAPI, Uvicorn.

## Frontend (Svelte 5)
The frontend is a presentation layer designed to smoothly render whatever instructions the backend streams to it:
- **Visuals:** Renders dialogue boxes, sprites, backgrounds, and CSS styling.
- **Audio:** Handles sample-accurate audio playback via the Web Audio API, decoding `Ramp` models into smooth gain/pitch fade animations without relying on JavaScript timers.
- **State Management:** Requests the next frame (`/api/game/next`) or submits input (`/api/game/choice`). It has no knowledge of the overarching scenario or secret branches.

**Key tech:** Node.js, Svelte 5, Vite, Web Audio API.

## The Boundary
The three layers (Scripting, Runtime, Rendering) communicate through a narrow, well-defined contract. Nothing else crosses the boundary. This means the same story can be rendered with completely different visuals without touching a single `.dreamrun` file, and the same visuals can serve completely different stories.
