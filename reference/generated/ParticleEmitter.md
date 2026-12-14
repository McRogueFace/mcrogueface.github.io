---
title: ParticleEmitter
layout: default
mcrf:
  objects:
    - ParticleEmitter
  diataxis: reference
  source: generated
  verified: 0.6.0
  verified_commit: ""
---

# ParticleEmitter {% include api_badge.html kind="added" version="0.5.1-dev" %}

{% raw %}ParticleEmitter(pos=None, rate=10.0, lifetime=1.0, velocity_min=(0, 0), velocity_max=(0, 0), acceleration=(0, 0), color_start=(255, 255, 255, 255), color_end=(255, 255, 255, 0), size_start=4.0, size_end=4.0, max_particles=1000, seed=None, blend='alpha', texture=None, sprite_index=0, emitting=True, **kwargs)

A 2D particle emitter: a point source of short-lived quads, drawn in one batched draw call.

Particles are simulated on the simulation clock (mcrfpy.step() / the realtime frame), not on
render, and live in the parent's coordinate space: moving the emitter leaves a trail. With a
seed, the same sequence of steps gives identical particles.

Args:
    pos (tuple, optional): Emission point as (x, y). Default: (0, 0)
    rate (float, optional): Particles emitted per second while emitting. Default: 10
    lifetime (float | tuple, optional): Seconds a particle lives, or a (min, max) range. Default: 1.0
    velocity_min (tuple, optional): Lower corner of the initial velocity box, pixels/second. Default: (0, 0)
    velocity_max (tuple, optional): Upper corner of the initial velocity box, pixels/second. Default: (0, 0)
    acceleration (tuple, optional): Constant acceleration (gravity), pixels/second^2. Default: (0, 0)
    color_start (Color, optional): Color at birth. Default: opaque white
    color_end (Color, optional): Color at death (linear blend). Default: transparent white
    size_start (float, optional): Quad edge length in pixels at birth. Default: 4
    size_end (float, optional): Quad edge length in pixels at death. Default: 4
    max_particles (int, optional): Hard cap on live particles; emission beyond it is dropped. Default: 1000
    seed (int, optional): RNG seed (0..2**32-1). Default: None (derived from the engine seed; readable back)
    blend (str, optional): 'alpha' or 'add'. Default: 'alpha'
    texture (Texture, optional): Sprite sheet for textured particles. Default: None (solid quads)
    sprite_index (int, optional): Sprite within texture. Default: 0
    emitting (bool, optional): Whether rate emission starts enabled. Default: True

Keyword Args:
    visible (bool): Visibility state. Default: True
    opacity (float): Opacity (0.0-1.0), multiplies every particle's alpha. Default: 1.0
    z_index (int): Rendering order. Default: 0
    name (str): Element name for finding. Default: None
    parent (Frame | Scene): Attach to this parent's children. Default: None

Attributes:
    particle_count (int): Live particles (read-only)
    emitting (bool): Whether rate emission is on (read-only; use start()/stop())
{% endraw %}

## Properties

| Property | Description |
| --- | --- |
| `acceleration` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Constant acceleration applied to every live particle, pixels/second^2 (Vector).{% endraw %} |
| `blend` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Blend mode (str): 'alpha' or 'add'.{% endraw %} |
| `bounds` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Axis-aligned bounding box (tuple, read-only) as a (pos, size) pair of Vectors: (Vector(x, y), Vector(width, height)). It is the box the object covers, in its parent's coordinates, and its corner is not always pos: a Frame, Sprite, Grid or Viewport3D starts at pos; a Circle or Arc is centred on pos (the outline or thickness included); a Line's box surrounds its endpoints widened by thickness, around pos (its midpoint); a Caption's box is its glyphs, which start past pos by their bearing. A click inside the box, on the shape, hits it.{% endraw %} |
| `color_end` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Particle color at death; linearly blended from color_start (Color).{% endraw %} |
| `color_start` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Particle color at birth (Color).{% endraw %} |
| `emitting` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Whether rate emission is on (bool, read-only). Use start() / stop().{% endraw %} |
| `global_bounds` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Axis-aligned bounding box in screen coordinates (tuple, read-only) as a (pos, size) pair of Vectors: (Vector(x, y), Vector(width, height)). It is bounds moved by the parent chain's offset, so with no parent it equals bounds.{% endraw %} |
| `global_position` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Global screen position (read-only). Calculates absolute position by walking up the parent chain.{% endraw %} |
| `hovered` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Whether mouse is currently over this element (read-only). Updated automatically by the engine during mouse movement.{% endraw %} |
| `lifetime` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Particle lifetime range in seconds (tuple[float, float]). Assign a number or a (min, max) pair with 0 < min <= max; applies to particles emitted afterwards.{% endraw %} |
| `max_particles` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Hard cap on live particles (int, 1..1000000). Emission beyond the cap is dropped; lowering it below particle_count removes the excess.{% endraw %} |
| `name` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Name for finding this element (str).{% endraw %} |
| `on_click` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Callable executed when object is clicked. Function receives (pos: Vector, button: MouseButton, action: InputState).{% endraw %} |
| `on_enter` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Callback for mouse enter events. Called with (pos: Vector) when mouse enters this element's bounds.{% endraw %} |
| `on_exit` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Callback for mouse exit events. Called with (pos: Vector) when mouse leaves this element's bounds.{% endraw %} |
| `on_move` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Callback for mouse movement within bounds. Called with (pos: Vector) for each mouse movement while inside. Performance note: Called frequently during movement - keep handlers fast.{% endraw %} |
| `opacity` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Opacity level (0.0 = transparent, 1.0 = opaque). Automatically clamped to valid range [0.0, 1.0].{% endraw %} |
| `parent` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Parent drawable. Get: Returns the parent Frame/Grid if nested, or None if at scene level. Set: Assign a Frame/Grid to reparent, or None to remove from parent.{% endraw %} |
| `particle_count` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Number of live particles (int, read-only).{% endraw %} |
| `pos` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Emission point (Vector). Live particles do not move with it.{% endraw %} |
| `rate` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Particles emitted per second while emitting (float, >= 0).{% endraw %} |
| `seed` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}RNG seed (int, 0..4294967295). Assigning restarts the random sequence.{% endraw %} |
| `size_end` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Quad edge length in pixels at death (float, >= 0).{% endraw %} |
| `size_start` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Quad edge length in pixels at birth (float, >= 0).{% endraw %} |
| `sprite_index` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Sprite within texture drawn for every particle (int).{% endraw %} |
| `texture` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Sprite sheet for textured particles (Texture \| None). None draws solid quads.{% endraw %} |
| `velocity_max` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Upper corner of the initial velocity box in pixels/second (Vector).{% endraw %} |
| `velocity_min` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Lower corner of the initial velocity box in pixels/second (Vector).{% endraw %} |
| `visible` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Whether the object is visible (bool). Invisible objects are not rendered or clickable.{% endraw %} |
| `x` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}X coordinate of the emission point (float).{% endraw %} |
| `y` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Y coordinate of the emission point (float).{% endraw %} |
| `z_index` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Z-order for rendering (int). Lower values are rendered first.{% endraw %} |

## Methods

### `animate(property: str, target: Any, duration: float, easing=None, delta=False, loop=False, callback=None, conflict_mode='replace') -> Animation` {% include api_badge.html kind="added" version="0.5.1-dev" %}

{% raw %}animate(property: str, target: Any, duration: float, easing=None, delta=False, loop=False, callback=None, conflict_mode='replace') -> Animation

Create and start an animation on this drawable's property.

Args:
    property: Name of the attribute to animate (e.g., 'x', 'pos', 'fill_color', 'opacity'), or one channel of a Color attribute ('fill_color.r')
    target: Target value, of the attribute's type: a number, a Vector or (x, y), a Color, (r, g, b[, a]) or a color string, an int (or list of ints to step through), or a str
    duration: Animation duration in seconds
    easing: Easing function: Easing enum value, string name, or None for linear
    delta: If True, target is relative to current value; if False, target is absolute
    loop: If True, animation repeats from start when it reaches the end (default False)
    callback: Optional callable invoked when animation completes (not called for looping animations)
    conflict_mode: 'replace' (default), 'queue', or 'error' if property already animating

Returns:
    Animation object for monitoring progress

Raises:
    ValueError: If the name is not an animatable attribute of this drawable

Raises:
    TypeError: If the target is not of the attribute's type

Note:
    This is a convenience method that creates an Animation, starts it, and adds it to the AnimationManager.

Note:
    A Grid camera value (zoom, size, center) whose END value is outside its limits raises ValueError; an elastic or back easing that overshoots a limit shows the limit value for those ticks, then rejoins its curve.
{% endraw %}

### `burst(count: int) -> int` {% include api_badge.html kind="added" version="0.5.1-dev" %}

{% raw %}burst(count: int) -> int

Emit count particles immediately, whether or not rate emission is on.

Args:
    count: Number of particles to emit (>= 0)

Returns:
    The number actually emitted: fewer than count when max_particles is reached

Raises:
    ValueError: count is negative
{% endraw %}

### `clear() -> None` {% include api_badge.html kind="added" version="0.5.1-dev" %}

{% raw %}clear() -> None

Remove every live particle. Does not change emitting or the random sequence.

{% endraw %}

### `move(dx, dy) or (delta) -> None` {% include api_badge.html kind="added" version="0.5.1-dev" %}

{% raw %}move(dx, dy) or (delta) -> None

Move the element by a relative offset.

Args:
    dx: Horizontal offset in pixels (or use delta)
    dy: Vertical offset in pixels (or use delta)
    delta: Offset as tuple, list, or Vector: (dx, dy)

Note:
    Accepts move(dx, dy), move((dx, dy)), move(Vector), or move(pos=(dx, dy)).
{% endraw %}

### `particles() -> list[tuple[float, float, float, float, float, float]]` {% include api_badge.html kind="added" version="0.5.1-dev" %}

{% raw %}particles() -> list[tuple[float, float, float, float, float, float]]

Snapshot of the live particles, for tests and debugging.


Returns:
    A new list of (x, y, vx, vy, age, lifetime) tuples in the parent's coordinate space

Note:
    This copies every particle; do not call it per frame.
{% endraw %}

### `realign() -> None` {% include api_badge.html kind="added" version="0.5.1-dev" %}

{% raw %}realign() -> None

Reapply alignment relative to parent, useful for responsive layouts.


Note:
    Call this to recalculate position after parent changes size. For elements with align=None, this has no effect.
{% endraw %}

### `resize(width, height) or (size) -> None` {% include api_badge.html kind="added" version="0.5.1-dev" %}

{% raw %}resize(width, height) or (size) -> None

Resize the element to new dimensions.

Args:
    width: New width in pixels (or use size)
    height: New height in pixels (or use size)
    size: Size as tuple, list, or Vector: (width, height)

Note:
    Accepts resize(w, h), resize((w, h)), resize(Vector), or resize(pos=(w, h)).
{% endraw %}

### `start() -> None` {% include api_badge.html kind="added" version="0.5.1-dev" %}

{% raw %}start() -> None

Turn rate emission on.

{% endraw %}

### `stop() -> None` {% include api_badge.html kind="added" version="0.5.1-dev" %}

{% raw %}stop() -> None

Turn rate emission off. Live particles keep simulating until they expire.

{% endraw %}
