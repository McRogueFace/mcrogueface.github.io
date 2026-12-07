---
title: Mouse
layout: default
mcrf:
  objects:
    - Mouse
  diataxis: reference
  source: generated
  verified: 0.5.0
  verified_commit: ""
---

# Mouse

{% raw %}Mouse state singleton for reading button/position state and controlling cursor visibility{% endraw %}

## Properties

| Property | Description |
| --- | --- |
| `capture` | {% raw %}The drawable holding the mouse capture, or None (Drawable \| None, read-only). A press that a drawable's on_click takes captures the mouse for it: until every button it took is released, it receives every button press and release through on_click and every motion through on_move, wherever the pointer is (other drawables still get their hover callbacks; the wheel is not captured). A release made over it reaches its on_cell_click too, as any click does; one made elsewhere reaches on_click only. A release the window never receives is delivered to it, at the last known position, on the next press of that button or when the window loses focus. Not the same as grabbed, which confines the cursor to the window.{% endraw %} |
| `grabbed` | {% raw %}Whether the mouse cursor is confined to the window (default: False).{% endraw %} |
| `left` | {% raw %}True if left mouse button is currently pressed (read-only).{% endraw %} |
| `middle` | {% raw %}True if middle mouse button is currently pressed (read-only).{% endraw %} |
| `pos` | {% raw %}Mouse position as a Vector in game coordinates, as of the last mouse event, real or injected by automation (read-only).{% endraw %} |
| `right` | {% raw %}True if right mouse button is currently pressed (read-only).{% endraw %} |
| `visible` | {% raw %}Whether the mouse cursor is visible (default: True).{% endraw %} |
| `x` | {% raw %}Mouse X position in game coordinates, as of the last mouse event, real or injected by automation (read-only).{% endraw %} |
| `y` | {% raw %}Mouse Y position in game coordinates, as of the last mouse event, real or injected by automation (read-only).{% endraw %} |
