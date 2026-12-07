---
title: Keyboard
layout: default
mcrf:
  objects:
    - Keyboard
  diataxis: reference
  source: generated
  verified: 0.5.0
  verified_commit: ""
---

# Keyboard

{% raw %}Keyboard()

Keyboard state singleton. Use the existing mcrfpy.keyboard instance rather than constructing one.

keyboard[key: Key | int | str] -> bool: is the key held right now? key is a mcrfpy.Key, its integer value or a key name (keyboard[mcrfpy.Key.A], keyboard["A"]). Read-only.
keyboard.pressed -> frozenset[Key]: every held key.
keyboard.shift / ctrl / alt / system: the modifiers carried by the key event being handled.

Held state is derived from the engine's key event stream (PRESSED sets, RELEASED clears, REPEATED changes nothing), not polled from the hardware, so automation.keyDown/keyUp, headless runs and the web backend agree. It is updated before on_key runs, is not scene-specific, and is cleared when the window loses focus (no RELEASED is dispatched to on_key for those keys). Keys a developer tool takes are not held for the game: nothing is held while the ImGui console has the keyboard, the held set is cleared when it takes the keyboard, and the console/explorer/profiler hotkeys never count.{% endraw %}

## Properties

| Property | Description |
| --- | --- |
| `alt` | {% raw %}(bool, read-only) True if Alt was held for the key event being handled. See shift.{% endraw %} |
| `ctrl` | {% raw %}(bool, read-only) True if Control was held for the key event being handled. See shift.{% endraw %} |
| `pressed` | {% raw %}Every key held right now (frozenset of Key, read-only). Same state as keyboard[key]: built from the key events the game receives, cleared on focus loss and when the ImGui console takes the keyboard.{% endraw %} |
| `shift` | {% raw %}(bool, read-only) True if Shift was held for the key event being handled. Read from the event stream, so it is correct inside on_key, for synthesized events and in headless runs.{% endraw %} |
| `system` | {% raw %}(bool, read-only) True if the System key (Win/Cmd) was held for the key event being handled. See shift.{% endraw %} |
