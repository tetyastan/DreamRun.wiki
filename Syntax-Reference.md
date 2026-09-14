# DreamRun Syntax Reference

DreamRun uses a custom line-based, declarative scripting language. Files have the `.dreamrun` extension.
As mentioned in the Introduction, DreamRun turns repetitive visual novel logic into single declarative tags, making the story the primary content of the file.

## Comments
- `##` for section comments.
- `#` for standard comments.

## Dialogue
Dialogue lines are denoted by the `>` character before the string.

**Anonymous dialogue:**
```dreamrun
> "Hello, world!"
```

**Named speaker:**
```dreamrun
Alice > "Hi there!"
```

**Speaker via Python Variable (Character object or string):**
```dreamrun
:hero: > "I'm ready!"
```
*(Where `hero` is a variable in the Python environment, often a `Character("Name")` object).*

**String Interpolation:**
Variables from the Python environment can be injected into dialogue using `{variable}` syntax.
```dreamrun
[python "player_name = 'listovka02'" /]
> "Hello, {player_name}!"
```

## Logic & Control Flow

**Python Blocks:**
Full Python code can be written between `[python]` and `[/python]`. Variables are saved to the session environment.
```dreamrun
[python]
# Setup native characters and variables
from src.core import Character
hero = Character("Hero", hp=100)
theme_music = "/audio/ambient.wav"
[/python]
```

**Inline Python:**
```dreamrun
[python "hero.hp -= 10" /]
```

**Conditionals:**
```dreamrun
[if hero.hp > 50]
  > "I feel great."
[elif hero.hp > 20]
  > "I'm a bit hurt."
[else]
  > "I'm in danger."
[/if]
```

**Labels and Jumps:**
```dreamrun
[ref subroutine]
> "Inside subroutine."
[/ref]

[jump subroutine] ## Pushes to return stack and comes back
[goto subroutine] ## Unconditional jump, no return
```

## Choices
Choices wait for player input before continuing.
```dreamrun
[choice]
  [answer "Go left"]
    > "You went left."
  [/answer]
  [answer "Go right"]
    > "You went right."
  [/answer]
[/choice]
```

## Media & Engine Commands

**Images (Multi-layered):**
Images support layers and custom CSS styles. Paths must be absolute or relative to the `/assets/` directory. Variables can be passed using curly braces `{variable}` without quotes.
```dreamrun
[image show "/bg/room.png" bg_id 0 "/styles/viewport.css" "none" /]
[image modify "/bg/room_dark.png" bg_id 0 "/styles/viewport.css" "none" /]
[image hide bg_id /]
```

**Next Act:**
Swaps the entire script file.
```dreamrun
[next "chapter2.dreamrun" /]
```

**Config override:**
Loads a Python configuration script into the environment (evaluates the python code and updates `env`).
```dreamrun
[config "custom_vars.py" /]
```

**Pausing:**
Pause execution for a specific duration in milliseconds. The `block` modifier stops the player from advancing until the pause finishes.
```dreamrun
[pause 1000 block /]
```

**Pass:**
Deliberate no-op.
```dreamrun
[pass /]
```

## Audio & Ramp Transitions

Audio commands take the format `[audio action path/id options /]`.
Variables can be passed using curly braces `{variable}` without quotes.

**The `Ramp` Object:**
`Ramp(to_value, duration_ms, from_value=None)` is a native proxy object for smooth numeric transitions. It acts as a float in python but passes animation durations to the frontend!

```dreamrun
[python]
fade_in = Ramp(1.0, 3000, 0.0) # Fade to 1.0 over 3 seconds starting from 0.0
[/python]

# Start music using Ramp for volume
[audio music "/audio/bgm.mp3" my_bgm_track {fade_in} 1.0 /]

# Later modify the volume (using a standard float or another Ramp)
[audio modify my_bgm_track 0.5 1.0 /]

[audio stop my_bgm_track /]
```
Actions: `sound`, `music`, `modify`, `pause`, `resume`, `stop`.
