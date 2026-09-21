# DreamRun Syntax Reference

DreamRun uses a custom line-based, declarative scripting language. Files have the `.dreamrun` extension.

## Comments

- `##` for section comments.
- `#` for standard comments.

## Dialogue

Dialogue lines are denoted by the `>` character.

**Anonymous dialogue:**

```
> "Hello, world!"
```

**Named speaker:**

```
Alice > "Hi there!"
```

**Speaker via variable (Character object or string):**

```
:hero: > "I'm ready!"
```

Where `hero` is a variable in the runtime environment, often a `Character("Name")` object.

**String interpolation:**

Variables from the runtime environment can be injected into dialogue using `{variable}` syntax.

```
[ts "player_name = 'listovka02'" /]
> "Hello, {player_name}!"
```

## Logic and Control Flow

**TypeScript blocks:**

Full TypeScript can be written between `[ts]` and `[/ts]`. Variables are saved to the session environment.

```
[ts]
hero = new Character('Hero', { hp: 100 })
theme_music = '/audio/ambient.wav'
[/ts]
```

**Inline TypeScript:**

```
[ts "hero.hp -= 10" /]
```

**Python blocks:**

Python runs in a browser-side Pyodide sandbox and shares the same environment as TypeScript. Variables assigned at the top level are copied back to the JS env after the block finishes.

```
[python "hero.gold += 50" /]
```

```
[python]
hero.hp = max(0, hero.hp - 25)
hero.flags.append('wounded')
[/python]
```

**Conditionals:**

```
[if hero.hp > 50]
  > "I feel great."
[elif hero.hp > 20]
  > "I'm a bit hurt."
[else]
  > "I'm in danger."
[/if]
```

**Labels and jumps:**

```
[ref subroutine]
> "Inside subroutine."
[/ref]

[jump subroutine]  ## Pushes to return stack and comes back
[goto subroutine]  ## Unconditional jump, no return
```

The compiler resolves both to absolute indices in the flat step array. A `[ref]` body is emitted at the end of the array, followed by an implicit return step that pops the return stack.

## Choices

Choices wait for player input before continuing.

```
[choice]
  [answer "Go left"]
    > "You went left."
  [/answer]
  [answer "Go right"]
    > "You went right."
  [/answer]
[/choice]
```

Each `[answer]` branch becomes a contiguous segment of the flat step array. The choice step stores only the start address of each branch and a shared `after` address where all branches converge.

## Media and Engine Commands

**Images (multi-layered):**

```
[image show "/bg/room.png" bg_id 0 "/styles/viewport.css" "none" /]
[image modify "/bg/room_dark.png" bg_id 0 "/styles/viewport.css" "none" /]
[image hide bg_id /]
```

Paths are resolved relative to `/assets/`. Missing files raise a structured error before the frame reaches the client. Layers are ordered by the integer passed as the third argument.

**Next act:**

```
[next "chapter2.dreamrun" /]
```

The compiler resolves this to a `goto` pointing at the first step of the next act in the flat array. Every reachable act is compiled into the same array; there is no per-act loading at runtime.

**Config override:**

```
[config "custom_vars" /]
```

Loads a `.ts` config file from `static/config/` into the runtime environment. The file's named exports are merged into `env`.

**Pausing:**

```
[pause 1000 /]
[pause 1000 block /]
```

Pauses execution for the given number of milliseconds. The `block` modifier prevents the player from advancing until the pause finishes.

**Pass:**

```
[pass /]
```

Deliberate no-op.

## Audio and Ramp Transitions

Audio commands take the form `[audio action path/id options /]`.

**The Ramp object:**

`Ramp(to_value, duration_ms, from_value)` is a numeric proxy that carries an animation duration. It behaves like a number in arithmetic and comparisons, but serializes to `{ from, to, duration_ms }` when passed to the client.

```
[ts "fade_in = new Ramp(1.0, 3000, 0.0)" /]

[audio music "/audio/bgm.mp3" my_bgm_track {fade_in} 1.0 /]
[audio modify my_bgm_track 0.5 1.0 /]
[audio stop my_bgm_track /]
```

Actions: `sound`, `music`, `modify`, `pause`, `resume`, `stop`.

Audio commands issued between two visible frames are attached to the next visible frame and applied by the client in order. They are also recorded during save replay so that loading a save reconstructs the exact audio state.