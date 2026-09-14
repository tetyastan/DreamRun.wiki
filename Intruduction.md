# DreamRun - is a visual novel engine.

It provides everything needed to build an interactive narrative with dialogue, branching choices, layered artwork, background music, sound effects, and dynamic numeric displays — without writing a general-purpose application from scratch.

This page explains what DreamRun is, what problems it solves, how its parts fit together, and how to approach learning it. It is the recommended starting point before reading the syntax or architecture pages.

## What DreamRun Is?
**DreamRun** is three things at once.

1. **A scripting language.** Scenarios are written in `.dreamrun` files. The language is line-based and declarative. You write what should happen. A line like `[image "/bg/hall.png" img_id 0 "/styles/container.css" "/styles/image.css"/]` not only adding image to the game - it's also can add CSS to it. A line like `:hero: > "Where am I?"` produces a dialogue frame with the hero's name and the given text. The engine handles the rest.

2. **A runtime.** A FastAPI backend parses scenario files, executes embedded Python, tracks game state per session, and streams frames to the client. Every decision about what happens next is made on the Python-written server. The client only renders and reports input.

3. **A rendering layer.** A Svelte 5 frontend consumes frames and produces the visible game: text reveal, images transitions, layered sprites, CSS-driven animations, Web Audio playback with sample-accurate looping and ramps, etc.

The three layers communicate through a narrow, well-defined contract: the server sends frames, the client sends input. Nothing else crosses the boundary.

## What Problems DreamRun Solves?
1. **Visual novel logic is repetitive.**

Most visual novels share the same patterns: show a background, display text one line at a time, wait for a click, occasionally branch on a choice, occasionally update a variable, occasionally play a sound.
Writing these patterns by hand in a general-purpose language produces a lot of boilerplate that has nothing to do with the story.

DreamRun turns each pattern into a single declarative tag. A choice is five lines. A conditional branch is three. A subroutine is a [ref] block and a [jump] line. The story becomes the primary content of the file, not the plumbing.

2. **State and rendering tend to leak into each other.**

In many engines, the line between "what the game state is" and "how the game looks" blurs.
A variable that controls the plot also controls the width of a health bar.
A flag that ends a chapter also triggers a CSS animation. DreamRun keeps them separate. The server owns state. The client owns presentation. 

Frames are the only bridge. This means the same story can be rendered with completely different visuals without touching a single .dreamrun file, and the same visuals can serve completely different stories.

3. **Branching and subroutines are hard to keep readable.**

Branches in a linear script tend to nest.
Choices inside choices inside conditionals produce deeply indented files that are hard to follow and easy to break.
Subroutines in a general-purpose language require function definitions that interrupt the flow of the scenario.

DreamRun addresses this in two ways. First, [ref] blocks are visually separated from the main narrative — they can be placed anywhere in the file and are only entered through explicit [jump] or [goto]. Second, [choice] and [if] blocks have a fixed, shallow structure: even if you nest them, the indentation stays readable because the engine does not require deep nesting.

4. **Audio timing is fragile in the browser.**

The HTML5 <audio> element has two persistent problems: it cannot loop gaplessly, and it cannot change volume or pitch smoothly without clicks.
Both matter for a visual novel, where music must loop forever under a scene and fade in or out under a transition.

DreamRun's frontend uses the Web Audio API instead. Looping is sample-accurate. Ramps are scheduled on the audio graph, not driven by JavaScript timers. A fade-out continues correctly even when the browser tab is in the background.

## Who DreamRun Is For?
_**Scenario writers**_ who want to write stories without learning a full programming language.
The .dreamrun syntax is small enough to learn in an afternoon. Python is available when needed, but is not required for most scenes.

_**Engineers**_ who want a small, inspectable foundation to build on. The backend is a handful of Python modules. The frontend is a handful of Svelte components. Every part is replaceable.

_**Designers**_ who want control over presentation without touching logic. CSS files attached to [image] tags let you write animations, transitions, filters, and layouts independently of the story.

### It is a template.
It gives you a working engine and a clean structure. Turning it into a commercial product is a deliberate, documented process — see Production Notes in the README.

## Where to go from here?
- [Project Architecture](Project-Architecture.md) — Dive deeper into how the frontend and backend interact.
- [Syntax Reference](Syntax-Reference.md) — Learn how to write scenarios using the `.dreamrun` language.
- [API Reference](API-Reference.md) — View the REST API endpoints used for client-server communication.
- [Deployment Guide](Deployment-Guide.md) — Learn how to prepare and deploy your visual novel to production.