# Project Architecture

DreamRun consists of three strictly separated layers: a compiler, a runtime, and a renderer. They communicate through a narrow contract, and nothing else crosses the boundary.

## Backend (SvelteKit)

The backend is a SvelteKit server running on Node.js. It owns the scenario, executes embedded code, and drives the runtime.

**Compiler.** On the first session start, `compiler.ts` walks the act graph from `index.dreamrun`, parses every reachable `.dreamrun` file, and lays all steps into a **single flat array**. Every transition is rewritten to an absolute index:

- `[jump ref]` becomes `[jump N]`, where `N` is the index of the ref body. The runtime pushes `cursor + 1` onto a return stack before jumping.
- `[goto ref]` becomes `[goto N]` without a return frame.
- `[next "act"]` becomes `[goto N]` pointing at the first step of the next act.
- `[choice]` branches become contiguous segments of the same array; the choice step stores each branch's start address and a single `after` address.
- `[if]` / `[elif]` / `[else]` branches are handled identically.
- `[ref]` blocks disappear as a concept. Their bodies are laid out at the end of the flat array, followed by a `return` step that pops the return stack.

The result is deterministic given the same source files. This is what makes save/load trivial: a saved cursor is a stable pointer into a shape that never changes at runtime.

**Executor.** `executor.ts` walks the flat array one step at a time. Server-side effects (`[ts]`, `[python]`, `[config]`) execute synchronously or asynchronously and are awaited. Visible frames (dialogue, choice, pause) are collected and returned one at a time. The cursor stays in lockstep with the client.

**Session State.** Active sessions live in an in-memory `Map` keyed by UUID. Each session holds the compiled script reference, the cursor, the return stack, the runtime environment, and the choices recorded during this playthrough. Sessions are dropped when their WebSocket closes.

**Validation.** `[image]` and `[audio]` tags check that the referenced asset exists on disk before emitting a command. A missing asset raises a structured error before the frame reaches the client.

**Save storage.** `.dreamsave` files are AES-GCM-encrypted blobs written to `.saves.json` in the project root during development. The interface is a narrow `putSave` / `getSave` / `listSaves` / `deleteSave` API so that a database can be swapped in for production.

**Key tech:** Node.js, SvelteKit, TypeScript, Pyodide (for `[python]` blocks).

## Frontend (Svelte 5)

The frontend is a presentation layer that renders whatever the backend streams to it.

**Visuals.** Dialogue boxes, sprites, backgrounds, and CSS styling. Image layers are ordered by their `layer` field and rendered as DOM nodes with classes derived from their attached stylesheet filenames.

**Audio.** Sample-accurate playback via the Web Audio API. Volume and pitch ramps are scheduled on the audio graph, not driven by JavaScript timers. The audio manager is driven entirely by a journal of commands sent by the server after a save is loaded.

**State Management.** Talks to the server over a single WebSocket. There are no HTTP calls for gameplay. The client sends `advance`, `choice`, `save`, `load`, `list_saves`, and `identify` messages; the server sends `session`, `frame`, `end`, `saved`, `loaded`, `saves_list`, and `error`.

**Key tech:** Svelte 5 (Runes), Vite, Web Audio API.

## The Boundary

The three layers communicate through a narrow contract. The server sends frames; the client sends input. Nothing else crosses the boundary. The same story can be rendered with completely different visuals without touching a single `.dreamrun` file, and the same visuals can serve completely different stories.