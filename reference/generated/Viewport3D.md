---
title: Viewport3D
layout: default
mcrf:
  objects:
    - Viewport3D
  diataxis: reference
  source: generated
  verified: 0.6.0
  verified_commit: ""
---

# Viewport3D

{% raw %}Viewport3D(pos: tuple[float, float] | Vector | None = None, size: tuple[float, float] | Vector | None = None, render_resolution: tuple[int, int] | None = None, fov: float = 60.0, camera_pos: tuple[float, float, float] | None = None, camera_target: tuple[float, float, float] | None = None, bg_color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None, enable_vertex_snap: bool = True, enable_affine: bool = True, enable_dither: bool = True, enable_fog: bool = True, fog_color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None, fog_near: float = 10.0, fog_far: float = 100.0, near_clip: float = 0.1, far_clip: float = 100.0, visible: bool = True, z_index: int = 0, name: str = "", light_dir: tuple[float, float, float] | None = None, light_color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None, ambient_color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None)

A 3D rendering viewport that displays a 3D scene as a UI element.

Rendering it needs OpenGL, initialised when it is first drawn; like all
rendering (#451) that needs a display, also under --headless (use
xvfb-run). If GL cannot be initialised, the first draw raises
RuntimeError (as a callback error, #569) instead of drawing anything (#585).

Args:
    pos (tuple, optional): Position as (x, y) tuple or Vector. Default: (0, 0)
    size (tuple, optional): Display size as (width, height) tuple or Vector. Default: (320, 240)

Keyword Args:
    render_resolution (tuple): Internal render resolution (width, height). Default: (320, 240)
    fov (float): Camera field of view in degrees. Default: 60
    near_clip (float): Camera near clip distance, > 0 and < far_clip. Default: 0.1
    far_clip (float): Camera far clip distance, > near_clip. Default: 100
    camera_pos (tuple): Camera position (x, y, z). Default: (0, 0, 5)
    camera_target (tuple): Camera look-at point (x, y, z). Default: (0, 0, 0)
    bg_color (Color): Background clear color. Default: (25, 25, 50)
    enable_vertex_snap (bool): PS1-style vertex snapping. Default: True
    enable_affine (bool): PS1-style affine texture mapping. Default: True
    enable_dither (bool): PS1-style color dithering. Default: True
    enable_fog (bool): Distance fog. Default: True
    fog_color (Color): Fog color. Default: (127, 127, 153)
    fog_near (float): Fog start distance. Default: 10
    fog_far (float): Fog end distance. Default: 100
    light_dir (tuple): Direction the light travels (x, y, z), normalised. Default: (0.5, -0.7, 0.5) normalised
    light_color (Color): Directional light colour. Default: (255, 255, 255)
    ambient_color (Color): Ambient light colour. Default: 0.3 grey, reads as (77, 77, 77)
{% endraw %}

## Properties

| Property | Description |
| --- | --- |
| `ambient_color` | {% raw %}Ambient light colour (Color), added to the directional term on every face. White ambient with a black light_color gives flat, unshaded colour. Alpha is ignored and reads back as 255. Default 0.3 grey (reads as (77, 77, 77)). Animatable.{% endraw %} |
| `bg_color` | {% raw %}Background clear color (Color). Set with a Color, an (r, g, b[, a]) tuple of ints 0-255 or a colour name.{% endraw %} |
| `bounds` {% include api_badge.html kind="changed" version="0.5.0-dev" %} | {% raw %}Axis-aligned bounding box (tuple, read-only) as a (pos, size) pair of Vectors: (Vector(x, y), Vector(width, height)). It is the box the object covers, in its parent's coordinates, and its corner is not always pos: a Frame, Sprite, Grid or Viewport3D starts at pos; a Circle or Arc is centred on pos (the outline or thickness included); a Line's box surrounds its endpoints widened by thickness, around pos (its midpoint); a Caption's box is its glyphs, which start past pos by their bearing. A click inside the box, on the shape, hits it.{% endraw %} |
| `camera_pos` | {% raw %}Camera position (tuple[float, float, float]) as (x, y, z). A 3-tuple or list of numbers is accepted on set.{% endraw %} |
| `camera_target` | {% raw %}Camera look-at target (tuple[float, float, float]) as (x, y, z). A 3-tuple or list of numbers is accepted on set.{% endraw %} |
| `cell_size` | {% raw %}World units per navigation grid cell (float).{% endraw %} |
| `enable_affine` | {% raw %}PS1-style affine texture mapping (bool): textures are interpolated in screen space, so they warp on surfaces at an angle to the camera. False gives perspective-correct mapping. Default True.{% endraw %} |
| `enable_dither` | {% raw %}Enable PS1-style color dithering (bool).{% endraw %} |
| `enable_fog` | {% raw %}Distance fog (bool). False: no fog at any distance, whatever fog_near/fog_far say. Default True.{% endraw %} |
| `enable_vertex_snap` | {% raw %}Enable PS1-style vertex snapping (bool): jittery vertices.{% endraw %} |
| `entities` | {% raw %}Collection of Entity3D objects (EntityCollection3D, read-only). Use append/remove to modify.{% endraw %} |
| `far_clip` | {% raw %}Camera far clip distance (float, > near_clip). Default 100. Geometry beyond it is not drawn, whatever fog_far says. Animatable.{% endraw %} |
| `fog_color` | {% raw %}Fog color (Color). Set with a Color, an (r, g, b[, a]) tuple or a colour name. Fog is opaque: alpha is ignored and reads back as 255.{% endraw %} |
| `fog_far` | {% raw %}Fog end distance (float): full fog from here on. At or below fog_near, fog is a hard edge at fog_near. Default 100. Animatable.{% endraw %} |
| `fog_near` | {% raw %}Fog start distance (float): no fog nearer than this. Default 10. Animatable.{% endraw %} |
| `fov` | {% raw %}Camera vertical field of view in degrees (float, 0 < fov < 180). Default 60. Animatable.{% endraw %} |
| `global_bounds` {% include api_badge.html kind="changed" version="0.5.0-dev" %} | {% raw %}Axis-aligned bounding box in screen coordinates (tuple, read-only) as a (pos, size) pair of Vectors: (Vector(x, y), Vector(width, height)). It is bounds moved by the parent chain's offset, so with no parent it equals bounds.{% endraw %} |
| `global_position` | {% raw %}Global screen position (read-only). Calculates absolute position by walking up the parent chain.{% endraw %} |
| `grid_size` | {% raw %}Navigation grid dimensions (tuple[int, int]) as (width, depth). Set with any 2-sequence of ints (resizes the grid).{% endraw %} |
| `h` | {% raw %}Display height in pixels (float).{% endraw %} |
| `hovered` | {% raw %}Whether mouse is currently over this element (read-only). Updated automatically by the engine during mouse movement.{% endraw %} |
| `layers` | {% raw %}Tuple of mesh layers sorted by z_index (tuple, read-only). Contains MeshLayer objects.{% endraw %} |
| `light_color` | {% raw %}Directional light colour (Color). Every lit vertex colour is multiplied by ambient_color + light_color * max(dot(normal, -light_dir), 0). Billboards take no directional term: they are multiplied by clamp(ambient_color + light_color, 0, 1), so they follow the lights' tint but not the camera position. Alpha is ignored and reads back as 255. Default white. Animatable.{% endraw %} |
| `light_dir` | {% raw %}Direction the directional light travels (tuple[float, float, float]) as (x, y, z); normalised on set (a zero or non-finite vector raises ValueError). Default (0.5, -0.7, 0.5) normalised: downward toward +X/+Z, so tops are lit and +X/+Z faces get only ambient. Not animatable.{% endraw %} |
| `near_clip` | {% raw %}Camera near clip distance (float, > 0 and < far_clip). Default 0.1. Animatable.{% endraw %} |
| `on_click` | {% raw %}Callable executed when object is clicked. Function receives (pos: Vector, button: MouseButton, action: InputState).{% endraw %} |
| `on_enter` | {% raw %}Callback for mouse enter events. Called with (pos: Vector) when mouse enters this element's bounds.{% endraw %} |
| `on_exit` | {% raw %}Callback for mouse exit events. Called with (pos: Vector) when mouse leaves this element's bounds.{% endraw %} |
| `on_move` | {% raw %}Callback for mouse movement within bounds. Called with (pos: Vector) for each mouse movement while inside. Performance note: Called frequently during movement - keep handlers fast.{% endraw %} |
| `opacity` | {% raw %}Opacity level (0.0 = transparent, 1.0 = opaque). Automatically clamped to valid range [0.0, 1.0].{% endraw %} |
| `parent` | {% raw %}Parent drawable. Get: Returns the parent Frame/Grid if nested, or None if at scene level. Set: Assign a Frame/Grid to reparent, or None to remove from parent.{% endraw %} |
| `pos` | {% raw %}Position (Vector) as (x, y). Set with a Vector or an (x, y) tuple.{% endraw %} |
| `render_resolution` | {% raw %}Internal render resolution (tuple[int, int]) as (width, height). Lower values for PS1 effect. Any 2-sequence of ints is accepted on set.{% endraw %} |
| `size` | {% raw %}Display size (Vector) as (width, height). Set with a Vector or a (w, h) tuple.{% endraw %} |
| `terrain_stats` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Terrain chunk statistics of this viewport's last render (dict, read-only): 'draws' (terrain draw calls), 'chunks_total', 'chunks_visible', 'chunks_culled'. Counts heightmap terrain only (build_terrain); a viewport that drew no terrain reports zeros. mcrfpy.get_metrics() has the per-frame sum over all viewports as mesh_terrain_draws / mesh_chunks_*.{% endraw %} |
| `visible` | {% raw %}Whether the object is visible (bool). Invisible objects are not rendered or clickable.{% endraw %} |
| `w` | {% raw %}Display width in pixels (float).{% endraw %} |
| `x` | {% raw %}X position in pixels (float).{% endraw %} |
| `y` | {% raw %}Y position in pixels (float).{% endraw %} |
| `z_index` | {% raw %}Z-order for rendering (lower values rendered first). Automatically triggers scene resort when changed.{% endraw %} |

## Methods

### `_debug_cull_stats() -> tuple[int, int]` {% include api_badge.html kind="added" version="0.6.0" %}

{% raw %}_debug_cull_stats() -> tuple[int, int]

Diagnostic: last rendered frame's entity frustum-culling counts, (entities bounds-tested, entities culled). For tests: it is how culling itself is verified, since off-screen geometry rasterizes to nothing whether or not culling runs. Entity pass only; billboards not counted.


Returns:
    (considered, culled) from the last frame this viewport rendered
{% endraw %}

### `add_billboard(billboard: Billboard) -> None`

{% raw %}add_billboard(billboard: Billboard) -> None

Add a Billboard to the viewport.

Args:
    billboard: Billboard object to add{% endraw %}

### `add_layer(layer: MeshLayer) -> MeshLayer or (name: str, z_index: int = 0) -> MeshLayer`

{% raw %}add_layer(layer: MeshLayer) -> MeshLayer or (name: str, z_index: int = 0) -> MeshLayer

Attach a MeshLayer (as Grid.add_layer), or get the layer with this name, making an empty one (at z_index) if there is none; an existing one is moved to z_index when z_index is given.

Args:
    layer: A MeshLayer. A named layer replaces any layer of the same name; adding a layer that is already here does nothing
    name: Name of the layer to get or make
    z_index: Draw order of the layer (lower draws first). Omitted: 0 for a new layer, unchanged for an existing one

Returns:
    The layer

Raises:
    ValueError: the layer is attached to another Viewport3D

Raises:
    TypeError: the argument is neither a MeshLayer nor a str
{% endraw %}

### `add_mesh(layer_name: str, model: Model3D, pos: tuple[float, float, float], rotation: float = 0.0, scale: float | tuple[float, float, float] = 1.0, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None, pitch: float = 0.0, roll: float = 0.0) -> MeshInstance`

{% raw %}add_mesh(layer_name: str, model: Model3D, pos: tuple[float, float, float], rotation: float = 0.0, scale: float | tuple[float, float, float] = 1.0, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None, pitch: float = 0.0, roll: float = 0.0) -> MeshInstance

layer_name's MeshLayer.add_mesh(model, pos, ...); the layer is made (z_index 0) if there is none.

Args:
    layer_name: Name of layer to add mesh to (created if needed)
    model: Model3D object to place
    pos: World position as (x, y, z) tuple
    rotation: Yaw in degrees about the Y axis (0 faces +Z, positive turns toward +X)
    scale: Uniform scale (float) or per-axis (sx, sy, sz) tuple
    color: Optional Color (or (r, g, b[, a]) tuple, or name) multiplied into this instance's vertex colour; None (default) draws the model as it is
    pitch: Nose-up tilt in degrees (about the instance's own X axis). Default 0
    roll: Right-side-down tilt in degrees (about its own Z axis). Default 0. Orientation is T * Ry(rotation) * Rx(-pitch) * Rz(roll) * S

Returns:
    MeshInstance handle (move, recolour, hide or remove the instance through it)
{% endraw %}

### `add_voxel_layer(voxel_grid: VoxelGrid, z_index: int = 0) -> None`

{% raw %}add_voxel_layer(voxel_grid: VoxelGrid, z_index: int = 0) -> None

Add a VoxelGrid as a renderable layer.

Args:
    voxel_grid: VoxelGrid object to render
    z_index: Render order (lower = rendered first){% endraw %}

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

### `apply_heightmap(heightmap: HeightMap, y_scale: float = 1.0) -> None` {% include api_badge.html kind="changed" version="0.5.0-dev" %}

{% raw %}apply_heightmap(heightmap: HeightMap, y_scale: float = 1.0) -> None

Set each navigation cell's height to the map's value at (x, z) times y_scale.

Args:
    heightmap: HeightMap the size of the grid
    y_scale: Vertical scale factor

Raises:
    ValueError: the map's size differs from grid_size on a grid that has already been sized

Note:
    Never-sized rule: on a grid that was never sized (grid_size is (0, 0)), this call sets grid_size to the map's size. On a sized grid a size mismatch raises ValueError and the grid is not resized: set grid_size first (it resets every cell), or copy the map into one of the grid's size with HeightMap.copy_from(..., pos=).
{% endraw %}

### `apply_terrain_colors(layer_name: str, r_map: HeightMap, g_map: HeightMap, b_map: HeightMap) -> None`

{% raw %}apply_terrain_colors(layer_name: str, r_map: HeightMap, g_map: HeightMap, b_map: HeightMap) -> None

layer_name's MeshLayer.apply_terrain_colors(r_map, g_map, b_map).

Args:
    layer_name: Name of the terrain layer to colour
    r_map: HeightMap for red channel (0-1 values)
    g_map: HeightMap for green channel (0-1 values)
    b_map: HeightMap for blue channel (0-1 values)

Raises:
    ValueError: no layer has that name, it has no terrain, or a map's size differs from the terrain's heightmap
{% endraw %}

### `apply_threshold(heightmap: HeightMap, min_height: float, max_height: float, walkable: bool = True) -> None` {% include api_badge.html kind="changed" version="0.5.0-dev" %}

{% raw %}apply_threshold(heightmap: HeightMap, min_height: float, max_height: float, walkable: bool = True) -> None

Set walkable on every cell whose map value is within [min_height, max_height].

Args:
    heightmap: HeightMap the size of the grid
    min_height: Lowest map value in range
    max_height: Highest map value in range
    walkable: Walkability given to the cells in range

Raises:
    ValueError: the map's size differs from grid_size on a grid that has already been sized

Note:
    Never-sized rule: on a grid that was never sized (grid_size is (0, 0)), this call sets grid_size to the map's size. On a sized grid a size mismatch raises ValueError and the grid is not resized: set grid_size first (it resets every cell), or copy the map into one of the grid's size with HeightMap.copy_from(..., pos=).
{% endraw %}

### `at(x: int, z: int, /) -> VoxelPoint`

{% raw %}at(x: int, z: int, /) -> VoxelPoint

Get VoxelPoint at grid coordinates. Raises IndexError when out of range.

Args:
    x: X coordinate in grid
    z: Z coordinate in grid

Returns:
    VoxelPoint object for the cell{% endraw %}

### `billboard_count() -> int`

{% raw %}billboard_count() -> int

Get the number of billboards.

Returns:
    Number of billboards in the viewport{% endraw %}

### `build_terrain(layer_name: str, heightmap: HeightMap, y_scale: float = 1.0, cell_size: float = 1.0) -> int`

{% raw %}build_terrain(layer_name: str, heightmap: HeightMap, y_scale: float = 1.0, cell_size: float = 1.0) -> int

layer_name's MeshLayer.build_terrain(heightmap, y_scale, cell_size); the layer is made (z_index 0) if there is none.

Args:
    layer_name: Name of the layer to build terrain on (created if it doesn't exist)
    heightmap: HeightMap of at least 2x2 cells
    y_scale: Vertical exaggeration factor
    cell_size: World-space size of each grid cell (> 0)

Returns:
    Number of vertices in the generated mesh
{% endraw %}

### `clear_billboards() -> None`

{% raw %}clear_billboards() -> None

Remove all billboards from the viewport.{% endraw %}

### `clear_meshes(layer_name: str, /) -> None`

{% raw %}clear_meshes(layer_name: str, /) -> None

layer_name's MeshLayer.clear_meshes(): every instance on it is removed and its ids invalidated.

Args:
    layer_name: Name of layer to clear

Raises:
    ValueError: no layer has that name
{% endraw %}

### `clear_voxel_nav_region(voxel_grid: VoxelGrid, /) -> None`

{% raw %}clear_voxel_nav_region(voxel_grid: VoxelGrid, /) -> None

Clear navigation cells in a voxel grid's footprint.

Resets walkability, transparency, height, and cost to defaults
for all nav cells corresponding to the voxel grid's XZ extent.

Args:
    voxel_grid: VoxelGrid whose nav region to clear{% endraw %}

### `compute_fov(pos: tuple[int, int] | Vector | Entity3D, radius: int = 0, light_walls: bool = True, algorithm: FOV | int = FOV.BASIC) -> None`

{% raw %}compute_fov(pos: tuple[int, int] | Vector | Entity3D, radius: int = 0, light_walls: bool = True, algorithm: FOV | int = FOV.BASIC) -> None

Compute field of view from a position. Updates the internal FOV state; use is_in_fov() to query visibility.

Args:
    pos: Cell as (x, z) tuple, list, or Vector (fractions are floored)
    radius: Maximum view distance (0 = unlimited)
    light_walls: Whether walls are lit when visible
    algorithm: FOV algorithm to use (FOV.BASIC, FOV.DIAMOND, FOV.SHADOW, FOV.PERMISSIVE_0-8)

Returns:
    None
{% endraw %}

### `find_path(start: tuple[int, int] | Vector | Entity3D, end: tuple[int, int] | Vector | Entity3D, diagonal_cost: float = 1.41, heuristic: Heuristic | Callable | None = None, weight: float = 1.0) -> AStarPath | None`

{% raw %}find_path(start: tuple[int, int] | Vector | Entity3D, end: tuple[int, int] | Vector | Entity3D, diagonal_cost: float = 1.41, heuristic: Heuristic | Callable | None = None, weight: float = 1.0) -> AStarPath | None

Compute A* path between two points. The returned AStarPath can be iterated or walked step-by-step. Cells are (x, z); each step costs the entered cell's VoxelPoint.cost (times diagonal_cost on a diagonal).

Args:
    start: Starting position as Vector, Entity3D, or (x, z) tuple
    end: Target position as Vector, Entity3D, or (x, z) tuple
    diagonal_cost: Cost of diagonal movement (default: 1.41)
    heuristic: Heuristic enum member, string name, or int (EUCLIDEAN=0, MANHATTAN=1, CHEBYSHEV=2). None uses default (Euclidean).
    weight: Heuristic weight multiplier. Values > 1.0 trade optimality for speed (weighted A*).

Returns:
    AStarPath object if path exists, None otherwise

Note:
    Unwalkable cells and cells with cost 0 are impassable. Grid.find_path's collide= is absent: it names an entity label, and Entity3D has none.
{% endraw %}

### `follow(entity: Entity3D, distance: float = 10.0, height: float = 5.0, smoothing: float = 1.0) -> None`

{% raw %}follow(entity: Entity3D, distance: float = 10.0, height: float = 5.0, smoothing: float = 1.0) -> None

Position camera to follow an entity: behind it along its world heading (for a child, the direction it faces after its parents' turns) and looking at it.

Args:
    entity: Entity3D to follow
    distance: Distance behind entity
    height: Camera height above entity
    smoothing: Interpolation factor (0-1). 1 = instant, lower = smoother{% endraw %}

### `get_billboard(index: int, /) -> Billboard`

{% raw %}get_billboard(index: int, /) -> Billboard

Get a Billboard by index. Raises IndexError when out of range.

Args:
    index: Index of the billboard

Returns:
    Billboard object{% endraw %}

### `get_dijkstra_map(root: tuple[int, int] | Vector | Entity3D | None = None, diagonal_cost: float = 1.41, roots: list[tuple[int, int] | Vector] | None = None, radius: int | None = None, heuristic: Heuristic = Heuristic.OCTILE) -> DijkstraMap`

{% raw %}get_dijkstra_map(root: tuple[int, int] | Vector | Entity3D | None = None, diagonal_cost: float = 1.41, roots: list[tuple[int, int] | Vector] | None = None, radius: int | None = None, heuristic: Heuristic = Heuristic.OCTILE) -> DijkstraMap

Create a Dijkstra distance map for a root position. Cells are (x, z); each step costs the entered cell's VoxelPoint.cost (times diagonal_cost on a diagonal).

Args:
    root: Root position as Vector, Entity3D, or (x, z) tuple.
    diagonal_cost: Cost of diagonal movement (default: 1.41)
    roots: Sequence of root positions or a DiscreteMap mask for multi-source Dijkstra. Pass 'roots' instead of 'root' for multi-source maps.
    radius: The field covers the roots' bounding box grown by radius, clipped to the grid; distances up to radius are exact. Default (None): the whole grid, up to 511 -- a field of at most 1023 x 1023 cells, 4 bytes each.
    heuristic: Estimate for positions beyond the exact field, including off the grid (default Heuristic.OCTILE, which uses diagonal_cost). None: such queries raise IndexError.

Returns:
    DijkstraMap object for querying distances and paths

Note:
    The returned map is a snapshot: it does not change when the grid does. Call get_dijkstra_map() again to follow edits. Unlike Grid's, the map is not cached, and there is no collide= (Entity3D has no labels).
{% endraw %}

### `is_in_fov(x: int, z: int) -> bool`

{% raw %}is_in_fov(x: int, z: int) -> bool

Check if a cell is in the field of view. Must call compute_fov() first to calculate visibility.

Args:
    x: Column index (0-based)
    z: Row index (0-based)

Returns:
    True if the cell is visible, False otherwise

Note:
    Also accepts a single positional tuple/list/Vector: is_in_fov((x, z)) or is_in_fov(vec), or keyword form: is_in_fov(pos=(x, z)).
{% endraw %}

### `layer(name: str) -> MeshLayer | None`

{% raw %}layer(name: str) -> MeshLayer | None

Get a mesh layer by its name.

Args:
    name: The name of the layer to find

Returns:
    The layer with the specified name, or None if not found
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

### `orbit_camera(angle: float = 0.0, distance: float = 10.0, height: float = 5.0) -> None`

{% raw %}orbit_camera(angle: float = 0.0, distance: float = 10.0, height: float = 5.0) -> None

Place the camera on a circle around the current camera_target, looking at it. The target is unchanged.

Args:
    angle: Yaw in degrees, as Entity3D.rotation: 0 faces +Z, positive turns toward +X. The camera goes BEHIND that heading, so vp.orbit_camera(e.rotation, d, h) sits behind entity e (angle 0 puts it at -Z of the target).
    distance: Horizontal distance from the target
    height: Camera height above the target

Raises:
    ValueError: If angle, distance or height is not finite{% endraw %}

### `place_blocking(grid_pos: tuple[int, int], footprint: tuple[int, int], walkable: bool = False, transparent: bool = False) -> None`

{% raw %}place_blocking(grid_pos: tuple[int, int], footprint: tuple[int, int], walkable: bool = False, transparent: bool = False) -> None

Mark grid cells as blocking for pathfinding and FOV.

Args:
    grid_pos: Top-left grid position as (x, z) tuple
    footprint: Size in cells as (width, depth) tuple
    walkable: Whether cells should be walkable (default: False)
    transparent: Whether cells should be transparent (default: False){% endraw %}

### `project_all_voxels_to_nav(headroom: int = 2) -> None`

{% raw %}project_all_voxels_to_nav(headroom: int = 2) -> None

Project all voxel layers to the navigation grid.

Resets navigation grid and projects each voxel layer in z_index order.
Later layers (higher z_index) overwrite earlier ones.

Args:
    headroom: Required air voxels above floor for walkability (default: 2){% endraw %}

### `project_voxel_to_nav(voxel_grid: VoxelGrid, headroom: int = 2, reference: float | None = None) -> None` {% include api_badge.html kind="changed" version="0.5.0-dev" %}

{% raw %}project_voxel_to_nav(voxel_grid: VoxelGrid, headroom: int = 2, reference: float | None = None) -> None

Project a VoxelGrid to the navigation grid.

Each column of the voxel grid sets its navigation cell. The column's floor is
its highest standing voxel whose top is at or below reference: a solid voxel
with headroom air voxels above it, inside the grid (the grid's top counts as no
air). A roof, or an upper storey, above the reference is skipped, so the
reference picks the storey to project; None means no limit (the highest standing
surface, which is the roof of a room with open sky above it). A column with a
floor is walkable, its height is the floor's top and its cost the floor
material's path_cost (0 is impassable); a column without one is not walkable.
A cell is opaque only if an opaque voxel sits at eye level: headroom voxels
above its own floor when walkable, else above the lowest floor among its 8
neighbours, all taken at the same reference, so sight is judged per storey
(see VoxelGrid.project_column).

Args:
    voxel_grid: VoxelGrid to project
    headroom: Required air voxels above floor for walkability, and the
        eye height for transparency (default: 2)
    reference: World Y (the grid's offset included, as cell heights are). A
        floor qualifies when its top is <= reference, so a cell's height, or an
        entity's foot height, passed back selects its storey. None (default):
        no limit. NaN raises ValueError.{% endraw %}

### `realign() -> None`

{% raw %}realign() -> None

Reapply alignment relative to parent, useful for responsive layouts.


Note:
    Call this to recalculate position after parent changes size. For elements with align=None, this has no effect.
{% endraw %}

### `remove_billboard(billboard: Billboard, /) -> None`

{% raw %}remove_billboard(billboard: Billboard, /) -> None

Remove a Billboard from the viewport.

Args:
    billboard: Billboard object to remove{% endraw %}

### `remove_layer(name_or_layer: str | MeshLayer) -> None`

{% raw %}remove_layer(name_or_layer: str | MeshLayer) -> None

Remove a mesh layer by name or by object. The layer keeps its geometry and can be attached again; a layer that is not this viewport's is left alone.

Args:
    name_or_layer: Either a layer name (str) or the layer object itself

Raises:
    KeyError: If name is provided but no layer with that name exists

Raises:
    TypeError: If argument is not a string or MeshLayer
{% endraw %}

### `remove_voxel_layer(voxel_grid: VoxelGrid, /) -> bool`

{% raw %}remove_voxel_layer(voxel_grid: VoxelGrid, /) -> bool

Remove a VoxelGrid layer from the viewport.

Args:
    voxel_grid: VoxelGrid object to remove

Returns:
    True if the layer was found and removed{% endraw %}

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

### `screen_to_world(x: float, y: float, y_plane: float = 0.0) -> tuple[float, float, float] | None`

{% raw %}screen_to_world(x: float, y: float, y_plane: float = 0.0) -> tuple[float, float, float] | None

Convert screen coordinates to world position via ray casting.

Args:
    x: Screen X coordinate relative to viewport
    y: Screen Y coordinate relative to viewport
    y_plane: Y value of horizontal plane to intersect (default: 0.0)

Returns:
    (x, y, z) world position tuple, or None if no intersection with the plane{% endraw %}

### `set_grid_size(width: int, depth: int) -> None`

{% raw %}set_grid_size(width: int, depth: int) -> None

Initialize navigation grid with specified dimensions.

Args:
    width: Grid width (X axis)
    depth: Grid depth (Z axis){% endraw %}

### `set_slope_cost(max_slope: float = 0.5, cost_multiplier: float = 1.0) -> None`

{% raw %}set_slope_cost(max_slope: float = 0.5, cost_multiplier: float = 1.0) -> None

Calculate slope costs and mark steep cells unwalkable.

Args:
    max_slope: Maximum height difference before marking unwalkable
    cost_multiplier: Cost increase per unit slope: 0, or within [0.01, 1e6]. Each cost made,
        1 + slope * cost_multiplier, must be within [0.01, 1e6] too, else ValueError and
        nothing changes.{% endraw %}

### `voxel_layer_count() -> int`

{% raw %}voxel_layer_count() -> int

Get the number of voxel layers.

Returns:
    Number of voxel layers in the viewport{% endraw %}
