# DreamRun

DreamRun is a visual novel engine. It provides everything needed to build an interactive narrative with dialogue, branching choices, layered artwork, background music, sound effects, and dynamic numeric displays — without writing a general-purpose application from scratch.

This page explains what DreamRun is, what problems it solves, how its parts fit together, and how to approach learning it.

## What DreamRun Is

**DreamRun** is three things at once.

1. **A scripting language.** Scenarios are written in `.dreamrun` files. The language is line-based and declarative. A line like `[image show "/bg/hall.png" img_id 0 "/styles/container.css" "/styles/image.css"/]` adds an image with attached CSS. A line like `:hero: > "Where am I?"` produces a dialogue frame with the hero's name and the given text. The engine handles the rest.

2. **A compiler and runtime.** On session start, the server compiles the entire scenario graph into a **flat array of steps**. Every `[ref]`, `[jump]`, `[goto]`, `[choice]` branch, and `[next]` act transition is resolved to an absolute index in this array. The runtime walks the array one step at a time, executes embedded TypeScript and Python blocks, and streams visible frames to the client.

3. **A rendering layer.** A Svelte 5 frontend consumes frames and produces the visible game: text reveal, image transitions, layered sprites, CSS-driven animations, and Web Audio playback with sample-accurate looping and ramps.

The three layers communicate through a narrow, well-defined contract: the server sends frames, the client sends input. Nothing else crosses the boundary.

## What Problems DreamRun Solves

**1. Visual novel logic is repetitive.**

Most visual novels share the same patterns: show a background, display text one line at a time, wait for a click, occasionally branch on a choice, occasionally update a variable, occasionally play a sound. Writing these patterns by hand in a general-purpose language produces boilerplate that has nothing to do with the story.

DreamRun turns each pattern into a single declarative tag. A choice is five lines. A conditional branch is three. A subroutine is a `[ref]` block and a `[jump]` line. The story becomes the primary content of the file, not the plumbing.

**2. State and rendering tend to leak into each other.**

DreamRun keeps them separate. The server owns state and the current position in the scenario. The client owns presentation. Frames are the only bridge. The same story can be rendered with completely different visuals without touching a single `.dreamrun` file, and the same visuals can serve different stories.

**3. Branching and subroutines are hard to keep readable.**

Branches in a linear script tend to nest. Choices inside choices inside conditionals produce deeply indented files that are hard to follow.

DreamRun addresses this by compiling the entire act graph into one flat array. `[ref]` blocks are visually separated from the main narrative. `[choice]` and `[if]` blocks keep a shallow, fixed structure. The compiler rewrites every transition to an absolute index, so the runtime never has to deal with nested scopes.

**4. Audio timing is fragile in the browser.**

The HTML5 `<audio>` element cannot loop gaplessly and cannot change volume or pitch smoothly without clicks. DreamRun uses the Web Audio API instead. Looping is sample-accurate. Ramps are scheduled on the audio graph, not driven by JavaScript timers.

**5. Save files that drift out of sync with the scene.**

Because the runtime walks a flat array whose shape never changes at runtime, a save is just a cursor plus variables. On load, the server replays the scenario from the beginning to that cursor, collecting every audio and image command along the way. The client receives the resulting journal and rebuilds its state by executing it. There is no separate "current scene" snapshot to maintain and no possibility of a save pointing at the wrong frame.

## Who DreamRun Is For

**Scenario writers** who want to write stories without learning a full programming language. The `.dreamrun` syntax is small enough to learn in an afternoon. TypeScript and Python are available when needed, but are not required for most scenes.

**Engineers** who want a small, inspectable foundation to build on. The server is a handful of modules — parser, compiler, executor, save manager. The client is a handful of Svelte components. Every part is replaceable.

**Designers** who want control over presentation without touching logic. CSS files attached to `[image]` tags let you write animations, transitions, filters, and layouts independently of the story.

It is a template. Turning it into a commercial product is a deliberate, documented process.

## Where to go from here

- [Project-Architecture](Project Architecture) — How the compiler, runtime, and client interact.
- [Syntax-Reference](Syntax Reference) — How to write scenarios using the `.dreamrun` language.
- [API-Reference](API Reference) — WebSocket protocol used for client-server communication.
- [Deployment-Guide](Deployment Guide) — How to prepare and deploy your visual novel.