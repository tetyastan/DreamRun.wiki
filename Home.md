# Welcome to the DreamRun Wiki!

DreamRun is a modern, web-first visual novel and interactive fiction engine built on **FastAPI** and **Svelte 5**. Unlike traditional visual novel engines that run as standalone desktop applications, DreamRun is fundamentally built around a **client-server architecture**.

## Why DreamRun?

1. **Security & Cheating Prevention (Server-Authoritative)**
   In DreamRun, the player never downloads your game's source code, logic, or secret branches. The frontend only receives the text, images, and audio needed for the *current step*. This makes it impossible for players to reverse-engineer the game state or force unlock achievements on the client side.

2. **Full Power of Python**
   Scenarios are written using `.dreamrun` script files, but they feature native, first-class Python support. Need to integrate a complex combat system, randomize loot, or communicate with a database? You can write raw Python logic directly inside your scene using `[python]` blocks, and seamlessly inject Python variables into your dialogue and audio commands.

3. **Smooth Web Execution**
   By leveraging **FastAPI** for high-performance async serving and **Svelte 5** for reactive, lightning-fast DOM rendering, the engine guarantees a buttery-smooth experience in the browser. Engine features like `Ramp` proxies allow you to mathematically calculate transitions on the backend, which Svelte and the Web Audio API translate into frame-perfect CSS/Audio animations.

4. **Familiar Developer Experience**
   The project ships with its own VS Code extension for syntax highlighting. The custom `.dreamrun` syntax is clean, line-based, and easy to read for writers, while offering raw power for programmers.

## Table of Contents

- [Project Architecture](Project-Architecture.md)
- [Syntax Reference](Syntax-Reference.md)
- [API Reference](API-Reference.md)
- [Deployment Guide](Deployment-Guide.md)
