---
title: Entity3D
layout: default
mcrf:
  objects:
    - Entity3D
  diataxis: reference
  source: generated
  verified: 0.6.0
  verified_commit: ""
---

# Entity3D {% include api_badge.html kind="changed" version="0.6.0" %}

{% raw %}Entity3D(pos: tuple[int, int] | None = None, viewport: Viewport3D | None = None, rotation: float = 0.0, scale: float | tuple[float, float, float] | None = None, visible: bool = True, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None, pitch: float = 0.0, roll: float = 0.0, unlit: bool = False)

A 3D game entity that exists on a Viewport3D's navigation grid.

Args:
    pos (tuple, optional): Grid position as (x, z). Default: (0, 0)

Keyword Args:
    viewport (Viewport3D): Attach to this viewport, as viewport.entities.append(entity) does. Default: None
    rotation (float): Y-axis rotation in degrees. Default: 0
    scale (float or tuple): Scale factor. Default: 1.0
    visible (bool): Visibility state. Default: True
    color (Color): Multiplies the model's vertex colours (white = unchanged). Default: white
    pitch (float): Nose-up tilt in degrees. Default: 0
    roll (float): Right-side-down tilt in degrees. Default: 0
    unlit (bool): Draw at full brightness, ignoring the light direction. Default: False

Attributes:
    pos (tuple[int, int]): Grid position (x, z) - setting triggers movement
    grid_pos (tuple): Same as pos (read-only)
    world_pos (tuple): Current coordinates (x, y, z) (read-only); parent-relative for a child
    rotation (float): Yaw, rotation about the Y axis in degrees. 0 faces +Z; positive turns toward +X
    pitch (float): Nose-up tilt in degrees (about the entity's own X axis), applied after roll, before yaw
    roll (float): Right-side-down tilt in degrees (about the entity's own Z axis), applied first
    scale (float): Scale factor; reads back the X scale, set with a number or (x, y, z) tuple
    visible (bool): Visibility state
    color (Color): Entity render color
    unlit (bool): Full brightness, no directional light term (#654)
    viewport (Viewport3D): The viewport it draws in, the root ancestor's for a child (read-only)
    children (EntityCollection3D): Child entities, placed relative to this one (read-only)
    parent (Entity3D | None): The entity whose children hold this one (read-only)

A child's world_x/y/z, rotation, pitch, roll and scale are relative to its parent: its world
matrix is the parent's times its own T * R(yaw, pitch, roll) * S. A child is not in
viewport.entities and has no grid position; to_world() gives where it is.{% endraw %}

## Properties

| Property | Description |
| --- | --- |
| `anim_clip` {% include api_badge.html kind="changed" version="0.6.0" %} | {% raw %}Current animation clip name (str). Set to play an animation. Empty, or a name with no clip, draws the model's rest pose.{% endraw %} |
| `anim_frame` | {% raw %}Current animation frame number (int, read-only, approximate at 30fps).{% endraw %} |
| `anim_loop` | {% raw %}Whether animation loops when it reaches the end (bool).{% endraw %} |
| `anim_paused` | {% raw %}Whether animation playback is paused (bool).{% endraw %} |
| `anim_speed` | {% raw %}Animation playback speed multiplier (float). 1.0 = normal speed.{% endraw %} |
| `anim_time` | {% raw %}Current time position in animation (float, seconds).{% endraw %} |
| `auto_animate` | {% raw %}Enable auto-play of walk/idle clips based on movement (bool).{% endraw %} |
| `children` | {% raw %}Child entities (EntityCollection3D, read-only). A child draws with this entity, its world_x/y/z, rotation, pitch, roll and scale are relative to this entity, and hiding this entity hides it. An entity is in one viewport's entities or one parent's children, never both; appending moves it. Appending this entity or an ancestor raises ValueError.{% endraw %} |
| `color` {% include api_badge.html kind="changed" version="0.6.0" %} | {% raw %}Entity colour (Color). Multiplies the model's vertex colours (white = unchanged, the default); a model-less entity draws nothing.{% endraw %} |
| `grid_pos` | {% raw %}Grid position (tuple[int, int]) as (x, z). Same as pos; a child has none, and reading or setting it raises RuntimeError.{% endraw %} |
| `idle_clip` | {% raw %}Animation clip to play when entity is stationary (str).{% endraw %} |
| `is_moving` | {% raw %}Whether entity is currently moving (bool, read-only).{% endraw %} |
| `model` {% include api_badge.html kind="changed" version="0.6.0" %} | {% raw %}3D model (Model3D \| None). If None the entity draws nothing itself (its children still draw); use Model3D.cube() for a cube.{% endraw %} |
| `move_speed` {% include api_badge.html kind="changed" version="0.6.0" %} | {% raw %}Animation duration for movement in seconds per one-cell step (float), as Entity.move_speed in 2D. Must be finite and >= 0; 0 is instant (a walk completes on the next update). Default: 0.2 (5 cells per second).{% endraw %} |
| `name` | {% raw %}Entity name (str). Used for find() lookup.{% endraw %} |
| `on_anim_complete` | {% raw %}Callback (Callable[..., Any] \| None) called as callback(entity, clip_name) when a non-looping animation ends. Set to None to clear.{% endraw %} |
| `parent` | {% raw %}The entity whose children this one is in (Entity3D \| None, read-only). Set it by appending to parent.children.{% endraw %} |
| `pitch` | {% raw %}Pitch (float) in degrees, about the entity's own X axis: positive = nose up. Applied after roll, before yaw. For a child, relative to the parent. Animatable.{% endraw %} |
| `pos` | {% raw %}Grid position (tuple[int, int]) as (x, z). Setting triggers smooth movement; set with a tuple of ints. A child (see children) has no grid position: reading or setting it raises RuntimeError.{% endraw %} |
| `roll` | {% raw %}Roll (float) in degrees, about the entity's own Z (forward) axis: positive = right side down, as seen from behind. Applied first. For a child, relative to the parent. Animatable.{% endraw %} |
| `rotation` | {% raw %}Yaw (float): rotation about the Y axis in degrees. 0 faces +Z; positive turns toward +X (counter-clockwise seen from above). For a child, about the parent's Y axis, relative to the parent.{% endraw %} |
| `scale` | {% raw %}Scale factor (float). Reads back the X scale; set with a number for uniform scale or an (x, y, z) tuple of numbers for per-axis scale. A child is scaled by its ancestors' scales too.{% endraw %} |
| `scale_x` | {% raw %}X scale factor (float). Animatable.{% endraw %} |
| `scale_y` | {% raw %}Y scale factor (float). Animatable.{% endraw %} |
| `scale_z` | {% raw %}Z scale factor (float). Animatable.{% endraw %} |
| `sprite_index` | {% raw %}Sprite index for billboard rendering (int). Animatable.{% endraw %} |
| `unlit` {% include api_badge.html kind="changed" version="0.6.0" %} | {% raw %}Draw at full brightness (bool, default False): ambient + light colour with no directional term, as billboards are, so lamps do not dim with light_dir; still fogged (#654). Applies to the model (every face).{% endraw %} |
| `viewport` | {% raw %}The viewport the entity draws in (Viewport3D \| None, read-only): the one whose entities hold it, or for a child its root ancestor's. None while not in one.{% endraw %} |
| `visible` | {% raw %}Visibility state (bool). False also hides every child.{% endraw %} |
| `walk_clip` | {% raw %}Animation clip to play when entity is moving (str).{% endraw %} |
| `world_pos` | {% raw %}Current position (tuple[float, float, float], read-only) as (x, y, z). Includes animation interpolation. For a child, relative to its parent (use to_world() for the world position).{% endraw %} |
| `world_x` | {% raw %}X position (float): world space, or for a child, in its parent's frame. Animatable.{% endraw %} |
| `world_y` | {% raw %}Y position, the height (float): world space, or for a child, in its parent's frame. Animatable.{% endraw %} |
| `world_z` | {% raw %}Z position (float): world space, or for a child, in its parent's frame. Animatable.{% endraw %} |

## Methods

### `animate(property: str, target: Any, duration: float, easing: Easing | str | None = None, delta: bool = False, loop: bool = False, callback: Callable[..., Any] | None = None, conflict_mode: str = 'replace') -> Animation`

{% raw %}animate(property: str, target: Any, duration: float, easing: Easing | str | None = None, delta: bool = False, loop: bool = False, callback: Callable[..., Any] | None = None, conflict_mode: str = 'replace') -> Animation

Animate a property over time.

Args:
    property: A float or int attribute: world_x, world_y, world_z, rotation, pitch, roll, scale,
        scale_x, scale_y, scale_z, sprite_index, visible. Animated in the
        attribute's units; other names raise ValueError.
    target: Target value (float, or int for sprite_index/visible)
    duration: Animation duration in seconds
    easing: Easing function (Easing enum or None for linear)
    delta: If True, target is relative to current value
    callback: Called with (target, property, value) when complete
    conflict_mode: 'replace', 'queue', or 'error'{% endraw %}

### `at(x: int, z: int) -> dict[str, bool]`

{% raw %}at(x: int, z: int) -> dict[str, bool]

Get visibility state for a cell from this entity's perspective.
Returns dict with 'visible' and 'discovered' boolean keys. RuntimeError on a child.{% endraw %}

### `clear_path() -> None`

{% raw %}clear_path() -> None

Clear the movement queue and stop at current position.{% endraw %}

### `find_path(target: tuple[int, int] | Vector | Entity3D, diagonal_cost: float = 1.41) -> AStarPath | None`

{% raw %}find_path(target: tuple[int, int] | Vector | Entity3D, diagonal_cost: float = 1.41) -> AStarPath | None

Find a path from this entity to the target position.

Args:
    target: Target as Vector, Entity3D, or (x, z) tuple
    diagonal_cost: Cost of diagonal movement (default 1.41)

Returns:
    AStarPath object, or None if no path exists

Note:
    Entity.find_path's collide= is absent: it names an entity label, and Entity3D has none. RuntimeError on a child entity.
{% endraw %}

### `follow_path(path: list[tuple[int, int]] | AStarPath, /, *, append: bool = False) -> None`

{% raw %}follow_path(path: list[tuple[int, int]] | AStarPath, /, *, append: bool = False) -> None

Walk the cells of path one after another, move_speed seconds per cell. The path replaces any steps still queued; the step in progress finishes first.

Args:
    path: List of (x, z) cells (as returned by path_to()), or an AStarPath (find_path()), followed from its next step without consuming it
    append: Queue the path behind the steps already queued instead of replacing them

Raises:
    ValueError: A step is not a cell of the entity's viewport grid (nothing is queued). An entity in no viewport queues its steps unchecked

Raises:
    RuntimeError: On a child entity
{% endraw %}

### `path_to(x: int, z: int) -> list`

{% raw %}path_to(x: int, z: int) -> list

Find a path to the target position using A* pathfinding.

Args:
    x: Target X coordinate (also accepts a tuple/Vector as first positional arg)
    z: Target Z coordinate (omit when passing a tuple or Vector)

Returns:
    List of (x, z) tuples representing the path from current position to target

Raises:
    ValueError: If entity has no grid or target is out of bounds

Note:
    Each step costs the entered cell's VoxelPoint.cost. RuntimeError on a child entity.
{% endraw %}

### `teleport(x: int, z: int) -> None or teleport(*, pos: tuple[int, int]) -> None`

{% raw %}teleport(x: int, z: int) -> None or teleport(*, pos: tuple[int, int]) -> None

Instantly move to target position without animation.
Raises ValueError if no target is given or a coordinate is negative; RuntimeError on a child.{% endraw %}

### `to_world(point: tuple[float, float, float] = (0.0, 0.0, 0.0)) -> tuple[float, float, float]`

{% raw %}to_world(point: tuple[float, float, float] = (0.0, 0.0, 0.0)) -> tuple[float, float, float]

Transform a point in this entity's own frame (its model's coordinates) to world coordinates, through every ancestor. to_world() is where the entity's origin is in the world: for a child, where it really is (its world_pos is parent-relative).

Args:
    point: (x, y, z) in the entity's local frame, before its scale and rotation. Default: the origin

Returns:
    (x, y, z) in world space

Raises:
    TypeError: point is not a sequence of 3 numbers

Raises:
    ValueError: a coordinate is not finite
{% endraw %}

### `update_visibility() -> None`

{% raw %}update_visibility() -> None

Recompute field of view from current position. RuntimeError on a child.{% endraw %}
