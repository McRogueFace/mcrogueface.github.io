---
title: GridView
layout: default
mcrf:
  objects:
    - GridView
  diataxis: reference
  source: generated
  verified: 0.5.0
  verified_commit: ""
---

# GridView {% include api_badge.html kind="changed" version="0.5.0-dev" %}

{% raw %}Grid(grid_size=None, pos=None, size=None, texture=None, **kwargs)

A grid-based UI element for tile-based rendering and entity management.
Creates and owns grid data (cells, entities, layers) with an integrated
rendering view (camera, zoom, perspective).

Can also be constructed as a view of existing grid data:
    Grid(grid=existing_grid, pos=..., size=...)

Args:
    grid_size (tuple): Grid dimensions as (grid_w, grid_h). Default: (2, 2)
    pos (tuple): Position as (x, y). Default: (0, 0)
    size (tuple): Size as (w, h). Default: the whole map at 1:1 (grid_size x
        cell_size), following the cell size if it changes.
    texture (Texture): Tile texture atlas; cell_size follows its sprite size
        (also when texture is set later) unless cell_size is assigned.
        Default: None -- assigned mcrfpy.default_texture (with a
        TextureWarning) when the grid is first drawn.

Keyword Args:
    grid (Grid): Existing Grid to view (creates view of shared data).
    fill_color (Color): Background fill color.
    on_click (callable): Click event handler.
    center_x, center_y (float): Camera center coordinates.
    zoom (float): Zoom level. Default: 1.0
    visible (bool): Visibility. Default: True
    opacity (float): Opacity (0.0-1.0). Default: 1.0
    z_index (int): Rendering order. Default: 0
    name (str): Element name.
    layers (list): List of ColorLayer/TileLayer objects.
    view_texture (Texture): This view's own texture: drawn by anything here with
        none of its own, instead of the GridData's. Default: None (inherit).
    view_cell_size (tuple): The cell size this view draws at. Default: None
        (view_texture's sprite size, else the GridData's cell_size).
{% endraw %}

## Properties

| Property | Description |
| --- | --- |
| `align` | {% raw %}Alignment relative to parent bounds (Alignment enum or None). When set, position is automatically calculated when parent is assigned or resized. Set to None to disable alignment and use manual positioning.{% endraw %} |
| `bounds` {% include api_badge.html kind="changed" version="0.5.0-dev" %} | {% raw %}Axis-aligned bounding box (tuple, read-only) as a (pos, size) pair of Vectors: (Vector(x, y), Vector(width, height)). It is the box the object covers, in its parent's coordinates, and its corner is not always pos: a Frame, Sprite, Grid or Viewport3D starts at pos; a Circle or Arc is centred on pos (the outline or thickness included); a Line's box surrounds its endpoints widened by thickness, around pos (its midpoint); a Caption's box is its glyphs, which start past pos by their bearing. A click inside the box, on the shape, hits it.{% endraw %} |
| `camera_rotation` | {% raw %}Rotation of grid contents around camera center in degrees (float).{% endraw %} |
| `cell_size` | {% raw %}The GridData's cell size (Vector \| None), read and written through: the size the data calculates in (entity x/y/pos). Assigning it sets the data's; None follows its texture again. A view at its default size follows it. The size this view draws at is render_cell_size (see view_cell_size). None when the view has no GridData.{% endraw %} |
| `center` | {% raw %}Camera center point in pixel coordinates (Vector). Setting a centre beyond +/-536870911 raises ValueError; an animation that passes it is capped at the limit for those ticks.{% endraw %} |
| `center_x` | {% raw %}Camera center X-coordinate in pixel space (float).{% endraw %} |
| `center_y` | {% raw %}Camera center Y-coordinate in pixel space (float).{% endraw %} |
| `children` | {% raw %}UICollection of UIDrawable children such as speech bubbles, effects, and range indicators anchored to grid content (UICollection, read-only).{% endraw %} |
| `fill_color` | {% raw %}Background fill color (Color). Drawn behind all tiles and entities.{% endraw %} |
| `global_bounds` {% include api_badge.html kind="changed" version="0.5.0-dev" %} | {% raw %}Axis-aligned bounding box in screen coordinates (tuple, read-only) as a (pos, size) pair of Vectors: (Vector(x, y), Vector(width, height)). It is bounds moved by the parent chain's offset, so with no parent it equals bounds.{% endraw %} |
| `global_position` | {% raw %}Global screen position (read-only). Calculates absolute position by walking up the parent chain.{% endraw %} |
| `grid_data` | {% raw %}The underlying grid data object (Grid \| None). Used for multi-view scenarios where multiple GridViews share one Grid.{% endraw %} |
| `h` | {% raw %}Visible widget height (float).{% endraw %} |
| `horiz_margin` | {% raw %}Horizontal margin override (float, 0 = use general margin). Invalid for vertically-centered alignments (TOP_CENTER, BOTTOM_CENTER, CENTER).{% endraw %} |
| `hovered` | {% raw %}Whether mouse is currently over this element (read-only). Updated automatically by the engine during mouse movement.{% endraw %} |
| `hovered_cell` | {% raw %}Currently hovered cell as (x, y) tuple, or None if not hovering (tuple \| None, read-only).{% endraw %} |
| `margin` | {% raw %}General margin from edge when aligned (float). Applied to both horizontal and vertical edges unless overridden. Invalid for CENTER alignment (raises ValueError).{% endraw %} |
| `name` | {% raw %}Name for finding elements (str).{% endraw %} |
| `on_cell_click` | {% raw %}Callback when a grid cell is clicked (Callable \| None). Called with (cell_pos: Vector, button: MouseButton, action: InputState).{% endraw %} |
| `on_cell_enter` | {% raw %}Callback when mouse enters a grid cell (Callable \| None). Called with (cell_pos: Vector).{% endraw %} |
| `on_cell_exit` | {% raw %}Callback when mouse exits a grid cell (Callable \| None). Called with (cell_pos: Vector).{% endraw %} |
| `on_click` | {% raw %}Callable executed when object is clicked (Callable \| None).{% endraw %} |
| `on_enter` | {% raw %}Callback for mouse enter events. Called with (pos: Vector) when mouse enters this element's bounds.{% endraw %} |
| `on_exit` | {% raw %}Callback for mouse exit events. Called with (pos: Vector) when mouse leaves this element's bounds.{% endraw %} |
| `on_move` | {% raw %}Callback for mouse movement within bounds. Called with (pos: Vector) for each mouse movement while inside. Performance note: Called frequently during movement - keep handlers fast.{% endraw %} |
| `opacity` | {% raw %}Opacity level (0.0 = transparent, 1.0 = opaque). Automatically clamped to valid range [0.0, 1.0].{% endraw %} |
| `origin` | {% raw %}Transform origin as Vector (pivot point for rotation). Default (0,0) is top-left; set to (w/2, h/2) to rotate around center.{% endraw %} |
| `parent` | {% raw %}Parent drawable. Get: Returns the parent Frame/Grid if nested, or None if at scene level. Set: Assign a Frame/Grid to reparent, or None to remove from parent.{% endraw %} |
| `perspective` | {% raw %}Entity whose perspective_map drives fog-of-war rendering in this view (Entity \| None). Setting an entity enables perspective mode; setting None disables it. Cells the entity has never seen are drawn black, discovered-but-not-visible cells dimmed.{% endraw %} |
| `perspective_enabled` | {% raw %}Whether this view renders the perspective/FOV overlay (bool). Set automatically when assigning perspective; set False to show the whole map without clearing the entity.{% endraw %} |
| `pos` | {% raw %}Position of the grid as Vector (Vector).{% endraw %} |
| `render_cell_size` | {% raw %}The cell size this view draws at (Vector, read-only): view_cell_size, else view_texture's sprite size, else the GridData's cell_size.{% endraw %} |
| `rotate_with_camera` | {% raw %}Whether to rotate visually with parent Grid's camera_rotation (bool). False (default): stay screen-aligned. True: tilt with camera. Only affects children of a Grid; ignored for other parents.{% endraw %} |
| `rotation` | {% raw %}Rotation angle in degrees (clockwise around origin). Animatable property.{% endraw %} |
| `shader` | {% raw %}Shader for GPU visual effects (Shader or None). When set, the drawable is rendered through the shader program. Set to None to disable shader effects.{% endraw %} |
| `size` | {% raw %}Size of the grid widget in pixels as (w, h) (Vector). This is the viewport, not the map: the map's dimensions are grid_size.{% endraw %} |
| `texture` {% include api_badge.html kind="changed" version="0.5.0-dev" %} | {% raw %}The GridData's tile atlas (Texture \| None); setting it sets the data's. Layers and entities with no texture of their own draw with it. Setting one sets cell_size to its sprite size unless cell_size was assigned; a view left at its default size follows the cells, grid_size does not change. A view's own texture is view_texture.{% endraw %} |
| `uniforms` | {% raw %}Collection of shader uniforms (read-only access to collection). Set uniforms via dict-like syntax: drawable.uniforms['name'] = value. Supports float, vec2/3/4 tuples, PropertyBinding, and CallableBinding.{% endraw %} |
| `vert_margin` | {% raw %}Vertical margin override (float, 0 = use general margin). Invalid for horizontally-centered alignments (CENTER_LEFT, CENTER_RIGHT, CENTER).{% endraw %} |
| `view_cell_size` | {% raw %}The cell size this view draws at (Vector \| None), in whole pixels from 1 to 65536. Sprites stretch to it; the camera (center), the default size and hit testing use it. The GridData keeps calculating in its own cell_size (entity x/y/pos). None (the default) inherits: view_texture's sprite size, else the data's cell_size.{% endraw %} |
| `view_texture` | {% raw %}This view's own tile atlas (Texture \| None). Layers and entities drawn here with no texture of their own use it instead of the GridData's texture; None (the default) inherits the data's. Unless view_cell_size is set, the view draws at its sprite size. A view_texture that differs from the data's warns once (TextureWarning).{% endraw %} |
| `visible` | {% raw %}Whether the object is visible (bool). Invisible objects are not rendered or clickable.{% endraw %} |
| `w` | {% raw %}Visible widget width (float).{% endraw %} |
| `x` | {% raw %}Top-left corner X-coordinate (float).{% endraw %} |
| `y` | {% raw %}Top-left corner Y-coordinate (float).{% endraw %} |
| `z_index` | {% raw %}Z-order for rendering (int). Lower values are rendered first.{% endraw %} |
| `zoom` | {% raw %}Zoom level for rendering (float). Values greater than 1.0 magnify; less than 1.0 shrink. Setting a zoom below size / 536870911 raises ValueError; an animation that overshoots below it (back, elastic) displays that minimum for those ticks.{% endraw %} |

## Methods

### `animate(property: str, target: Any, duration: float, easing=None, delta=False, loop=False, callback=None, conflict_mode='replace') -> Animation`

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

### `center_camera(pos: tuple = None) -> None`

{% raw %}center_camera(pos: tuple = None) -> None

Point this view's camera at a tile, or at the middle of the map when called with no argument.

Args:
    pos: (tile_x, tile_y) to center on. Offset by 0.5 to aim at a tile's middle rather than its top-left corner.

Note:
    The camera belongs to the VIEW, not the map: two views of one GridData pan independently.

Note:
    Until a camera is set, the default puts cell (0, 0) at the widget's top-left at the current zoom (setting zoom later keeps it so). Maps larger than the widget need this call to show anything but their corner.
{% endraw %}

### `move(dx, dy) or (delta) -> None`

{% raw %}move(dx, dy) or (delta) -> None

Move the element by a relative offset.

Args:
    dx: Horizontal offset in pixels (or use delta)
    dy: Vertical offset in pixels (or use delta)
    delta: Offset as tuple, list, or Vector: (dx, dy)

Note:
    Accepts move(dx, dy), move((dx, dy)), move(Vector), or move(pos=(dx, dy)).
{% endraw %}

### `realign() -> None`

{% raw %}realign() -> None

Reapply alignment relative to parent, useful for responsive layouts.


Note:
    Call this to recalculate position after parent changes size. For elements with align=None, this has no effect.
{% endraw %}

### `resize(width, height) or (size) -> None`

{% raw %}resize(width, height) or (size) -> None

Resize the element to new dimensions.

Args:
    width: New width in pixels (or use size)
    height: New height in pixels (or use size)
    size: Size as tuple, list, or Vector: (width, height)

Note:
    Accepts resize(w, h), resize((w, h)), resize(Vector), or resize(pos=(w, h)).
{% endraw %}
